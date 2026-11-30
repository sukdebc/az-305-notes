# High Availability Design

Availability Zones • Availability Sets • VM Scale Sets • App Service • SQL Availability • Cosmos DB • Redundancy • Failover

High availability (HA) keeps a workload running when a component or location fails. The design goal is to remove single points of failure and reduce the impact of planned maintenance and unplanned faults.

This note focuses on availability within compute, relational databases and semi-structured/unstructured data. Backup and regional disaster recovery are covered in [Note 08 – Backup and Disaster Recovery Design](08-backup-and-disaster-recovery-design.md). Network traffic distribution is covered in [Note 14 – Network Architecture Design](14-network-architecture-design.md).

---

## Start with the failure boundary

| Failure | Typical design response | What it does not protect against |
|---|---|---|
| Process or VM failure | Multiple instances, health probes, automatic restart or replacement | A shared dependency failure |
| Rack or datacentre failure | Availability sets or availability zones, depending on service | Full-region outage |
| Availability zone failure | Zone-redundant or multi-zone deployment | Full-region outage |
| Regional outage | Multi-region architecture | Data corruption or accidental deletion by itself |
| Planned maintenance | Platform-managed redundancy, rolling upgrades, retry logic | Application code that cannot reconnect or resume |

**Availability zones** are physically separate locations within an Azure region, with independent power, cooling and networking. Use multiple zones for production workloads where the region and service support them. For mission-critical workloads, consider both multi-zone and multi-region design. A zone-redundant service does not automatically make the whole application zone-resilient: dependent compute, network and data components must also be designed accordingly.

Zone support is a property of the service, tier and region, and sometimes must be selected at resource creation. Check the service-specific prerequisites rather than assuming that every resource in an availability-zone region is automatically zone-resilient.

## Compute availability

### Virtual machines

| Option | How it improves availability | Choose when | Limitation |
|---|---|---|---|
| Availability set | Places VMs across fault domains and update domains in a datacentre | The workload needs multiple VMs but zone deployment isn't available or suitable | Doesn't protect against a datacentre/zone or regional outage |
| Availability zones | Places VMs in separate physical zones in one region | Need protection from a zone failure | Requires zone support; inter-zone latency and data replication need consideration |
| Virtual Machine Scale Sets (VMSS) | Manages a group of VMs; can distribute instances across zones or fault domains and scale instance count | Need repeatable VM fleets, load-balanced instances and scaling | A scale set alone doesn't make the application stateless or remove shared dependencies |

For new multi-VM designs, consider a zone-spanning VM Scale Set with Flexible orchestration where supported. Deploy enough instances across zones to retain capacity after losing one zone. A two-instance design may remain available after a failure but have reduced capacity; size for the surviving workload, not just normal operation.

Availability sets use:
- **Fault domains:** separate physical infrastructure, reducing the chance that a shared hardware failure affects all VMs.
- **Update domains:** groups rebooted together during planned platform maintenance; VMs in different update domains are not restarted simultaneously by that maintenance operation.

Availability sets and availability zones are different deployment models; an availability set does not span zones.

A single VM is a single compute failure point. Premium managed disks can improve the availability SLA for a single VM, but they do not make the VM itself highly available. For stronger application availability, deploy multiple instances and distribute them across failure domains.

### Numbers to know

| Deployment | VM connectivity SLA |
|---|---|
| Single VM | 99.9% when the OS disk is Premium SSD and all data disks are Premium SSD, Premium SSD v2 or Ultra Disk |
| Two or more VMs in an availability set | 99.95% |
| Two or more VMs across two or more availability zones | 99.99% |

- An availability set supports up to 3 fault domains and up to 20 update domains (default 5). The number of fault domains can vary by region. A VM can only be placed in an availability set when it is created.
- A zonal VM is pinned to one zone; its disks must be in the same zone unless they are ZRS disks.
- Scale set orchestration modes: **Flexible** (uses standard VM APIs, supports mixed VM sizes and Spot alongside regular VMs, and supports up to 1,000 instances; can distribute instances across zones or fault domains) and **Uniform** (instances are based on one scale-set model and are managed as a uniform group). Choose the mode based on workload and management requirements; Flexible is not automatically the right choice for every design.
- Put a **Standard** Load Balancer in front. Its frontend can be zone-redundant. Basic Load Balancer is retired.
- Automatic instance repairs replace instances that fail the health probe or the application health extension.

### Application-level requirements

- Keep instances replaceable. Avoid local state that is required after a restart; use shared or replicated state services.
- Configure health probes so unhealthy instances stop receiving traffic.
- Use retry with exponential backoff and jitter for transient faults; avoid aggressive retries that amplify an outage.
- Make operations idempotent where possible, especially when a client cannot know whether a timed-out request completed.
- Use rolling or canary deployment strategies where appropriate, and ensure the previous version can be restored.
- Monitor capacity after a failure. Redundancy without spare capacity can preserve a service endpoint while performance collapses.

### High availability for PaaS compute

| Service | Zone resilience | What you configure |
|---|---|---|
| **App Service** | Zone-redundant plans on Premium v2–v4; Isolated v2 in a zone-redundant App Service Environment v3 | Minimum two instances. All apps in the zone-redundant plan inherit the zone-resilient deployment. Free, Shared, Basic and Standard cannot be zone-redundant. Support also depends on region and the underlying scale unit. |
| **Functions** | Flex Consumption and Elastic Premium support zone redundancy; Dedicated uses App Service zone-redundancy capabilities | Consumption plan does not support availability zones. Enable zone redundancy and use a zone-redundant (ZRS) host storage account; region support varies. |
| **AKS** | In a region that supports availability zones, the control plane is automatically distributed across zones. Node pools can also be spread across zones. | Set availability zones when creating the node pool. Standard or Premium tier provides a financially backed API-server uptime SLA: 99.95% with availability zones and 99.9% without. Free tier is best-effort. Ensure persistent volumes support the required zone behaviour (for example, ZRS disks where appropriate). |
| **Container Apps** | Zone redundancy is an environment setting that spreads app replicas across zones | Enable it when creating the environment; it requires a VNet and an infrastructure subnet. Set a minimum of at least two replicas so they can be distributed across zones; use more where capacity requirements demand it. Cannot be enabled later on an existing environment. |
| **Container Instances** | Supports zonal deployment in supported regions | A container group is placed in a selected zone; deploy separate groups and distribute traffic yourself if you need multi-zone resilience. |

For regional failure, run the app in two regions behind Front Door (HTTP) or Traffic Manager (any protocol), with the data tier replicated to match. Deployment slots and scale-out do nothing for a regional outage.

## Relational database availability

### Azure SQL Database

Azure SQL Database is a managed PaaS service. Microsoft manages much of the underlying availability architecture, but the chosen tier and zone configuration still matter.

| Design choice | HA behaviour / decision |
|---|---|
| General Purpose | Uses remote storage architecture. Zone redundancy can protect both compute and storage from a zone failure where supported. |
| Business Critical | Uses local storage with multiple replicas. Zone redundancy distributes replicas across zones. Suitable for demanding I/O and low-latency workloads, subject to cost. |
| Hyperscale | Uses a distributed architecture with separate compute, page-server and log-service components. Zone redundancy is supported, with configuration constraints. |
| Basic / Standard DTU | Do not support zone redundancy. Premium DTU supports it. |

For vCore-based Azure SQL Database, zone redundancy is supported for General Purpose, Business Critical and Hyperscale, subject to region, hardware and tier constraints. **General Purpose requires standard-series (Gen5) hardware** and a region with availability zones; it can be enabled on new and existing single databases and elastic pools. Business Critical zone redundancy uses existing replicas across zones and can be enabled on existing databases. Hyperscale zone redundancy must be selected at database creation; changing it later requires redeployment through database copy, point-in-time restore or a geo-replica. Basic and Standard (DTU) do not support zone redundancy; Premium (DTU) does.

Zone redundancy protects against a single-zone outage within the primary region. It is not a substitute for a geo-replica or failover group when the requirement is regional resilience. See Note 08 for regional recovery patterns.

**Configuration details to recognise:**
- For General Purpose, Business Critical and Premium DTU, zone redundancy can be enabled on supported existing databases/elastic pools as an online operation with a brief connection interruption. In the portal, open the database → **Compute + storage** → enable **Zone redundant** → Apply.
- Enabling zone redundancy on an elastic pool applies to all databases in that pool.
- For Hyperscale, select zone redundancy when creating the database. Changing an existing Hyperscale database requires redeployment through database copy, point-in-time restore or geo-replica.
- General Purpose requires standard-series (Gen5) hardware. Hyperscale also needs zone-redundant backup storage and at least one HA replica.
- Clients still need retry/reconnect handling. Zone redundancy does not make existing client connections immune to failover.

**Cost distinction:** Azure SQL Database General Purpose has an additional zone-redundancy charge. Premium/Business Critical and Hyperscale with multiple HA replicas distribute existing replicas across zones without a separate zone-redundancy add-on. SQL Managed Instance zone redundancy has an additional charge for both General Purpose and Business Critical.

### Azure SQL Managed Instance

SQL Managed Instance has built-in high availability for local failures. Zone redundancy is supported for General Purpose and Business Critical in selected regions and can be enabled on existing instances; it places the service components/replicas across availability zones. **Next-gen General Purpose zone redundancy is currently preview** and requires Azure Elastic SAN ZRS, which is not available in every region that supports SQL MI zone redundancy. Cross-zone placement can increase transaction commit latency.

### SQL Server on Azure VMs

High availability is yours to build:

| Option | What it protects | Needs |
|---|---|---|
| **Always On availability group** | Database-level failover with readable secondaries | Windows failover cluster across zones or an availability set. Enterprise edition for multiple databases and readable secondaries; Standard allows a basic group with one database. |
| **Failover cluster instance** | Instance-level failover | Shared storage: Azure shared disks, premium file shares or Storage Spaces Direct |

- The listener needs one of: a multi-subnet deployment (preferred; no extra component), a distributed network name, or an Azure Load Balancer with a floating IP.
- Use a cloud witness for cluster quorum.
- For regional DR add an asynchronous replica in a second region, or replicate the VMs with Site Recovery.

### Azure Database for PostgreSQL – Flexible Server

Flexible Server supports a primary and managed standby replica:

- **Zone-redundant HA:** standby is in a different availability zone. Provides protection from a zone failure and automatic failover. Synchronous replication is used, so committed transactions are protected; write/commit latency can increase.
- **Same-zone (zonal) HA:** standby is in the same zone. Protects against server/node failures and supports automatic failover, but both servers can be affected by a zone outage.
- The standby is for failover, not a read-scaling endpoint. Use read replicas for read scaling where appropriate; those are a separate design choice.
- Burstable compute doesn't support HA. Zone-redundant availability depends on region support.

Clients should connect through the server's stable endpoint and implement reconnect/retry handling. Existing client connections may still be interrupted during failover; clients need reconnect and retry handling.

Azure Database for MySQL Flexible Server offers the same two modes, zone-redundant and same-zone HA, on General Purpose and Business Critical. Burstable has none.

Database SLAs by configuration:

| Service | Configuration | SLA |
|---|---|---|
| Azure SQL Database | Any tier | 99.99% |
| Azure SQL Database | Zone-redundant Business Critical or Premium | 99.995% |
| SQL Managed Instance | Any tier | 99.99% |
| PostgreSQL / MySQL Flexible Server | No HA | 99.9% |
| PostgreSQL / MySQL Flexible Server | Same-zone HA | 99.95% |
| PostgreSQL / MySQL Flexible Server | Zone-redundant HA | 99.99% |

For **regional** Azure SQL Database continuity, use active geo-replication or an auto-failover group; zone redundancy only addresses an availability-zone failure within the primary region. See [Note 08 – Backup and Disaster Recovery Design](08-backup-and-disaster-recovery-design.md) for the distinction between geo-replication, failover groups and backup restore.

## Semi-structured and unstructured data availability

### Azure Storage

Choose redundancy based on the failure boundary and whether secondary-region reads are required.

The redundancy options are tabulated in [17 – Storage redundancy](17-service-tier-comparisons.md#storage-redundancy). Failover mechanics are in [06](06-semi-structured-and-unstructured-data.md#6-redundancy-and-durability-choices).

Important distinctions:
- ZRS is the usual choice when the requirement is availability across zones within one region.
- GRS/GZRS replication to the secondary region is asynchronous. A regional failover can therefore involve data loss of recent writes; it is not synchronous cross-region HA.
- GRS and GZRS do not provide secondary read access before failover. Choose RA-GRS or RA-GZRS when that is required.
- Account failover is required to restore write availability after a primary-region outage for geo-redundant storage. See Note 08 for the failover process.
- Redundancy options vary by storage service, account type, region and performance tier. Azure Files and managed disks do not support every Blob Storage redundancy option.

### Azure Cosmos DB

Cosmos DB can distribute data across regions. Select the topology according to read/write availability, latency, consistency and conflict-handling requirements.

- **Single region:** simplest design; zone redundancy can protect against a zone failure where supported, but not a regional outage.
- **Multiple read regions, one write region:** improves global read availability and latency. A write-region outage requires failover; behaviour depends on service-managed failover settings and consistency configuration.
- **Multiple write regions:** clients can write in multiple regions. The service replicates data and resolves conflicts according to the configured policy. Applications and SDKs must be configured to use the preferred regions appropriately.
- **Consistency level:** stronger consistency can constrain availability/latency trade-offs. Select the weakest consistency level that still meets application correctness requirements; don't choose strong consistency by default.

Cosmos DB SLA by topology: 99.99% for a single region (99.995% with availability zones), and 99.999% for reads and writes with multiple write regions. With a single write region, enable **service-managed failover** so a secondary is promoted automatically when the write region fails; it needs at least two regions.

Multi-region deployment improves availability, but it introduces replication, consistency, conflict-resolution and cost considerations. Ensure remaining regions have enough provisioned throughput to absorb traffic after a regional failure. A multi-region database does not automatically make the application tier multi-region; route users to healthy application instances as well.

## Common design traps

- **Two VMs in one zone are not zone-resilient.** Use separate zones to tolerate a zone outage.
- **Availability sets are not availability zones.** Fault/update domains reduce correlated VM failures within a datacentre; zones provide physical separation across datacentres.
- **A VM Scale Set is not automatically highly available.** Instance placement, load balancing, health checks, capacity and application state all matter.
- **Zone redundancy is not regional disaster recovery.** A region outage requires a regional strategy.
- **AKS control-plane SLA is not the same as application availability.** Standard/Premium tier gives a 99.95% API-server SLA with availability zones; you still need resilient node pools, workloads, ingress and persistent storage.
- **Container Apps zone redundancy is set at environment creation.** Existing environments cannot be converted in place; create a new zone-redundant environment and redeploy.
- **Storage replication is not always readable replication.** GRS/GZRS secondary copies aren't readable until failover; RA variants provide read access.
- **Geo-replication is asynchronous for Azure Storage.** Don't promise zero data loss for a regional outage.
- **PostgreSQL HA standby is not a read replica.** Use read replicas for read scaling.
- **Cosmos DB multi-region writes need application awareness.** Configure SDK region preferences and understand conflict resolution.
- **Retry logic is essential.** Managed failover can still break active connections; clients must reconnect safely.

## Design decision sequence

1. Identify the failure you must tolerate: process, VM, datacentre/zone or region.
2. Choose the platform's supported redundancy model for that failure boundary.
3. Ensure every critical dependency has equivalent resilience; avoid a single-zone database behind multi-zone compute, or vice versa.
4. Check capacity after losing an instance or zone.
5. Implement health checks, safe retries, reconnect handling and graceful degradation.
6. Test failover and measure actual application downtime and data consistency.

## Microsoft Learn

- [Azure reliability documentation](https://learn.microsoft.com/azure/reliability)
- [Availability zones overview](https://learn.microsoft.com/azure/availability-zones/az-overview)
- [AKS pricing tiers and uptime SLA](https://learn.microsoft.com/azure/aks/free-standard-pricing-tiers)
- [Configure zone redundancy for Azure Functions](https://learn.microsoft.com/azure/azure-functions/functions-zone-redundancy)
- [Reliability in Azure Container Apps](https://learn.microsoft.com/azure/container-apps/disaster-recovery?tabs=bash)
- [Reliability in Azure App Service](https://learn.microsoft.com/azure/reliability/reliability-app-service)
- [Well-Architected Framework: regions and availability zones](https://learn.microsoft.com/azure/well-architected/resiliency/regions-availability-zones)
- [High availability for Azure VMs and managed disks](https://learn.microsoft.com/azure/virtual-machines/disks-high-availability)
- [Reliability in Azure SQL Database](https://learn.microsoft.com/azure/reliability/reliability-sql-database)
- [Azure SQL Managed Instance: local and zone redundancy](https://learn.microsoft.com/azure/azure-sql/managed-instance/high-availability-sla-local-zone-redundancy)
- [PostgreSQL Flexible Server high availability](https://learn.microsoft.com/azure/postgresql/high-availability/concepts-high-availability)
- [Azure Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy)
- [Reliability in Azure Cosmos DB](https://learn.microsoft.com/azure/reliability/reliability-cosmos-db)
- [Distribute data globally with Azure Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/distribute-data-globally)
