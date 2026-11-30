# Backup and Disaster Recovery Design

Azure Backup • Recovery Services Vault • Backup Vault • Azure Site Recovery • RPO • RTO • Replication • Recovery Design

Backup and disaster recovery solve related but different problems:

- **Backup** gives you recoverable copies of data after deletion, corruption, ransomware or unwanted changes.
- **Disaster recovery (DR)** restores service after a major outage, usually by replicating workloads to another location and failing over.

Replication is not a substitute for backup. Corruption or malicious deletion can be replicated to the secondary environment.

---

## Start with RPO and RTO

| Requirement | Meaning | Design question |
|---|---|---|
| **RPO – Recovery Point Objective** | Maximum acceptable data loss, measured in time | How far back can the recovered data be? |
| **RTO – Recovery Time Objective** | Maximum acceptable time to restore the service | How quickly must the workload be usable again? |

Example: RPO 15 minutes and RTO 2 hours means the design must recover the service within two hours, with no more than 15 minutes of data loss.

A backup schedule on its own does not prove that the RPO is achievable. Include replication lag, backup completion, restore time, provisioning, DNS/client redirection and application validation.

## Choose the recovery approach

| Requirement | Typical approach |
|---|---|
| Recover a deleted file or database row | File/database restore, versioning or point-in-time restore |
| Recover from corruption discovered later | Backup with sufficient retention and a known-good recovery point |
| Recover a VM after host, site or region failure | Azure Backup for restore; Azure Site Recovery for replicated failover |
| Recover an Azure SQL database to an earlier time | Point-in-time restore (PITR) |
| Recover an entire region with low downtime | Cross-region replication/DR, tested failover and traffic redirection |
| Retain data for years for audit or legal needs | Long-term retention (LTR) or an appropriate vaulted backup policy |

**Exam distinction:** Azure Backup is primarily a backup and restore service. Azure Site Recovery (ASR) is a replication, orchestration and failover service. A design may need both.

## Azure Backup architecture

Azure Backup stores recovery points in vaults and applies backup policies for schedule and retention.

| Vault | Workloads |
|---|---|
| **Recovery Services vault** | Azure VMs, SQL Server and SAP HANA in Azure VMs, Azure Files, on-premises machines through MARS, MABS or DPM, Site Recovery replication |
| **Backup vault** | Blobs, managed disks, PostgreSQL flexible servers, AKS |

The vault must be in the same region as the Azure data source.

### Protection design decisions

- **Policy:** Set backup frequency, retention and consistency requirements to meet the business RPO and retention policy.
- **Redundancy:** Choose LRS, ZRS or GRS according to availability, regional recovery and cost requirements. Vault redundancy and workload-level replication are separate design choices.
- **Isolation:** Separate backup administration from production administration where possible. Use least-privilege RBAC and protect critical vault operations.
- **Security:** Enable soft delete and immutability where supported; use Multi-user authorization (MUA)/Resource Guard for sensitive operations. Consider private connectivity and customer-managed keys where required and supported.
- **Testing:** Run restore tests. A successful backup job does not prove that the application can be recovered within its RTO.

Soft delete helps recover backup data after deletion. An immutable vault can prevent operations that would remove recovery points; locking immutability is an irreversible protection decision. MUA adds approval for critical operations. These controls address malicious or accidental deletion, not just infrastructure failure.

### Vault settings that are hard to change

- **Storage redundancy** (LRS, ZRS or GRS; GRS is the default for Recovery Services vaults) must be chosen before protecting workloads. Once a Recovery Services vault protects an item, its redundancy setting is locked. Backup vault redundancy is also fixed after vault creation. To change it, create a new vault and plan the workload migration.
- **Cross Region Restore (CRR)** requires a GRS Recovery Services vault and must be enabled for the vault. It allows supported workloads (including Azure VMs and SQL Server/SAP HANA in Azure VMs) to be restored in the paired region on demand, including for drills. Without CRR, secondary-region restore is generally available only when Microsoft declares a regional disaster. Check workload and region support.
- **ZRS** keeps backups zone-resilient while staying in region, for data-residency constraints.
- **Soft delete** keeps deleted backup data for 14 days by default. The retention period can be extended up to 180 days; retention beyond the default 14 days can incur charges. Secure-by-default/always-on soft delete availability and disablement rules vary by vault type, workload and region, so check the support matrix before relying on it.
- **Immutable vault** blocks operations that would shorten retention or delete recovery points. Locking it is irreversible.
- **Multi-user authorisation** protects critical operations with a Resource Guard, ideally owned in a different subscription or tenant by a security team.

### Azure VM backup mechanics

1. Azure Backup takes a snapshot according to the policy. Windows uses VSS for application consistency; Linux is file-system consistent by default, and can use pre/post scripts for application consistency. If the VM is stopped/deallocated, the recovery point is crash-consistent.
2. The snapshot is retained temporarily in the **instant restore** (operational) tier in the subscription, using restore point resources; it is not simply stored "with the disks".
3. Backup data is then transferred to the Recovery Services vault for longer-term retention. Snapshot retention and vault retention are separate settings.

Standard versus Enhanced policy is compared in [17](17-service-tier-comparisons.md#azure-backup-vm-policy-types). Standard supports one scheduled backup per day. Enhanced supports multiple backups per day, as frequently as every 4 hours, and is required for Ultra Disk and Premium SSD v2. Choose Enhanced when the required backup frequency is more than once daily; it does not provide sub-four-hour scheduled backups. Trusted Launch VM backup is supported with both policies, but Standard-policy protection is currently enabled through CLI (2.73.0+), PowerShell (Az 14.0.0+) or REST API (2025-01-01+); use Enhanced for the portal workflow. [VM backup support matrix](https://learn.microsoft.com/azure/backup/backup-support-matrix-iaas). [VM backup support matrix](https://learn.microsoft.com/azure/backup/backup-support-matrix-iaas).

Restore options: create a new VM, restore disks only, replace the existing VM's disks, recover individual files by mounting a recovery point, restore to the paired region (Cross Region Restore), to another subscription, or to another zone.

Other workloads in brief:
- **SQL Server in an Azure VM:** stream-based full, differential and log backups. Log backups every 15 minutes give an RPO of 15 minutes. Auto-protection picks up new databases.
- **Managed disks:** Azure Disk Backup is agentless and creates incremental snapshots on a schedule (hourly at 1, 2, 4, 6, 8 or 12-hour intervals, or daily). It provides operational-tier protection only: snapshots remain in a resource group in your subscription and are not copied into the Backup vault. The Backup vault's LRS/GRS setting therefore does not provide regional protection for these disk snapshots. [Azure Disk Backup overview](https://learn.microsoft.com/azure/backup/disk-backup-overview).
- **AKS:** requires the Backup extension, a Backup vault, a storage account/blob container for Kubernetes resource data, and a snapshot resource group for Azure Disk-based persistent volumes. Backup currently protects Azure Disk CSI persistent volumes; it does not back up every possible volume type. Operational and vaulted backup options have different restore prerequisites. [AKS Backup prerequisites](https://learn.microsoft.com/azure/backup/azure-kubernetes-service-cluster-backup-concept).
- **Archive tier:** this is not a general destination for any monthly/yearly recovery point. For Azure VMs, only eligible monthly/yearly points can be archived after at least 3 months in Vault-Standard with at least 6 months of retention remaining. SQL Server/SAP HANA in Azure VMs have separate eligibility rules and archive full recovery points only. Archive tier is not supported with ZRS vault storage. [Archive tier support](https://learn.microsoft.com/azure/backup/archive-tier-support).

## Compute and hybrid workload recovery

### Azure virtual machines

Use Azure Backup to create VM recovery points in a Recovery Services vault; the mechanics and restore options are above.

Use ASR when the requirement is to keep a replica ready for failover:

- Replicate Azure VMs to another Azure region or supported zone scenario.
- Replicate supported on-premises VMware, Hyper-V and physical Windows/Linux workloads to Azure.
- Use recovery plans to sequence multi-VM application recovery, add manual actions and run scripts.
- Perform test failovers in an isolated network without disrupting ongoing replication.
- Use planned failover for controlled events and unplanned failover for unexpected outages; plan failback as part of the design.

**Backup versus ASR:** Backup restores from recovery points. ASR continuously replicates supported workloads and orchestrates failover. ASR does not provide historical backup retention or protect against every logical corruption scenario.

### Site Recovery building blocks

**Azure VM to another region (or zone):**
- The Mobility service extension is installed on the VM automatically.
- A **cache storage account** in the source region stages changes before they go to the target.
- Target resources are created or mapped: resource group, VNet (network mapping), availability set or zone, replica managed disks.
- Crash-consistent recovery points are created every five minutes. Application-consistent points are taken on the frequency you set. Recovery points are kept for up to 15 days.
- Zone-to-zone replication within one region is supported in some regions. It gives zone-level DR with lower latency and no regional protection.

**VMware VMs and physical servers to Azure:** an on-premises **replication appliance** coordinates replication; the Mobility service runs on every protected machine. Failback needs the appliance and a reprotect step.

**Hyper-V VMs to Azure:** the Site Recovery provider and Recovery Services agent go on the Hyper-V host (or VMM server). Nothing is installed in the guest VMs.

**Operating it:**
- **Test failover** creates VMs in an isolated VNet from a chosen recovery point without touching replication. Clean up afterwards.
- **Recovery plans** group machines, order them (database before app before web) and insert manual steps or Azure Automation runbooks.
- After a real failover: **commit**, then **reprotect** (reverse replication), then **fail back** when the primary is healthy.
- Keep the same IP addresses by giving the target VNet the same address space; otherwise plan DNS updates.
- Failover capacity is best-effort unless you configure a compatible on-demand capacity reservation for the target VM size and placement. A reservation is useful only when its region, VM size and placement match the recovery design.
- Multi-VM consistency is available through replication groups. Up to 16 VMs can be grouped; all machines in the group fail over together, and enabling it can affect workload performance. It is intended for tightly coupled workloads that need a shared recovery point, not every VM in the application. [ASR multi-VM consistency and capacity](https://learn.microsoft.com/azure/site-recovery/azure-to-azure-common-questions).

There is no single guaranteed RPO or RTO for every Site Recovery design. Actual recovery depends on replication health/lag, the selected recovery point, VM startup and target-region capacity, network/DNS changes, and application validation. Measure these through regular test failovers. ASR retains short-lived recovery points; it does not replace backup.

### On-premises servers and applications

Three tools cover on-premises machines:

| Tool | Protects | Notes |
|---|---|---|
| **MARS agent** | Files, folders and system state on supported Windows machines | Direct to a Recovery Services vault. No Linux and no application-aware workload backup. Maximum three scheduled backups per day. |
| **MABS / DPM** | Supported Hyper-V/VMware workloads, SQL Server and other supported application workloads; bare-metal/system-state recovery | A backup server with local disk for short-term recovery and the vault for long-term retention. SQL Server can be backed up as frequently as every 15 minutes; other protected workloads have different scheduling limits. Linux VM protection is limited compared with Windows/application-aware protection. |
| **Site Recovery** | Whole VMware, Hyper-V or physical machines | Replication and failover, not backup. |

Choose by what must be restored: files only → MARS; application-consistent workloads or whole on-premises VMs → MABS; keep the workload running after site loss → Site Recovery.

## Database recovery

### Azure SQL Database

Azure SQL Database has automated backups managed by the platform:

| Capability | Use |
|---|---|
| **Point-in-time restore (PITR)** | Restore a database to a selected time within the short-term retention window; creates a restored database rather than overwriting the source |
| **Long-term retention (LTR)** | Keep selected full backups for extended periods, up to 10 years, for compliance or long retention |
| **Geo-restore** | Restore from geo-redundant backups in another region; useful when the primary region is unavailable, but RPO/RTO are typically minutes to hours and depend on backup replication, database size and target-region capacity |

How the automated backups work:
- Full backups are weekly. Differential backups run every 12 or 24 hours (depending on the model/configuration); transaction log backups run about every 5–10 minutes. The exact schedule varies by service tier and configuration.
- PITR retention is 1–35 days (default 7; Basic tops out at 7). LTR keeps weekly, monthly or yearly full backups for up to 10 years and is off by default.
- **Backup storage redundancy** can be locally redundant (LRS), zone redundant (ZRS), geo redundant (GRS) or geo-zone redundant (GZRS), where supported. Geo-restore requires geo-redundant backup storage (GRS or GZRS); LRS/ZRS-only backups cannot be used for geo-restore. Choose local/zone redundancy when backups must remain in-region.
- A deleted database can be restored to its deletion time or earlier, within its retention period, on the same server.
- Hyperscale uses storage snapshots for backups, which are nearly instantaneous compared with the traditional full/differential backup chain. Restore performance benefits from the storage/compute separation, but do not interpret this as a guarantee that every restore completes instantly.

Regional recovery options compared:

| Option | Typical RPO | Typical RTO | Cost |
|---|---|---|---|
| **Geo-restore** | Typically minutes to hours; depends on backup replication and database size | Typically minutes to hours; depends on database size, target-region capacity and restore load | Uses geo-replicated backups; no continuously running secondary |
| **Active geo-replication / failover group** | Depends on unreplicated changes at the time of disruption; forced failover can lose recent transactions | Typically less than 60 seconds for the database failover operation | Requires a provisioned secondary |

**Do not confuse geo-restore with failover groups or active geo-replication.** Geo-restore restores from backups. Replication-based options are designed for faster service continuity and are covered in the HA note.

### Azure SQL Database: active geo-replication and failover groups

These are replication-based regional continuity options, not backup/restore features.

| Option | How it works | Choose when | Important behaviour |
|---|---|---|---|
| **Active geo-replication** | Creates an asynchronously replicated readable secondary database, typically on a logical server in another region. | Need database-level control over one or more geo-secondaries, read scale on a secondary, or controlled/forced failover. | Failover is initiated for the individual database. Asynchronous replication means forced failover can lose recent transactions not yet replicated. |
| **Auto-failover group** | A declarative layer over active geo-replication that groups databases between logical servers and provides stable listener endpoints. | Need coordinated failover for multiple databases and connection-string stability across regional failover. | Read-write and read-only listener endpoints remain stable; DNS redirects clients to the current primary. Failover is group-level. |

**Exam selection:** one database with explicit secondary/failover control → active geo-replication. Multiple databases that should fail over together, with a stable application endpoint → failover group. Need historical recovery after deletion/corruption → PITR/LTR, not geo-replication alone.

Both use asynchronous replication. Planned failover can synchronise data before switching; forced failover prioritises availability and can incur data loss. Validate authentication, firewall/network access, logins, jobs and dependent services on the secondary server. The database is only one part of application-level regional recovery.

**Azure SQL Managed Instance:** active geo-replication is not available; use a failover group for regional DR. A failover group's failover policy can be customer-managed (recommended) or Microsoft-managed; Microsoft-managed failover only happens after the configured grace period (minimum 1 hour).

[Active geo-replication](https://learn.microsoft.com/azure/azure-sql/database/active-geo-replication-overview) · [Failover groups](https://learn.microsoft.com/azure/azure-sql/database/auto-failover-group-overview).

### SQL Server on Azure VM

Use SQL Server-aware backup with Azure Backup where supported, or another supported SQL backup design. Consider application consistency, transaction-log backup frequency, restore sequencing and whether the business needs database-level recovery or full-VM recovery.

A VM backup alone may not meet database-specific recovery requirements. Choose the protection method based on required restore granularity and RPO.

### Azure Database for PostgreSQL Flexible Server

The platform provides automated backups and point-in-time restore within the configured retention window. Geo-redundant backup can support restore into the paired region, but it is asynchronous and is not an automatic failover mechanism. Geo-redundant backup must be selected when the server is created; it cannot be changed afterwards.

### Other databases at a glance

| Service | Built-in backup | Regional recovery |
|---|---|---|
| **SQL Managed Instance** | PITR 1–35 days, LTR up to 10 years, copy-only native backups to a URL | Failover group, or geo-restore |
| **MySQL Flexible Server** | PITR 1–35 days | Geo-redundant backup (create-time choice) and geo-restore; cross-region read replica |
| **PostgreSQL Flexible Server** | PITR 7–35 days; long-term retention through Azure Backup | Geo-redundant backup and geo-restore; cross-region read replica that you promote |
| **Cosmos DB** | Periodic or continuous backup | Multi-region account with service-managed failover |

Cosmos DB backup modes are detailed in [06](06-semi-structured-and-unstructured-data.md#cosmos-db-backup-modes).

## Messaging recovery: Azure Service Bus

Azure Service Bus Premium has two different regional resilience options. They are not interchangeable.

| Capability | Geo-Disaster Recovery (metadata DR) | Geo-Replication |
|---|---|---|
| Tier | Premium | Premium |
| Replicates | Namespace entities, configuration and properties | Metadata plus messages, message states and property changes |
| Failover | Customer-initiated, one-time failover through namespace alias; pairing breaks | Customer-initiated promotion; namespace hostname follows the new primary |
| Failback | Recreate pairing; no automatic reverse link | Can promote the former primary back after it is healthy/resynchronised |
| Data loss | Message data is not copied; recover/replay from the old primary if possible | Planned promotion waits for replication to catch up; forced promotion can lose or duplicate unreplicated messages |
| Replication mode | Metadata-only | Synchronous or asynchronous |

**Choose Geo-DR** only when preserving namespace configuration is enough and the application has another way to recover messages. It does not replicate messages in queues, topics or DLQs.

Geo-DR setup details:
- Pair two Premium namespaces and create a **namespace alias**. Clients connect using the alias so the connection target can change during failover.
- Failover is customer initiated and one-time; the pairing is broken after failover. Recreate the pairing to establish a new secondary.
- Entity-level Microsoft Entra RBAC assignments, VNet/private endpoint configuration, public network access settings, managed identity/encryption settings and Event Grid subscriptions are not replicated. Recreate and validate them in the secondary namespace.
- Geo-DR does not copy message data. Plan a separate replay/recovery mechanism if messages must survive a regional outage.

Partitioning detail:
- For Basic/Standard, partitioning is selected when each queue/topic is created.
- For Premium, partitioning is selected at namespace creation and applies to all queues/topics in that namespace. It can't be changed later.
- Geo-Replication on partitioned Premium namespaces has been generally available since November 2026. Large messages are still not supported with Geo-Replication.

**Choose Geo-Replication** when message data and state must also be protected. Synchronous replication commits to both regions before acknowledging the publisher (RPO 0, but latency and availability depend on both regions). Asynchronous replication reduces latency and tolerates a secondary lagging, but a forced promotion can lose recent messages or repeat message state transitions.

Both options need a manual failover or promotion; Azure never promotes the secondary for you. Geo-Replication and Geo-DR cannot be enabled together on one namespace. Geo-Replication supports one secondary region.

Additional Geo-Replication caveats:
- Event Grid integration follows the Azure paired region, not necessarily the Geo-Replication secondary. Promoting Service Bus doesn't fail over the Event Grid subscription; design and test that dependency separately.
- For entities with auto-delete on idle, the idle timer resets and starts again after a failover. They are not deleted early, but they live longer than configured.

Design steps:
1. Choose Premium and select a supported secondary region.
2. Decide whether metadata-only DR is sufficient or message data must be replicated.
3. For Geo-Replication, select synchronous or asynchronous mode and define an acceptable replication-lag/RPO threshold.
4. Monitor replication lag and alert before it reaches the configured limit.
5. Keep client retry/reconnect logic and validate private endpoints/DNS in both regions.
6. Test planned and forced promotion, then document how the old primary is resynchronised or rebuilt.

Learn more: [Service Bus Geo-Disaster Recovery](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-geo-dr) · [Service Bus Geo-Replication](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-geo-replication) · [Partitioned namespace Geo-Replication GA update](https://azure.microsoft.com/updates?id=579021).

## Unstructured data recovery

### Azure Files

Azure Backup supports snapshot and vaulted backup tiers:

- **Snapshot tier:** Local snapshots; useful for quick recovery from accidental changes/deletion but not a complete off-site protection strategy.
- **Vault-Standard:** Copies backup data to the Recovery Services vault for stronger protection and longer retention, including protection from some storage-account-level or malicious deletion scenarios.

Use a policy for schedule and retention. A share holds up to 200 snapshots. Azure File Sync synchronisation is not itself a backup.

### Azure Blob Storage

Distinguish the built-in data protection features from Azure Backup:

- **Blob soft delete, versioning and change feed:** Help recover individual blobs and track changes.
- **Point-in-time restore:** Reverts block blob data to a previous state within the configured retention period. It requires soft delete, versioning and change feed, and has account/tier/feature limitations.
- **Azure Backup operational backup:** Continuous, local protection for block blobs; data remains in the source storage account.
- **Azure Backup vaulted backup:** Scheduled off-site backup stored in a vault, adding protection against accidental or malicious deletion of blobs or the storage account.

Operational backup alone is not an off-site copy. For stronger ransomware and account-deletion resilience, consider vaulted backup and appropriate isolation/immutability controls.

## DR design checklist

1. Classify each workload by business criticality and define RPO/RTO with the service owner.
2. Identify the failure scope: data corruption, resource failure, availability-zone outage, regional outage or loss of the on-premises site.
3. Select backup, replication or both. Do not rely on replication as the only recovery mechanism.
4. Confirm the target region supports the service, SKU, networking and required capacity.
5. Plan identity, secrets, DNS, certificates, firewall rules, private endpoints and external dependencies in the recovery environment.
6. Define failover authority, communication, validation, failback and data reconciliation steps.
7. Test restores and DR failovers regularly; measure actual RPO/RTO rather than assuming targets are met.

## Common exam traps

- **RPO is data loss; RTO is downtime.** They are not interchangeable.
- **A backup is not a standby service.** A restore may take significant time to provision and validate.
- **Replication is not backup.** Logical corruption and malicious changes can replicate.
- **ASR is not Azure Backup.** ASR provides replication and failover orchestration, not historical backup retention.
- **Geo-redundant backup is not automatic failover.** A restore/geo-restore operation is still required.
- **PITR is not LTR.** PITR covers a shorter recovery window; LTR preserves selected backups for years.
- **Snapshot-only protection is not equivalent to vaulted backup.** Check where the recovery copy is stored and which failure scenarios it survives.
- **A successful backup job is not a tested recovery.** Restore validation is part of the design.

## Microsoft Learn

- [Azure Backup architecture](https://learn.microsoft.com/azure/backup/backup-architecture)
- [Azure Backup security features](https://learn.microsoft.com/azure/backup/security-overview)
- [Azure VM backup overview](https://learn.microsoft.com/azure/backup/backup-azure-vms-introduction)
- [Azure Site Recovery overview](https://learn.microsoft.com/azure/site-recovery/site-recovery-overview)
- [Azure SQL automated backups](https://learn.microsoft.com/azure/azure-sql/database/automated-backups-overview)
- [Restore an Azure SQL Database](https://learn.microsoft.com/azure/azure-sql/database/recovery-using-backups)
- [Back up Azure Files](https://learn.microsoft.com/azure/backup/backup-azure-files)
- [Azure Blob backup overview](https://learn.microsoft.com/azure/backup/blob-backup-overview)
- [Blob point-in-time restore](https://learn.microsoft.com/azure/storage/blobs/point-in-time-restore-overview)
- [PostgreSQL Flexible Server backup and restore](https://learn.microsoft.com/azure/postgresql/backup-restore/concepts-backup-restore)
- [PostgreSQL geo-disaster recovery](https://learn.microsoft.com/azure/postgresql/backup-restore/concepts-geo-disaster-recovery)
