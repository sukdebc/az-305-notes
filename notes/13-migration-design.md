# Migration Design

Cloud Adoption Framework • Azure Migrate • Migration Strategies • Data Migration • Storage Mover • Modernisation • Workload Assessment

Migration design is not just choosing a tool to copy servers or data. First establish what exists, why it should move, its dependencies and constraints, then choose a target architecture and a migration path that meets downtime, risk and business requirements.

---

## 1. Migration strategy: decide what happens to each workload

The Cloud Adoption Framework commonly groups migration choices into these strategies. Use the workload's business value, technical condition, cost and target-state requirements to choose; don't apply one strategy to the whole estate by default.

| Strategy | What it means | Typical signal |
|---|---|---|
| **Rehost** | Move with minimal application changes, often VM to Azure VM. | Need to move quickly; application is stable; modernisation can follow. |
| **Replatform** | Make limited changes to use a managed platform without redesigning the application. | Reduce OS/database administration while keeping most application behaviour. |
| **Refactor** | Change code to run on a PaaS or cloud-native service without changing the architecture. | Need managed-platform benefits and can afford code-level changes. |
| **Rearchitect** | Change the architecture itself, for example monolith to microservices. | Need elasticity, resilience or independent scaling the current design cannot give. |
| **Rebuild** | Replace the application with a new cloud-native implementation. | Existing application is unsuitable to modify and business value justifies redevelopment. |
| **Replace** | Substitute a SaaS or commercial product. | A suitable product meets requirements better than maintaining the current application. |
| **Retain** | Keep the workload where it is for now. | Regulatory, latency, dependency, cost or readiness constraint prevents migration. |
| **Retire** | Decommission an application that is no longer needed. | No business owner, usage or dependency justifies keeping it. |

Terminology varies between frameworks. The Azure Cloud Adoption Framework lists these eight strategies separately. AWS commonly uses seven Rs: it combines refactor/rearchitect, uses repurchase for replace, and includes relocate. In this note, distinguish **refactor** (change code while retaining the broad architecture) from **rearchitect** (change the architecture).

## 2. Assess before selecting a target

Use **Azure Migrate** as the central discovery, assessment and migration platform for many on-premises scenarios. It can discover servers and dependencies, assess readiness, estimate Azure sizing/cost and migrate supported workloads. Server Migration supports agentless migration for supported VMware and Hyper-V scenarios, and agent-based migration for physical servers and other supported sources. Database and web-app migration use separate tools/workflows within the Azure Migrate ecosystem.

Assessment should establish:

- **Inventory:** physical servers, VMware/Hyper-V VMs, databases, applications, storage and network components.
- **Dependencies:** application-to-application, server-to-server, database, identity, DNS, file-share and external-system connections. Identify direction and criticality.
- **Utilisation and capacity:** CPU, memory, disk IOPS/throughput, storage growth, network traffic and peak periods. Avoid sizing from allocated capacity alone.
- **Compatibility:** operating-system and database versions, application runtime, drivers, licensing, unsupported features and hardware dependencies.
- **Non-functional requirements:** availability, latency, security, data residency, RTO/RPO, performance and maintenance windows.
- **Business constraints:** owner, criticality, change freeze, outage tolerance, compliance, budget and deadline.

Azure Migrate specifics:
- A **project** holds discovery and assessment metadata in a geography you choose. It does not have to match the target region.
- The **appliance** is a lightweight on-premises server: an OVA for VMware, a VHD for Hyper-V, a script for physical servers. It discovers continuously and sends configuration and performance data. VMware discovery needs only read-only vCenter credentials.
- **Dependency analysis:** use the current agentless experience. It gathers TCP connection data without installing agents in guest operating systems; the appliance is still required. In the new experience, dependency analysis can run automatically for up to 1,000 eligible discovered servers per appliance after the capability is upgraded. VMware discovery uses a read-only vCenter account; additional guest-operations privileges are required for features such as software inventory, agentless dependency analysis, web-app discovery and SQL discovery. The older agent-based method requires Azure Monitor Agent plus the Dependency agent, is limited to the classic experience, and new servers can no longer be onboarded. The classic experience is scheduled for deprecation by the end of 2026.
- **Assessment types:** current Azure Migrate guidance distinguishes **application assessments** (which can combine servers, web apps and databases) from **workload assessments**. Workload assessment types include Azure VM, Azure VMware Solution and SQL. The Azure App Service web-app assessment can recommend Azure App Service, Azure Spring Apps or AKS as target platforms; AKS is a target option, not a separate assessment type.
- **Sizing criteria:** *performance-based* uses observed utilisation with a percentile and a comfort factor; *as on-premises* copies the current allocation. Performance-based is the right-sizing answer.
- The **confidence rating** reflects how much performance data was collected. A low rating means discover for longer, not that the server is unsuitable.
- Readiness is Ready, Ready with conditions, Not ready or Unknown. Cost estimates can include Azure Hybrid Benefit and reservations. The **business case** feature produces the TCO comparison.
- **Migration methods:** VMware agentless (snapshot-based, through the appliance) or agent-based; Hyper-V through providers on the hosts; physical servers and other clouds agent-based with a replication appliance.
- Web apps: the App Service migration tooling assesses and moves ASP.NET and Java apps; app containerisation packages them for AKS or App Service.

Azure Arc is the tool for managing servers that stay where they are; see [03](03-governance-and-compliance-design.md#azure-arc-manage-hybrid-and-multicloud-resources).

An assessment is a recommendation, not an automatic architecture decision. Validate assumptions with application owners and representative performance data. A dependency map helps identify workloads that should move together or in a controlled sequence.

[Azure Migrate overview](https://learn.microsoft.com/azure/migrate/migrate-services-overview) · [Assess workloads using the Cloud Adoption Framework](https://learn.microsoft.com/azure/cloud-adoption-framework/migrate/assess)

## 3. Plan waves, sequencing and cutover

A migration plan should turn the estate assessment into manageable waves.

1. **Establish the landing zone first.** Confirm subscriptions, identity, network connectivity, governance, security, monitoring and operational ownership. Landing-zone design is covered in Note 01.
2. **Group by dependency and business service.** Avoid moving a database in one wave while dependent application components remain behind unless the connection and latency are understood.
3. **Pilot representative workloads.** Test connectivity, performance, backup, monitoring, access, deployment and operational procedures before scaling out.
4. **Choose a migration window and method.** Decide offline versus online migration based on acceptable downtime and source/target support.
5. **Validate before cutover.** Reconcile data, test business transactions, confirm performance and obtain owner acceptance.
6. **Cut over with a rollback plan.** Define decision points, data-write handling, DNS/routing changes, who authorises the switch and how to return to the source if validation fails.
7. **Optimise after stabilisation.** Right-size resources, remove temporary infrastructure, improve resilience and modernise where justified.

A migration wave is not complete merely because data has copied. Include operational handover, security validation, monitoring, backup and decommissioning criteria.

[Plan your migration](https://learn.microsoft.com/azure/cloud-adoption-framework/migrate/plan-migration)

## 4. Server and application migration: IaaS or PaaS?

| Requirement | Likely target | Reasoning |
|---|---|---|
| Preserve OS access, installed software or legacy configuration | **Azure Virtual Machines (IaaS)** | Highest compatibility and control; customer manages OS, patching and much of the runtime. |
| Windows or Linux application needs a managed web-app platform | **Azure App Service (PaaS)** | Microsoft manages the underlying platform; application may need runtime/configuration changes. |
| Containerised application with Kubernetes-specific orchestration requirements | **AKS** | Choose when Kubernetes control, ecosystem or portability is genuinely required. |
| Containerised application without a need to manage Kubernetes | **Azure Container Apps** | Managed container platform with scale and event-driven capabilities. |
| Existing application can move quickly but is not yet cloud-native | **Rehost first, modernise later** | Separates urgent datacentre exit from a larger application transformation. |

IaaS offers more control but transfers more operational responsibility to the customer. PaaS reduces infrastructure management but may require application changes and acceptance of platform constraints. Choose against the required control, compatibility, skills, operating model and service-level needs—not simply because PaaS is newer.

For a database target decision, see Note 05. For compute service characteristics, see Note 10.

### Azure Migrate server migration sequence

For a low-downtime VM migration, discovery/assessment is not the same as replication and cutover.

1. Discover the source environment and assess readiness, sizing, dependencies and target-region support.
2. Prepare the source-specific replication path (for example, Azure Migrate appliance for VMware/Hyper-V or mobility agent for physical/other supported sources).
3. Select target subscription, resource group, VNet/subnet, VM size, disk and availability settings.
4. Start replication and wait for initial replication plus ongoing delta replication.
5. Run **Test migration** into an isolated test VNet. Validate boot, application dependencies, DNS, identity, connectivity and performance without interrupting the production source.
6. Clean up the test migration after validation.
7. At the agreed cutover, quiesce application writes where required, perform final synchronisation and run **Migrate**.
8. Validate the production VM and application, update DNS/routing/connection strings, then commit/complete the migration and plan source decommissioning.

**Exam clues:** need to test before production and minimise downtime → Azure Migrate replication + Test migration, then final migration. Need move a very large dataset without sending it over the internet → Azure Data Box; it is an offline data-transfer appliance, not a VM replication tool. For dependency mapping in the current Azure Migrate experience, prefer **agentless dependency analysis**; don't choose the legacy agent-based method for a new deployment.

Learn more: [Azure Migrate server migration](https://learn.microsoft.com/azure/migrate/tutorial-migrate-vmware).

## 5. Database migration

Separate **assessment and schema remediation** from the data movement itself. A database can transfer successfully but still fail after cutover because of unsupported features, collation differences, SQL Agent jobs, linked servers, authentication, extensions or application connection assumptions.

### Choose the target based on compatibility and management needs

- **SQL Server on Azure VM:** retain instance-level and OS control; useful when features or third-party components prevent a move to PaaS. Customer manages SQL Server and VM operations.
- **Azure SQL Managed Instance:** high SQL Server compatibility with managed infrastructure; useful when instance-level features and migration with fewer application changes are important.
- **Azure SQL Database:** managed database for application-level database workloads; requires checking compatibility for instance-dependent features.
- **Azure Database for PostgreSQL / MySQL Flexible Server:** managed open-source database targets; validate engine version, extensions, configuration and application compatibility.

### Offline versus online

- **Offline migration:** source is unavailable or writes are stopped during the migration window. Simpler, but downtime begins when migration starts. Suitable when the business accepts the outage.
- **Online migration:** initial load is followed by ongoing change replication/synchronisation, then a short planned cutover. Reduces downtime, but adds complexity and depends on supported source/target combinations and prerequisites.

Tools by job:

| Job | Tool |
|---|---|
| Assess SQL Server readiness and target size | Azure Migrate, or the migration assessment in SQL Server enabled by Azure Arc. (Data Migration Assistant and the Azure Data Studio extension are retired.) |
| SQL Server → SQL Managed Instance, minimal downtime | **Managed Instance link** (best for large or critical databases), or DMS online, or Log Replay Service |
| SQL Server → SQL Managed Instance, offline | Native backup to Blob Storage and restore from URL, or DMS offline |
| SQL Server → SQL Database | DMS offline (deploy schema first), BACPAC for small databases, transactional replication for near-zero downtime |
| SQL Server → SQL Server on Azure VM | DMS, backup and restore, or an availability group or log shipping for minimal downtime |
| Oracle, Db2, MySQL, SAP ASE, Access → Azure SQL | **SQL Server Migration Assistant (SSMA)** for schema and code conversion plus data |
| MySQL → MySQL Flexible Server | DMS (offline or online), or dump and restore |
| PostgreSQL → PostgreSQL Flexible Server | The built-in migration service (offline or online), or `pg_dump`/`pg_restore` |
| MongoDB → Cosmos DB for MongoDB | DMS (offline or online) |
| SSIS packages | Lift into the Azure-SSIS integration runtime in Data Factory |

DMS is the managed service behind most of these. Support differs by source, target and mode, and online migration is not available for every pair. **Log Replay Service** is the do-it-yourself form of log shipping to Managed Instance: you upload full, differential and log backups to Blob Storage and it restores them continuously until cutover.

[Azure DMS overview](https://learn.microsoft.com/azure/dms/dms-overview) · [DMS supported migration scenarios](https://learn.microsoft.com/azure/dms/resource-scenario-status) · [SSMA](https://learn.microsoft.com/sql/ssma/sql-server-migration-assistant)

**Exam signal:** if the requirement is minimal application downtime, look for online migration/continuous synchronisation and a final cutover—not simply a faster bulk copy. If the required target or source pair does not support online migration, the design must address the downtime constraint another way.

## 6. Unstructured data migration

Choose the transfer service based on source protocol, volume, bandwidth, repeatability and whether the source changes during transfer.

| Tool | Best fit | Key consideration |
|---|---|---|
| **Azure Storage Mover** | Managed, large-scale or repeatable migration from supported file-share/NAS sources; centralised jobs and monitoring. | SMB to Azure Files or Blob, NFS to Blob; needs an agent VM near the source. |
| **AzCopy** | Scriptable copy or synchronisation to/from Azure Storage; useful for one-off and smaller transfers. | CLI utility; plan authentication, retries, verification and incremental sync. It does not support a source/destination actively changing during a transfer in every scenario—check the documented constraints. |
| **Azure Data Box** | Very large data sets where network transfer is too slow, expensive or unavailable. | Physical offline transfer; consider logistics, device capacity, security and follow-up delta sync. |
| **Azure Data Factory** | Data movement as part of repeatable pipelines, with orchestration or transformation. | Better for data integration workflows than a simple file-copy job; validate throughput and connector suitability. |
| **Azure File Sync** | Keep Windows Server file data in sync with Azure Files, with cloud tiering where appropriate. | A hybrid file-server pattern, not a universal NAS migration tool. |

Data Box family and related options:

| Option | Capacity | Notes |
|---|---|---|
| **Data Box Disk** | Up to five 8 TB SSDs (about 35 TB usable) per order | Small sites, tens of terabytes |
| **Data Box** | 80 TB usable; next-generation devices at 120 TB and 525 TB | The usual choice for 40 TB to several hundred TB |
| **Data Box Heavy** | About 770 TB usable | Largest single device; raw capacity is about 1 PB |
| **Import/Export service** | Your own disks | Imports to Blob and Files, exports from Blob only. You prepare and encrypt the drives. |
| **Data Box Gateway** | Online virtual appliance | Continuous ingestion over the network, not a shipping device |

- Data Box also **exports** from Azure for moving data back out.
- Rule of thumb: if the network copy would take more than a week or two, ship it.
- **Storage Mover** supports SMB 2.x/3.x sources to Azure Files (SMB) or Blob, and NFS 3/4 sources to Azure Files (NFS 4.1) or Blob. Agent-based migration uses an agent VM near the source; agentless options are available for selected scenarios and have private-connectivity/prerequisite requirements. It also supports AWS S3 to Blob and, in preview, other cloud/object-storage scenarios. Check the current source-target matrix before choosing it.
- **Storage Migration Service** (Windows Admin Center) moves Windows and Samba file servers to newer Windows Servers or Azure VMs, keeping identity and share settings.
- **Robocopy** remains the simple tool for SMB to an Azure file share.

For large initial data sets, a useful pattern is **Data Box for offline seeding followed by an online tool for changed data** before cutover. For smaller or network-friendly transfers, use an online transfer tool directly.

[Storage migration tools selection guide](https://learn.microsoft.com/azure/storage/common/storage-migration-tools) · [AzCopy](https://learn.microsoft.com/azure/storage/common/storage-use-azcopy) · [Azure Storage Mover](https://learn.microsoft.com/azure/storage-mover/storage-mover-introduction)

### Moving resources that are already in Azure

- **Move between resource groups or subscriptions:** an ARM move operation. The region does not change, not every resource type supports it, and the source and target resource groups are locked against create, update and delete operations during the move (existing workloads continue running). A cross-subscription move requires both subscriptions to be in the same Microsoft Entra tenant. Role assignments on moved resources can become orphaned and must be recreated; tags, policies and other settings might also need to be reapplied.
- **Move between regions:** Azure Resource Mover orchestrates supported resources and dependencies. It does not support every resource type; check the service-specific support matrix. For unsupported services, redeploy and migrate/copy the data.
- **Move between tenants:** ARM resource move does not directly move resources across Entra tenants. One option is to transfer the subscription to the destination tenant, but this removes Azure RBAC role assignments; plan to recreate role assignments and identity-dependent access. A subscription transfer is not the same as an ordinary resource move.

## 7. Migration design checks

Before approving the approach, confirm:

- Does the target support the source OS, database engine, version and required features?
- Are all application and data dependencies identified, including identity, DNS and external integrations?
- Does the chosen migration method meet the permitted downtime and data-loss requirements?
- Is there enough network bandwidth, or is offline seeding required?
- How will data integrity, application behaviour and performance be tested?
- Is the rollback path technically possible after writes begin on the target? If not, define a clear point of no return and approval process.
- Are security, encryption, access, logging, backup and operational ownership ready before production cutover?
- What temporary resources, licences and replication costs must be removed after migration?

## Common exam traps

- **Moving everything as-is is not automatically the right answer.** Select a strategy per workload; retire or retain where appropriate.
- **Azure Migrate both assesses and migrates servers.** Its migration tooling rehosts VMware and Hyper-V VMs agentlessly and physical servers or VMs in other clouds with an agent, so it is the default answer for a server lift-and-shift. It is not a universal database or file-copy engine: use DMS for database migration, and Data Box, AzCopy or Storage Mover for bulk file data. See [Migrate servers with Azure Migrate](https://learn.microsoft.com/azure/migrate/migrate-services-overview).
- **Online migration reduces cutover downtime, not necessarily total migration time.** It needs continuous synchronisation and a supported scenario.
- **Azure SQL Database and SQL Managed Instance are not interchangeable.** Instance-level compatibility may make Managed Instance or SQL Server on a VM the better target.
- **Data Box is for offline physical transfer**, not a low-latency online replication service.
- **A successful copy is not a successful migration.** Validate dependencies, application transactions, security, performance and rollback before decommissioning the source.
- **Migration-tool support depends on the source and target combination.** Online migration in particular exists only for some pairs; the tool table in section 5 lists the usual ones.
