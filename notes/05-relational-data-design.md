# Relational Data Design

Azure SQL Database • SQL Managed Instance • SQL Server on Azure VMs • Database Platform Selection • Performance • Availability • Security

Choose the database platform from the workload's engine compatibility, operating model, performance profile, scale pattern and recovery requirements. Don't start with the biggest SKU.

---

## 1. Choose the database platform

| Option | Choose it when | Main trade-off |
|---|---|---|
| **Azure SQL Database** | The application needs a managed SQL Server database, and database-level isolation is sufficient. | Less instance-level compatibility than SQL Managed Instance; usually the strongest PaaS choice for a new SQL application. |
| **Azure SQL Managed Instance** | Existing SQL Server applications depend on instance-level features, cross-database behaviour or need a relatively low-change migration to PaaS. | More instance-like compatibility, but higher infrastructure footprint and more network design constraints than a single Azure SQL database. |
| **SQL Server on Azure Virtual Machines** | The workload needs OS/file-system access, unsupported SQL Server features, a specific SQL Server version, or full control over the SQL Server instance. | IaaS: you own more of the patching, backups, availability and operational work. |
| **Azure Database for PostgreSQL – Flexible Server** | The application uses PostgreSQL and benefits from a managed service while retaining PostgreSQL engine compatibility and server-level configuration. | Validate extension, version, configuration and feature requirements against the managed service. |
| **Azure Database for MySQL – Flexible Server** | The application uses MySQL Community Edition and needs a managed MySQL service. | Validate engine-version and feature compatibility; it is not a drop-in choice for every MySQL deployment. |

**Fast decision:**

- New SQL Server application, database-level scope → Azure SQL Database.
- SQL Server migration with instance-level dependencies and minimal redesign → SQL Managed Instance.
- Need full SQL Server/OS control or unsupported features → SQL Server on Azure VM.
- Existing PostgreSQL or MySQL application → corresponding Flexible Server, after compatibility assessment.

Microsoft Learn: [Azure SQL options](https://learn.microsoft.com/azure/azure-sql/azure-sql-iaas-vs-paas-what-is-overview), [SQL Managed Instance overview](https://learn.microsoft.com/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview), [PostgreSQL Flexible Server](https://learn.microsoft.com/azure/postgresql/flexible-server/overview), [MySQL Flexible Server](https://learn.microsoft.com/azure/mysql/flexible-server/overview).

### SQL Database or Managed Instance: the feature split

| Needs | SQL Database | SQL Managed Instance |
|---|---|---|
| SQL Agent jobs | No (use elastic jobs) | Yes |
| Cross-database queries and transactions | No (elastic query is limited) | Yes |
| CLR, Service Broker, Database Mail, linked servers | No | Yes |
| Native backup and restore to/from URL | No | Yes (copy-only backups) |
| Instance-level logins, collation, server-scoped objects | No | Yes |
| Hyperscale, serverless, DTU model | Yes | No |
| Network model | Public endpoint with firewall, or private endpoint | Lives in your VNet (delegated subnet, /27 or larger) |

Neither offers OS access, FILESTREAM or SQL Server Reporting/Analysis Services on the same machine. Any of those points to SQL Server on a VM.

## 2. Azure SQL Database: purchasing and service tiers

### Purchasing model

| Model | How it works | Use when |
|---|---|---|
| **vCore** | Select compute, memory/hardware generation and storage separately. Supports provisioned or serverless compute. | You need sizing transparency, control over compute/storage, or Azure Hybrid Benefit. This is the recommended model for most new designs. |
| **DTU** | Bundles CPU, memory and I/O into a single Database Transaction Unit performance level. | An existing workload is already sized and managed around DTUs, or the bundled model is sufficient. |

### Compute options

- **Provisioned:** compute capacity is allocated continuously. Best for predictable or sustained workloads where consistent capacity matters.
- **Serverless:** compute automatically scales within configured minimum and maximum vCores, and can auto-pause when eligible and configured. Useful for intermittent or variable workloads. Resume latency and auto-pause behaviour matter; it is not automatically the best choice for latency-sensitive, continuously active systems.

Serverless is a compute option within the vCore model, not a separate service tier.

### Service tiers

The tier tables (DTU and vCore, with size ceilings, replicas and zone-redundancy rules) are in [17 – Azure SQL Database](17-service-tier-comparisons.md#azure-sql-database). The reasoning:

- **General Purpose** is the default. Remote storage means higher I/O latency and a longer failover than Business Critical.
- **Business Critical** is for measured low-latency I/O, a free readable secondary, In-Memory OLTP or the fastest failover. Importance alone is not a reason.
- **Hyperscale** is for size beyond 4 TB, fast growth, near-instant backups and restores, or many read replicas. Its architecture differs: page servers, a log service, and replicas that share storage.

Serverless specifics:
- Available on General Purpose and Hyperscale. Billed per second for vCores used between the configured minimum and maximum, plus storage.
- Auto-pause stops compute billing after the idle delay; the first connection afterwards fails or waits while the database resumes.
- Auto-pause is not available with geo-replication, failover groups or long-term retention.
- No Azure Hybrid Benefit or reservations on serverless.

Microsoft Learn: [vCore purchasing model and service tiers](https://learn.microsoft.com/azure/azure-sql/database/service-tiers-sql-database-vcore), [vCore versus DTU](https://learn.microsoft.com/azure/sql-database/sql-database-purchase-models).

## 3. Elastic pools and multi-tenant databases

**Elastic pool** lets multiple databases share a pool of compute resources. Each database can use the shared capacity as demand changes, within configured per-database limits.

Use it when:
- You have many databases with different or unpredictable peaks.
- Peaks are unlikely to occur simultaneously.
- You want to avoid provisioning each database for its individual maximum.

Avoid it when:
- A single database consistently consumes most of the pool.
- Databases have simultaneous heavy workloads and compete for capacity.
- A database needs predictable dedicated compute isolation.

An elastic pool is a cost and resource-sharing model, not a mechanism that automatically distributes one database across multiple databases. Monitor pool-level and per-database utilisation.

For a multi-tenant application, decide whether tenants share a database, use separate databases in a pool, or have dedicated databases. Consider tenant isolation, noisy-neighbour risk, operational complexity, compliance and restore requirements—not cost alone.

Learn more: [Azure SQL elastic pools](https://learn.microsoft.com/azure/azure-sql/database/elastic-pool-overview).

## 4. SQL Managed Instance: service tiers

SQL Managed Instance uses the vCore model only. General Purpose, Next-gen General Purpose and Business Critical are compared in [17 – SQL Managed Instance](17-service-tier-comparisons.md#azure-sql-managed-instance). In short: General Purpose for typical I/O; Next-gen General Purpose when you need more storage, IOPS or up to 500 databases at the same price point; Business Critical for local-SSD latency, a readable replica or In-Memory OLTP.

Do not confuse SQL Managed Instance tiers with Azure SQL Database tiers. In particular, **Hyperscale is an Azure SQL Database tier, not a SQL Managed Instance tier**.

SQL Managed Instance runs in a delegated subnet in a virtual network, so subnet sizing, routing, DNS and network security are part of the design. Choose the tier from measured CPU, memory, storage throughput and I/O latency, not just the current SQL Server VM size.

Use SQL Managed Instance when instance-level SQL Server compatibility is important, using the feature split in section 1. Near-full compatibility does not mean every SQL Server feature behaves identically.

Learn more: [SQL Managed Instance overview and service tiers](https://learn.microsoft.com/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview) · [Next-gen General Purpose](https://learn.microsoft.com/azure/azure-sql/managed-instance/service-tiers-next-gen-general-purpose-use).

## 5. PostgreSQL and MySQL Flexible Server

Compute tiers (Burstable, General Purpose, and Memory Optimized or Business Critical) and the per-engine limits are in [17](17-service-tier-comparisons.md#postgresql-and-mysql-flexible-server). Design points:

- **Burstable** runs on CPU credits. Sustained load exhausts them. It supports neither high availability nor, on PostgreSQL, built-in PgBouncer.
- **High availability** is zone-redundant (standby in another zone) or same-zone. The standby is not readable. Use read replicas for read scale: up to 5 on PostgreSQL, up to 10 on MySQL, asynchronous, cross-region allowed.
- **Networking is fixed at creation:** public access (firewall rules, optionally private endpoints) or private access (VNet integration into a delegated subnet). You cannot switch later.
- **Connection pooling:** PostgreSQL has built-in PgBouncer on General Purpose and Memory Optimized. Use it when the application opens many short connections.
- **Authentication:** both engines support Microsoft Entra authentication alongside native logins.
- **Storage** grows but never shrinks. Enable autogrow for unpredictable growth.
- **Stop/start:** both engines can be stopped to save compute cost. PostgreSQL restarts itself after 7 days, MySQL after 30. Storage is still billed.
- **Major version upgrade** is in place on both; test extensions and parameters first.

Learn more: [PostgreSQL compute](https://learn.microsoft.com/azure/postgresql/compute-storage/concepts-compute), [MySQL service tiers](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-service-tiers-storage).

## 6. Scale compute and storage

Separate the bottleneck before scaling:

- **CPU-bound:** increase vCores / compute size, optimise expensive queries, indexes and execution plans.
- **Memory-bound:** choose a memory-optimised option or larger compute size; check cache hit rates and query behaviour.
- **I/O-bound:** check storage tier, IOPS, throughput and latency. More CPU alone won't fix a storage bottleneck.
- **Connection-bound:** review connection pooling, application concurrency and service connection limits. Scaling compute may increase limits but does not replace connection management.
- **Read-heavy:** consider read replicas or read scale-out where supported, and ensure the application can tolerate replication lag and route read-only traffic correctly.
- **Write-heavy:** read replicas do not scale the primary write path. Consider query optimisation, partitioning, workload redesign or a platform/tier suited to the write volume.

**Vertical scaling** increases resources for an existing database/server. It is straightforward, but has a ceiling and may require a restart or brief service interruption depending on the service and operation.

**Horizontal read scaling** adds replicas or read scale-out capacity. It helps read throughput, not necessarily write throughput. Understand consistency and replication-lag behaviour.

**Partitioning / sharding** distributes data across partitions or databases. It can improve scale, but introduces application and operational complexity. Choose partition keys carefully to avoid hotspots and cross-partition queries.

Azure SQL scale features by name:

| Feature | What it does | Where |
|---|---|---|
| **Read scale-out** | Routes `ApplicationIntent=ReadOnly` connections to a secondary replica at no extra cost | Premium, Business Critical, Hyperscale |
| **Named replicas** | Up to 30 independently sized read replicas with their own endpoint | Hyperscale |
| **Active geo-replication** | Up to four readable secondaries, any region | SQL Database |
| **Elastic pool** | Shared compute for many databases | SQL Database |
| **Elastic jobs** | Scheduled T-SQL across many databases; the SQL Agent substitute | SQL Database |
| **Sharding (Elastic Database tools)** | Application-level horizontal partitioning with a shard map | SQL Database |
| **Instance pools** | Several small managed instances sharing pre-provisioned compute | SQL Managed Instance |

Changing tier or size is online but ends with a short connection drop at switchover. Applications need retry logic.

Always baseline CPU, memory, IOPS, throughput, latency, database size, concurrency and query patterns before sizing. Use realistic load tests; don't size from average CPU alone.

## 7. Relational data protection and security

| Requirement | Design choice |
|---|---|
| Protect data at rest | Use service-supported encryption at rest. Azure SQL uses Transparent Data Encryption (TDE); managed PostgreSQL/MySQL services also provide encryption at rest. |
| Customer-controlled encryption keys | Use customer-managed keys where regulatory or key-control requirements justify the added lifecycle and availability responsibilities. Validate service and tier support. |
| Protect sensitive columns from database administrators or application tiers | Consider Always Encrypted where supported and compatible with the application. Encryption/decryption occurs in the client driver; query capabilities are constrained by the encryption type. |
| Restrict which rows a user can see | Use row-level security (RLS), with policies based on the user's database identity/context. Test connection pooling and identity propagation carefully. |
| Protect data in transit | Require TLS and validate certificate and client configuration. Private networking reduces exposure but does not replace transport encryption. |
| Detect and audit access | Enable auditing and relevant threat-detection/security features; route logs to the agreed monitoring destination. |

TDE protects database files and backups at rest; it does not prevent an authorised query from returning sensitive data. Dynamic data masking changes what selected users see in query results; it is not a substitute for access control or encryption. RLS enforces row filtering but does not replace database permissions.

More security features to recognise:
- **Microsoft Entra-only authentication** disables SQL logins entirely. Use it when the requirement is "no SQL authentication".
- **TDE with a customer-managed key:** the key lives in Key Vault or Managed HSM with soft delete and purge protection. If the server loses access to the key, the database becomes inaccessible.
- **Always Encrypted:** deterministic encryption allows equality lookups and joins; randomized is stronger but allows no computation. **Secure enclaves** add range and pattern queries on encrypted columns. The column master key sits in Key Vault; the database engine never sees plaintext.
- **Auditing** writes to a storage account, Log Analytics or Event Hubs. Server-level auditing covers every database on the logical server.
- **Defender for SQL** combines vulnerability assessment and threat detection.
- **Azure Hybrid Benefit** applies existing SQL Server licences with Software Assurance to provisioned vCore compute.

Learn more: [TDE for Azure SQL](https://learn.microsoft.com/azure/azure-sql/database/transparent-data-encryption-tde-overview), [Always Encrypted](https://learn.microsoft.com/azure/azure-sql/database/always-encrypted-azure-sql-database), [Row-level security](https://learn.microsoft.com/azure/azure-sql/database/row-level-security).

## 8. SQL Ledger tables

Azure SQL Ledger adds cryptographic tamper-evidence to relational data. Use it when the application must be able to demonstrate that records have not been altered, for example financial records, audit history or regulated transactions.

Two table types:

| Type | Behaviour | Use when |
|---|---|---|
| **Append-only ledger table** | Allows inserts only. Updates and deletes are not permitted through normal DML operations. | Records must be added but never changed or removed |
| **Updatable ledger table** | Allows normal inserts, updates and deletes, while retaining prior row versions in a generated history table and exposing the history through a ledger view. | Business data changes over time but the full history must remain verifiable |

Ledger uses cryptographic hashes and database ledger blocks. Periodically export the database digest to a trusted external location (for example, Azure Confidential Ledger or immutable storage) so an attacker who can alter the database cannot silently replace both the data and its evidence. Later verification checks the database against the previously stored digest.

- Ledger is **tamper-evident**, not a replacement for access control, backup or encryption.
- Append-only tables do not allow update/delete operations; updatable ledger tables retain history rather than simply blocking all changes.
- A digest stored only inside the same database does not provide an independent trust anchor.
- Azure SQL Ledger is a database feature. It is not the same service as Azure Confidential Ledger.

Learn more: [Azure SQL Ledger](https://learn.microsoft.com/azure/azure-sql/database/ledger-overview) · [Append-only ledger tables](https://learn.microsoft.com/sql/relational-databases/security/ledger/ledger-append-only-ledger-tables).

## 9. SQL Managed Instance Link

The **Managed Instance link** provides near-real-time replication between SQL Server and Azure SQL Managed Instance using distributed availability group technology. It supports hybrid operation, read-only workload offload, migration with minimal downtime and disaster recovery.

| Requirement | Managed Instance Link | Azure Database Migration Service | Failover group |
|---|---|---|---|
| Keep SQL Server and SQL MI synchronised | Yes | No; migration workflow | Between SQL MI instances |
| Online migration with short cutover | Yes | Yes, for supported online migration paths | Not a migration service |
| Read-only workload offload to MI | Yes | No | Read-only listener can expose secondary |
| Ongoing hybrid DR / failback | Supported with SQL Server 2022/2025 in supported configurations | No | Regional DR between managed instances |

**Version behaviour matters:**
- SQL Server 2016, 2017 and 2019 support one-way replication from SQL Server to SQL MI. A manual failover breaks the link; failback is not supported.
- SQL Server 2022 and 2025 support bidirectional disaster recovery and failback only when the SQL MI update policy matches the SQL Server version (SQL Server 2022 policy with SQL Server 2022; SQL Server 2025 policy with SQL Server 2025). For SQL Server 2022 as the secondary (MI → SQL Server), CU10 or later is required. If MI uses the Always-up-to-date policy, you can establish a one-way link from SQL Server to MI, but you can't fail back to SQL Server.
- SQL Server versions earlier than 2016 aren't supported.
- Both General Purpose and Business Critical SQL MI tiers support the link. In-Memory OLTP source databases require Business Critical on the SQL MI target.

**High-level setup requirements:**
1. Provision the target SQL Managed Instance and check that its storage capacity can hold the database.
2. Establish private network connectivity between SQL Server and SQL MI, typically VPN or ExpressRoute for on-premises SQL Server, or VNet peering/same VNet for SQL Server on Azure VMs. Source and MI subnet address ranges must not overlap.
3. Open the required network ports: TCP 5022 and 11000–11999 as specified by the MI Link network guide. The MI subnet NSG needs inbound 5022 and 11000–11999 from the source, and outbound 5022 to the source; the SQL Server host and network firewalls also need the required inbound/outbound rules.
4. Validate SQL Server version, edition, servicing updates, database features and availability-group prerequisites.
5. Establish certificate-based trust and the database mirroring endpoint connectivity.
6. Create the link using the latest SSMS wizard or supported Az.SQL/Azure CLI tooling. Single-database mode creates one link per database; multiple-database mode can replicate all databases in an existing availability group through one link (Preview; requires supported cumulative updates and opt-in on every replica).
7. Monitor replication health and lag; test planned failover, forced failover and failback where supported.

The link uses the SQL MI **VNet-local endpoint**. Public endpoint and private endpoint connectivity aren't supported for establishing the link. It is not the same as a one-time migration: the link can remain active for months or years. It replicates user databases, not server-level objects, SQL Agent jobs or logins; plan those separately. Windows authentication isn't used to establish the link—the link uses certificate-based trust. An instance with an active Managed Instance link can't also be configured in a failover group, and vice versa. Check database feature limitations: multiple log files, FILESTREAM/file tables and some unsupported SQL Server features can prevent linking.

Learn more: [Managed Instance link overview](https://learn.microsoft.com/azure/azure-sql/managed-instance/managed-instance-link-feature-overview).

## 10. Design checks

Before choosing a relational platform, confirm:

- Which database engine and version does the application require?
- Does it depend on instance-level features, cross-database queries, SQL Agent, extensions or OS access?
- Is the workload OLTP, analytical, read-heavy, write-heavy or mixed?
- What are the measured CPU, memory, IOPS, throughput, latency and connection requirements?
- Is demand predictable, intermittent or bursty? Would serverless or an elastic pool fit?
- What is the database size and expected growth? Are there platform or tier limits?
- Does the application need read replicas, and can it handle replication lag?
- What are the encryption, key ownership, auditing and row/column-level security requirements?
- What are the RTO/RPO and regional recovery requirements? See [08 – Backup and Disaster Recovery Design](08-backup-and-disaster-recovery-design.md) and [09 – High Availability Design](09-high-availability-design.md).

## Exam signals and traps

| Scenario clue | Likely direction |
|---|---|
| New application, SQL Server engine, managed database, no instance dependencies | Azure SQL Database |
| SQL Server migration with SQL Agent, cross-database dependencies or instance-level objects | SQL Managed Instance; verify feature compatibility |
| Requires OS access, custom agents, file-system access or unsupported SQL Server features | SQL Server on Azure VM |
| Many databases with non-overlapping peaks | Azure SQL elastic pool |
| Intermittent Azure SQL workload with acceptable resume latency | Consider serverless compute |
| Large database with substantial scale/read requirements | Evaluate Hyperscale |
| Low-latency, high-I/O SQL workload | Evaluate Business Critical |
| PostgreSQL/MySQL workload needing low administration | Corresponding Flexible Server, after compatibility checks |
| Sustained CPU workload | Avoid relying on Burstable credits |
| More read throughput required | Read replicas/read scale-out, if supported; not a write-scaling solution |
| TDE presented as protection from privileged query access | Incorrect: TDE protects data at rest |
| Dynamic data masking presented as a security boundary | Incorrect: masking is not access control |

**Don't overfit to a product name.** The exam is testing whether the selected platform meets compatibility, performance, scale, security and operating-model requirements with the least unnecessary management overhead.
