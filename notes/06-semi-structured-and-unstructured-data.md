# Semi-structured and Unstructured Data Design

Blob Storage • Azure Files • Data Lake Storage • Cosmos DB • Access Patterns • Redundancy • Data Protection

Choose storage from the access pattern and data shape: object access, file-system access, key/value lookup or globally distributed document queries. Then size for throughput, latency, capacity, redundancy and protection. Cheap capacity is not useful if retrieval, transactions or recovery do not meet the workload requirements.

---

## 1. Choose the storage service

| Service | Data model / access | Choose it when | Main trade-off |
|---|---|---|---|
| **Azure Blob Storage** | Object storage; REST/SDK access to containers and blobs. | Images, documents, media, backups, logs, static content, data-lake files and large unstructured datasets. | Not a general-purpose mounted file system; applications access objects rather than perform normal shared-file operations. |
| **Azure Data Lake Storage Gen2** | Blob Storage with hierarchical namespace (HNS), directories and file-system semantics. | Analytics/data-lake workloads need directory operations, ACLs and integration with big-data engines. | HNS is an account-level design choice; some Blob features and integrations have limitations. |
| **Azure Files** | Managed SMB/NFS file shares. | Lift-and-shift applications, shared configuration/content, user profiles and workloads expecting a network file share. | Performance, protocol and redundancy options depend on the share/account type and region. |
| **Azure NetApp Files** | Managed enterprise NAS using NetApp ONTAP; SMB/NFS. | High-performance, low-latency enterprise file workloads, specialised NAS features or workloads difficult to migrate. | More specialised and generally more expensive than standard Azure Files; capacity pools and service levels need planning. |
| **Azure Cosmos DB** | Globally distributed NoSQL database with multiple APIs. | Low-latency, elastic, high-scale operational applications with flexible or document-oriented data and global distribution. | Requires deliberate partition-key, consistency and request-unit design; not a relational replacement for every workload. |
| **Azure Table Storage** | Schemaless key/attribute store with PartitionKey and RowKey. | Simple, low-cost key/value or wide-column lookups without relational joins or complex queries. | Query capability is limited; design access patterns around partition and row keys. |

**Fast decision:**

- Store and retrieve files/objects → Blob Storage.
- Analytics lake with directory semantics and ACLs → ADLS Gen2.
- Application expects SMB/NFS shared files → Azure Files; consider NetApp Files for demanding enterprise NAS workloads.
- Globally distributed operational NoSQL with flexible query/API needs → Cosmos DB.
- Simple key-based lookup with a minimal data model → Table Storage.

Microsoft Learn: [Blob Storage](https://learn.microsoft.com/azure/storage/blobs/storage-blobs-introduction), [Data Lake Storage Gen2](https://learn.microsoft.com/azure/storage/blobs/data-lake-storage-introduction), [Azure Files](https://learn.microsoft.com/azure/storage/files/storage-files-introduction), [Azure NetApp Files](https://learn.microsoft.com/azure/azure-netapp-files/azure-netapp-files-introduction), [Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/introduction), [Table Storage](https://learn.microsoft.com/azure/storage/tables/table-storage-overview).

### Storage account kinds

The account kind decides which services, tiers and redundancy options exist. Many questions are really "which account".

| Account kind | Holds | Redundancy | Access tiers | Choose it for |
|---|---|---|---|---|
| **Standard general-purpose v2** | Blobs (block, append, page), Data Lake, HDD file shares, queues, tables | LRS, ZRS, GRS, RA-GRS, GZRS, RA-GZRS | Hot, Cool, Cold, Archive | Almost everything |
| **Premium block blobs** | Block and append blobs, Data Lake | LRS, ZRS | None | High transaction rates, small objects, consistently low latency |
| **Premium file shares** | SSD file shares only | LRS, ZRS | None | Enterprise file workloads; the only home for NFS shares |
| **Premium page blobs** | Page blobs only | LRS, ZRS | None | Unmanaged disks and page-blob workloads |

- You cannot convert between standard and premium. Create a new account and copy the data.
- Legacy general-purpose v1 and Blob Storage accounts upgrade to v2 in place, one way.
- Lifecycle management and the Archive tier need general-purpose v2 (lifecycle also works on premium block blob).
- Hierarchical namespace can be enabled on an existing account but never disabled.
- A "premium" requirement combined with geo-redundancy cannot be met by one account; it needs application-level or object replication.

## 2. Blob Storage: access tiers and lifecycle

Blob access tiers let you trade access cost against storage cost. Choose from actual access frequency and retrieval requirements, not just the age of the data.

Tier definitions, minimum retention periods and rehydration times are in [17 – Blob access tiers](17-service-tier-comparisons.md#blob-access-tiers).

Important distinctions:

- Hot, Cool and Cold are online tiers. Archive is offline and cannot be read until rehydrated.
- Rehydration can be standard priority (hours) or high priority (faster, with higher cost and availability constraints). Do not design an interactive application around archive retrieval.
- Early-deletion charges apply to Cool (30 days), Cold (90) and Archive (180), prorated for the days remaining.
- Access tiers are primarily a Blob Storage concept. Azure Files and Cosmos DB use different storage models; the Blob access-tier model does not apply to them.
- Premium block blob accounts use a different performance model and do not use the Hot/Cool/Cold/Archive tiering model.

**Rehydration.** Change the blob's tier, or copy it to a new online blob (the archived original stays). Standard priority can take up to 15 hours; high priority is under an hour for blobs below 10 GB and costs more.

**Lifecycle management** moves or deletes blobs by rule.
- Rules filter by prefix, blob index tags and blob type, and act on age since creation, last modification or last access.
- Rules based on last access need **last access time tracking** enabled on the account first.
- Rules run about once a day and a new rule can take up to 24 hours to act.
- A rule can tier down or delete. It cannot rehydrate from Archive.
- The account's default access tier (Hot or Cool) applies to blobs with no explicit tier. Archive is only ever set per blob.

Lifecycle policies are not a backup strategy; test them against retention and legal-hold requirements.

Learn more: [Blob access tiers](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview), [Lifecycle management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview), [Archive rehydration](https://learn.microsoft.com/azure/storage/blobs/archive-rehydrate-overview).

### Archive tier compatibility trap

Blob access tier and storage-account redundancy are not fully independent. **Archive is supported only on LRS, GRS and RA-GRS accounts**; it is not supported on ZRS, GZRS or RA-GZRS accounts. If a storage account contains archived blobs, rehydrate them to an online tier before changing the account redundancy configuration. Archive is an offline blob tier, not a general-purpose tier for files, tables or queues.

[Archive tier support and constraints](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview) · [Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy).

## 3. Data Lake Storage Gen2

ADLS Gen2 is Blob Storage with a **hierarchical namespace**. HNS provides directory and file semantics, including efficient directory operations and directory/file-level access control, while retaining the scale and economics of object storage.

Choose HNS when analytics frameworks and workloads need:

- Directory hierarchy and atomic directory manipulation (for example, rename/move operations).
- POSIX-style ACLs at file and directory level, alongside Azure role-based access control.
- Efficient access to large datasets organised into folders/partitions.

Design considerations:

- HNS is enabled on the storage account. It is not a switch to casually toggle: enabling it changes the account's namespace model, and reverting to a flat namespace is not supported.
- Some Blob features are missing or limited with HNS, including blob point-in-time restore. Enable HNS for analytics accounts, not by default.
- Use RBAC for broad account/container access and ACLs for finer directory/file permissions. A user needs the required data-plane role and/or ACL path permissions; management-plane access alone does not grant data access.
- Plan folder and partition layout around analytics query patterns, ingestion and lifecycle operations. Avoid excessive small files where the analytics engine performs better with larger files.

Learn more: [Hierarchical namespace](https://learn.microsoft.com/azure/storage/blobs/data-lake-storage-namespace), [Access control model for ADLS Gen2](https://learn.microsoft.com/azure/storage/blobs/data-lake-storage-access-control-model).

## 4. Azure Files or Azure NetApp Files?

| Requirement | Azure Files | Azure NetApp Files |
|---|---|---|
| Managed shared file share | Strong fit | Strong fit, but often more capability than required |
| SMB | Yes | Yes |
| NFS | NFS 4.1 on supported premium shares | NFSv3 and NFSv4.1 |
| Enterprise NAS features / demanding latency and throughput | Validate share performance limits | Strong fit; service levels and capacity pools provide performance options |
| Hybrid access and synchronisation | Azure File Sync can cache/synchronise Windows Server file data | Different hybrid patterns; assess workload and connectivity requirements |
| Advanced snapshots / replication | Snapshots and supported backup options | Snapshots, backup and cross-region replication capabilities |

Use **Azure Files** for a broadly applicable managed file share, especially when SMB compatibility and Windows Server hybrid integration matter. Use **Azure NetApp Files** when the workload has demanding enterprise NAS performance, protocol or data-management requirements and the cost is justified.

Azure Files redundancy depends on the media: HDD shares support LRS, ZRS, GRS and GZRS; SSD shares support LRS and ZRS only.

**Azure Files identity and access.**
- SMB shares authenticate with identities from on-premises AD DS, Microsoft Entra Domain Services, or Microsoft Entra Kerberos for hybrid identities. One identity source per storage account.
- Authorisation has two layers: a share-level Azure role (Storage File Data SMB Share Reader, Contributor or Elevated Contributor) and Windows ACLs on files and folders.
- NFS shares have no identity-based authentication. Secure them with private endpoints or network rules. They need SSD (premium) shares.
- Storage account key access is the fallback and gives full control; avoid it for users.

**Azure File Sync mechanics.**
- A Storage Sync Service holds **sync groups**. Each sync group has exactly one cloud endpoint (an Azure file share) and one or more server endpoints (a path on a registered Windows Server).
- A server can join several sync groups, but can have only one server endpoint per sync group.
- **Cloud tiering** keeps hot files local and replaces cold ones with pointers, by a volume free-space percentage and optionally a date policy.
- Use it to shrink on-premises file servers, sync branch offices, or keep a fast local cache in front of Azure Files. Windows Server only; it is not a NAS or Linux migration tool.

Learn more: [Azure Files and Azure NetApp Files comparison](https://learn.microsoft.com/azure/storage/files/storage-files-netapp-comparison), [Azure File Sync](https://learn.microsoft.com/azure/storage/file-sync/file-sync-introduction).

## 5. Cosmos DB: data model, partitioning and consistency

Cosmos DB is a managed, globally distributed NoSQL platform. Select the API based on application compatibility and data model requirements: NoSQL, MongoDB, Cassandra, Gremlin or Table. API choice affects query language, SDKs and feature behaviour; do not assume all APIs expose identical capabilities.

### Partition-key design

A container is divided into logical partitions based on the partition-key value. Cosmos DB maps logical partitions to physical partitions and manages physical partition distribution.

A good partition key:

- Distributes storage and request-unit consumption evenly.
- Has sufficient cardinality to avoid a small number of hot logical partitions.
- Appears in common queries, so requests can be routed to a limited set of partitions.
- Is stable for the lifetime of an item; changing it generally means creating/moving the item.

A poor partition key creates hot partitions, throttling and cross-partition query overhead. A high-cardinality key alone is not enough: check whether real traffic is evenly distributed. A tenant ID can be suitable when tenants are balanced, but one very large or active tenant can become a hotspot.

Cosmos DB uses **request units (RUs)** to abstract the compute, memory and I/O cost of database operations. Provision throughput based on representative workload testing and monitor consumption/throttling. Autoscale can accommodate variable demand within its configured maximum, but it does not remove the need for good partition design.

Learn more: [Partitioning and horizontal scaling](https://learn.microsoft.com/azure/cosmos-db/partitioning), [Request units](https://learn.microsoft.com/azure/cosmos-db/request-units).

### Throughput and capacity choices

Cosmos DB capacity mode changes how throughput is allocated and billed. It is separate from the API choice and consistency level.

The three capacity modes (provisioned manual, autoscale, serverless) are compared in [17 – Cosmos DB throughput modes](17-service-tier-comparisons.md#cosmos-db-throughput-modes).

For provisioned throughput, choose the allocation scope:

- **Dedicated container throughput:** each container has its own RU/s allocation. Better isolation and predictable performance. This is the recommended starting point for most new workloads.
- **Shared database throughput:** multiple containers share a common RU/s pool. Can reduce cost for small, balanced containers, but a busy container can consume capacity needed by others. No guaranteed per-container share.

Capacity design:
- Estimate RU/s using representative item sizes, indexing, query patterns and read/write mix. Use the Cosmos DB capacity planner, then validate with load tests.
- Monitor normalised RU consumption, throttling (HTTP 429), latency and hot logical partitions.
- Autoscale does not fix a poor partition key. A hot logical partition can throttle even when the account appears to have spare overall capacity.
- Provisioned throughput supports multi-region distribution; serverless accounts are single-region.
- Database-level shared throughput suits up to a few dozen small containers. It gives no per-container guarantee, so it is a poor base for a large multi-tenant design.

**Exam clues:** intermittent traffic with low average consumption → Serverless. Predictable sustained demand → Provisioned. Variable demand with a known upper bound → Autoscale. Independent workload isolation → dedicated container throughput.

Learn more: [Provisioned throughput vs serverless](https://learn.microsoft.com/azure/cosmos-db/throughput-serverless) · [Provision throughput on databases and containers](https://learn.microsoft.com/azure/cosmos-db/set-throughput).

### Consistency levels

From strongest to weakest:

1. **Strong** – linearizable reads; a read returns the latest committed write. Stronger guarantees can increase write latency and reduce availability/throughput in globally distributed deployments.
2. **Bounded staleness** – reads can lag, but within a configured time or version bound.
3. **Session** – read-your-writes and monotonic-read guarantees within a client session. Often a practical default for user-facing applications.
4. **Consistent prefix** – reads never see writes out of order, but may not see the latest write.
5. **Eventual** – no ordering guarantee; replicas converge when updates stop. Offers the weakest consistency guarantee.

Choose the weakest consistency level that still meets the application's correctness requirement. Strong consistency is not automatically the safest choice: it can add latency and constrain multi-region design. Cosmos DB accounts with multiple write regions cannot use Strong consistency.

Learn more: [Consistency levels](https://learn.microsoft.com/azure/cosmos-db/consistency-levels).

### Cosmos DB limits and features that decide designs

- **Logical partition limit: 20 GB.** A partition key whose single value can exceed that (one huge tenant) is wrong. **Hierarchical partition keys** (up to three levels, for example tenant then user) lift the ceiling for such keys.
- A physical partition serves up to 10,000 RU/s. One hot logical partition cannot exceed that however much the container has.
- The partition key path cannot be changed on an existing container. Changing it means copying to a new container.
- Maximum item size is 2 MB. Store large payloads in Blob Storage and keep a pointer.
- **Change feed** is an ordered log of changes per logical partition. Functions' Cosmos DB trigger reads it. Use it for event-driven processing, materialised views and feeding other stores.
- **Analytical store with Synapse Link** keeps a column-store copy for analytics that costs no RUs and does not affect transactions. Choose it for "run analytics on operational data without ETL or performance impact".
- **TTL** deletes items automatically at container or item level.
- **Multi-region writes** need a conflict policy: last writer wins (default, on timestamp or a numeric path you choose) or a custom merge procedure. Strong consistency is not available with multi-region writes.
- Session is the default consistency level.

### Cosmos DB backup modes

| | Periodic (default) | Continuous |
|---|---|---|
| How | Full backups on an interval (default every 4 hours, two copies kept for 8 hours); both configurable | Point-in-time restore to any second in the window |
| Window | Interval and retention you set | 7 days (free tier) or 30 days (charged) |
| Restore | Support request; restores to a new account | Self-service; to a new account, or in-account for deleted containers and databases |
| Backup redundancy | Geo-redundant by default; can be zone or local for residency | Follows the account regions |

Moving from periodic to continuous is one way. "Restore without contacting support" or "recover a deleted container to a point in time" means continuous.

## 6. Redundancy and durability choices

For Azure Storage, redundancy protects against different failure scopes. Select it from the required durability, availability and regional recovery objectives, while checking region and workload support.

The six redundancy options, what each survives and their durability figures are in [17 – Storage redundancy](17-service-tier-comparisons.md#storage-redundancy).

**Selection logic:**

- Need protection from a single datacentre/zone failure → ZRS where supported.
- Need regional disaster recovery → GRS/GZRS; choose GZRS when zone resilience is also required in the primary region.
- Need to read from the secondary before failover → RA-GRS/RA-GZRS.
- LRS is suitable only when local redundancy meets the durability requirement and another protection/recovery design covers wider failures.

Geo-replication is asynchronous, so it is never a zero-RPO guarantee. How failover works:

- **Customer-managed unplanned failover:** use when the primary region is down. The secondary becomes primary. Writes after the **Last Sync Time** are lost. The account is **LRS** in the new primary afterwards; re-enable geo-redundancy and wait for a full re-copy.
- **Customer-managed planned failover:** both regions are healthy. Primary and secondary swap after a final sync, with no data loss, and the account stays geo-redundant. Use for drills and controlled moves.
- **Microsoft-managed failover:** only in extreme regional loss. Do not design around it.
- With RA-GRS or RA-GZRS the secondary is readable at `<account>-secondary.<service>.core.windows.net` before any failover. Applications must be written to use that endpoint.
- Check Last Sync Time before failing over to know how much data is at risk.

Learn more: [Azure Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy).

## 7. Protect data from deletion, corruption and unauthorised change

Redundancy is not backup. Replication can reproduce accidental deletion, corruption or malicious changes. Layer protection controls according to the threat and recovery requirement.

| Risk / requirement | Relevant design control | Limitation to remember |
|---|---|---|
| Accidental blob deletion or overwrite | Blob soft delete, container soft delete and blob versioning. | Configure retention periods; protection must be enabled before the incident. |
| Restore an earlier blob state | Blob versioning and point-in-time restore where supported. | Feature and account-type limitations apply; versioning can increase storage cost. |
| Ransomware or unauthorised modification | Immutable Blob Storage policies (time-based retention or legal hold). | Immutability is deliberately restrictive; plan policy scope and retention before locking. |
| Recover a file share | Azure Files snapshots and Azure Backup where supported. | Snapshots are not a substitute for an independently protected recovery strategy. |
| Recover a Cosmos DB container/account | Continuous or periodic backup, depending on required restore granularity and operational model. | Select backup mode and retention to meet recovery objectives; validate restore scope and regional recovery behaviour. |
| Protect data in transit and at rest | HTTPS/TLS, storage encryption, private endpoints and identity-based access. | Private networking does not replace authorisation or encryption. |

For Blob Storage, consider versioning, soft delete, change feed and immutable storage together. For file shares and Cosmos DB, use their service-specific backup and restore capabilities. Detailed backup architecture and RTO/RPO are covered in [08 – Backup and Disaster Recovery Design](08-backup-and-disaster-recovery-design.md); availability architecture is covered in [09 – High Availability Design](09-high-availability-design.md).

Learn more: [Blob data protection overview](https://learn.microsoft.com/azure/storage/blobs/data-protection-overview), [Immutable storage](https://learn.microsoft.com/azure/storage/blobs/immutable-storage-overview), [Cosmos DB backup and restore](https://learn.microsoft.com/azure/cosmos-db/online-backup-and-restore).

### Object replication, immutability and extra protocols

- **Object replication** asynchronously copies block blobs from a source account to a destination account, in any region or tenant. Both accounts need blob versioning; the source also needs change feed. Use it for a readable copy near other users, or for geo-copies of premium block blob data.
- **Immutable storage** has two policy types: a time-based retention policy (unlocked for testing, then locked; a locked policy can only be lengthened) and a legal hold (no end date, cleared explicitly). Scope is the container, or individual blob versions with **version-level WORM**, which needs versioning and is enabled when the account or container is created.
- **SFTP** needs hierarchical namespace and uses local users with passwords or SSH keys, not Entra identities.
- **NFS 3.0 on Blob** needs hierarchical namespace and is reachable only from a VNet or private endpoint.

### Blob point-in-time restore

Point-in-time restore (PITR) restores **block blobs** in a standard general-purpose v2 storage account to a selected earlier time within the configured retention window.

**All three prerequisites must be enabled before PITR can be enabled:**
1. Blob soft delete.
2. Blob versioning.
3. Blob change feed.

Then enable PITR and configure its retention period. The PITR retention period must be at least one day shorter than both the blob soft-delete and change-feed retention periods. Versioning creates a new version on each write, so use lifecycle management to control old-version storage costs.

Key limitations:
- Restores block blobs only; not append blobs, page blobs or premium block blobs.
- Archive-tier blobs cannot be restored by PITR. Rehydrate first.
- Not supported on hierarchical namespace (ADLS Gen2) accounts.
- A deleted container isn't recreated by PITR; a restore range that includes a deleted container can fail.
- Snapshots aren't created or deleted by the restore; the current base blob is restored.
- Immutability policies can prevent protected blobs from being changed, so the final result might not represent a consistent point-in-time state.

**Exam sequence:** enable soft delete + versioning + change feed → enable PITR → set retention shorter than soft delete → use lifecycle policies to manage version growth → restore only within the configured window.

Learn more: [Point-in-time restore for block blobs](https://learn.microsoft.com/azure/storage/blobs/point-in-time-restore-overview).

### Delegated access with Shared Access Signatures (SAS)

A SAS grants time-limited access to a specific storage resource with selected permissions, protocol and optional IP restrictions. It is a **bearer token**: anyone who obtains the URI can use it until it expires or is revoked.

| SAS type | Signed with | Scope | Stored access policy |
|---|---|---|---|
| **User delegation SAS** | Microsoft Entra credentials via a user delegation key | Blob, Data Lake Storage, Queue, Table and Azure Files | Not supported; maximum SAS validity is 7 days |
| **Service SAS** | Storage account key | One storage service/resource (for example, a blob or container) | Supported; can centrally change/revoke the SAS |
| **Account SAS** | Storage account key | One or more storage services and service-level operations | Not supported |

Prefer **user delegation SAS** where its seven-day maximum lifetime and service support meet the requirement. It avoids signing with the storage account key. For a longer-lived delegated service SAS, a stored access policy can define permissions and expiry and lets you revoke access without rotating the account key. There is a limit of five stored access policies per container.

For a one-month access requirement:
- If users can authenticate individually, prefer Entra ID + Azure RBAC for auditable identity-based access.
- If a delegated token is required for the whole month, use a narrowly scoped service SAS with a stored access policy and short, explicit expiry; protect the token as a secret.
- Do not choose a user delegation SAS for a single 30-day token: its maximum validity is seven days.

Set only required permissions (for example, read/list rather than write/delete), restrict the resource, use HTTPS, avoid unnecessary start-time constraints, and define a revocation plan. A user delegation SAS can be invalidated by revoking user delegation keys; a service SAS linked to a stored access policy can be revoked by changing/deleting that policy. Account-key rotation invalidates service/account SAS signed with that key, but can also affect other applications using the key. Azure Storage doesn't track SAS token generation, so audit and tightly control the identities/keys allowed to create them.

Learn more: [SAS overview and types](https://learn.microsoft.com/azure/storage/common/storage-sas-overview) · [SAS expiration policy](https://learn.microsoft.com/azure/storage/common/sas-expiration-policy).

### Azure Confidential Ledger

Azure Confidential Ledger is a managed, append-only, tamper-evident data store for records that need independent integrity protection, such as audit evidence, regulatory records or transaction proofs.

It runs on hardware-backed secure enclaves and uses the Confidential Consortium Framework. Transactions are committed to a cryptographically linked ledger and return receipts that can be verified to prove integrity.

| Option | What it protects | Choose it when |
|---|---|---|
| Azure SQL Ledger | Integrity and history of relational rows inside a SQL database | Application data is relational and must be verifiable |
| Azure Confidential Ledger | A separate tamper-evident ledger of records or cryptographic digests | A system needs an independent, highly protected audit trail or source of truth |
| Immutable Blob Storage | Prevents modification/deletion of blob data for a retention period | The requirement is WORM-style file/object retention rather than ledger transactions |

Azure Confidential Ledger supports Microsoft Entra ID or certificate authentication and custom RBAC. It is not a general-purpose relational database or a replacement for normal transactional storage.

Learn more: [Azure Confidential Ledger overview](https://learn.microsoft.com/azure/confidential-ledger/overview).

## 8. Cost and performance decisions

- **Capacity vs transactions:** Blob tiers reduce storage cost for cold data but increase access/retrieval cost. Estimate reads, writes, listing operations, retrieval volume and retention—not just GB stored.
- **Latency vs price:** Premium storage and higher-performance file tiers can reduce latency, but provisioned capacity/performance can be paid for even when underused.
- **Small files:** A data lake with millions of tiny files can increase metadata and processing overhead. Compact files where the analytics workload benefits.
- **Network path:** Private endpoints, client location, bandwidth and concurrent connections affect observed throughput. Storage account limits and per-share/per-volume limits also matter.
- **Cosmos DB RUs:** Query shape, indexing policy, item size and partition distribution affect RU consumption. Cross-partition queries and hot partitions can be expensive or throttled.
- **Redundancy:** ZRS and geo-redundant options cost more than LRS. Pay for the failure protection the business requires, not every available option by default.
- **Lifecycle policies:** Automate tiering and deletion, but align them with retention, legal hold, restore and access patterns.

## Exam signals and traps

| Scenario clue | Likely direction |
|---|---|
| Large volume of unstructured objects, REST access, low-cost capacity | Blob Storage |
| Analytics workload needs directory hierarchy, ACLs and efficient rename operations | ADLS Gen2 / HNS |
| Application requires a mounted SMB share | Azure Files |
| Demanding enterprise NAS, low latency, high throughput or advanced ONTAP features | Azure NetApp Files |
| Globally distributed NoSQL with low-latency access | Cosmos DB; design partition key and consistency deliberately |
| Simple key/attribute lookups, no complex query requirements | Table Storage |
| Rarely accessed data that must remain immediately readable | Cool or Cold, not Archive |
| Long-term archive where retrieval can wait hours | Archive tier |
| Need secondary-region read access without failing over | RA-GRS or RA-GZRS |
| Need zone resilience and regional replication | GZRS / RA-GZRS |
| Need to protect against accidental deletion | Soft delete/versioning/backup; redundancy alone is insufficient |
| Need protection against overwrite or malicious change for a retention period | Immutable Blob Storage |
| Cosmos DB hot partition or throttling | Revisit partition-key distribution and RU provisioning; simply increasing account throughput may not fix a hot logical partition |
| Cosmos DB requires strongest consistency across multiple write regions | Requirement conflicts with Cosmos DB Strong consistency; revisit consistency and write-region design |

**Exam habit:** identify the access model first (object, file, key/value or document), then match performance, geographic resilience and protection. Avoid choosing a storage tier or redundancy option from capacity cost alone.
