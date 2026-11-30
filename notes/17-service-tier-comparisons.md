# Azure Service Tiers and Capacity Choices

Service Tiers • SKUs • Capacity Limits • Networking Features • Availability • Storage • Compute • Azure Service Comparisons

This is the only place tier, SKU and capacity tables live. The domain notes explain the reasoning and link here. Do not choose from the tier name alone: find the feature, limit or network requirement that rules a tier out.

Preview status and retirement dates are as of November 2026.

---

## Relational databases

### Azure SQL Database

Two purchasing models:

| Model | How capacity is priced | Use when |
|---|---|---|
| **DTU** | CPU, memory and I/O bundled into one performance level | Existing workload already sized in DTUs, or the bundle is enough |
| **vCore** | Compute, hardware and storage chosen separately; provisioned or serverless | Need sizing transparency, Azure Hybrid Benefit, reservations, Hyperscale or serverless |

**DTU tiers**

| Tier | Max database size | Zone redundancy | PITR retention | Fit |
|---|---|---|---|---|
| **Basic** | 2 GB | No | 1–7 days | Dev/test, tiny databases |
| **Standard** | 1 TB | No | 1–35 days | General workloads |
| **Premium** | 4 TB | Yes | 1–35 days | Low-latency I/O, local SSD replicas, one free read replica |

**vCore tiers**

| | General Purpose | Business Critical | Hyperscale |
|---|---|---|---|
| Storage | Remote | Local SSD | Distributed page servers |
| Max size | 4 TB | 4 TB | 128 TB |
| Replicas | Standby compute only | 3 secondaries, 1 readable at no extra cost | 0–4 HA replicas, up to 30 named replicas, geo-replicas |
| Read scale-out | No | Yes (`ApplicationIntent=ReadOnly`) | Yes (HA and named replicas) |
| Serverless | Yes | No | Yes |
| Zone redundancy | Yes, extra charge, Gen5 hardware | Yes, no extra charge | Yes, set at creation only |
| In-Memory OLTP | No | Yes | No |
| Backups | Full/diff/log | Full/diff/log | Snapshot-based; restore time independent of size |
| Fit | Most business apps | High transaction rate, low I/O latency, fast failover | Very large or fast-growing databases, heavy read scale |

Things that decide answers:
- Serverless is General Purpose or Hyperscale only (vCore, Standard-series Gen5 hardware). Auto-pause is generally available on General Purpose but remains preview on Hyperscale. Auto-pause is blocked by geo-replication, failover groups, long-term retention, DNS aliases and some other features.
- Azure Hybrid Benefit and reservations apply to provisioned vCore only. Not DTU, not serverless.
- Moving into Hyperscale is online. Moving out is only back to General Purpose and only within 45 days of the original move.
- DTU and vCore can be switched online. Basic cannot go directly to Hyperscale.
- An elastic pool shares compute between databases with non-coincident peaks. It is not sharding.

References: [DTU tiers](https://learn.microsoft.com/azure/azure-sql/database/service-tiers-dtu) · [vCore tiers](https://learn.microsoft.com/azure/azure-sql/database/service-tiers-sql-database-vcore) · [Hyperscale](https://learn.microsoft.com/azure/azure-sql/database/service-tier-hyperscale).

### Azure SQL Managed Instance

| | General Purpose | Next-gen General Purpose | Business Critical |
|---|---|---|---|
| Storage | Remote (page blobs) | Remote (Elastic SAN) | Local SSD |
| Max storage | 16 TB | 32 TB | Up to 16 TB, depends on hardware |
| Databases per instance | 100 | 500 | 100 |
| Read-scale replica | No | No | Yes |
| In-Memory OLTP | No | No | Yes |
| Zone redundancy | Yes, extra charge | Preview; needs Elastic SAN ZRS | Yes, extra charge |
| Managed Instance link | Yes | Yes (500 links) | Yes; needed for In-Memory OLTP sources |

No Hyperscale tier and no DTU model. Next-gen General Purpose is an upgrade of General Purpose and is billed as General Purpose. The subnet must be delegated and at least /27. The update policy (SQL Server 2022, SQL Server 2025 or Always-up-to-date) is a compatibility choice: it decides whether a link can fail back to SQL Server.

Reference: [SQL Managed Instance tiers](https://learn.microsoft.com/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview).

### PostgreSQL and MySQL Flexible Server

| Compute tier | Fit | Limits that matter |
|---|---|---|
| **Burstable** | Dev/test, small or intermittent workloads | CPU credits. No high availability. No built-in PgBouncer on PostgreSQL. |
| **General Purpose** | Most production workloads | Supports zone-redundant and same-zone HA |
| **Memory Optimized** (PostgreSQL) / **Business Critical** (MySQL) | High concurrency, memory-heavy workloads | Same HA options; highest memory per vCore |

| | PostgreSQL | MySQL |
|---|---|---|
| Backup retention | 7–35 days | 1–35 days |
| Read replicas | Up to 5 | Up to 10 |
| Geo-redundant backup | Create-time choice | Create-time choice |
| Stop/start | Yes; restarts itself after 7 days | Yes; restarts itself after 30 days |
| Network model | Public access or private (VNet) access, fixed at creation | Same |

Storage scales up only. HA roughly doubles the compute cost because the standby is billed.

References: [PostgreSQL compute](https://learn.microsoft.com/azure/postgresql/compute-storage/concepts-compute) · [MySQL service tiers](https://learn.microsoft.com/azure/mysql/flexible-server/concepts-service-tiers-storage).

## Compute and application hosting

### App Service plans

An App Service plan is the compute boundary. Apps in one plan share its instances.

| Feature | Free / Shared | Basic | Standard | Premium v2–v4 | Isolated v2 |
|---|---|---|---|---|---|
| Compute | Shared, CPU-minute quota | Dedicated | Dedicated | Dedicated, faster hardware | Dedicated, single-tenant in your VNet (ASE v3) |
| Custom domain | Shared only | Yes | Yes | Yes | Yes |
| TLS binding on custom domain | No | Yes | Yes | Yes | Yes |
| Always On | No | Yes | Yes | Yes | Yes |
| Scale out | No | Manual, 3 instances | Autoscale rules, 10 | Autoscale rules or automatic scaling, 30 | 100 |
| Deployment slots | 0 | 0 | 5 | 20 | 20 |
| VNet integration / private endpoint | No | Yes | Yes | Yes | Native |
| Backups | No | Yes | Yes | Yes | Yes |
| Zone redundancy | No | No | No | Yes | Yes |
| SLA | None | Yes | Yes | Yes | Yes |

How to use the table:
- "Minimum tier" questions: custom domain → Shared; TLS or Always On or VNet integration → Basic; autoscale or slots → Standard; zone redundancy or more than 10 instances → Premium; network isolation with no shared front ends → Isolated.
- You cannot scale down while a feature of the higher tier is in use, for example more than five slots.
- A swap warms up the **source** slot with the target's settings, then switches routing. Slots share the plan's capacity.

Reference: [App Service plans](https://learn.microsoft.com/azure/app-service/overview-hosting-plans).

### Azure Functions hosting plans

| | Flex Consumption | Premium | Dedicated | Container Apps | Consumption (legacy) |
|---|---|---|---|---|---|
| OS | Linux | Windows, Linux | Windows, Linux | Linux | Windows (Linux retires 30 Sep 2028) |
| Custom container | No | Linux | Linux | Yes, required | No |
| Timeout default / max | 30 min / unbounded | 30 min / unbounded | 30 min / unbounded | 30 min / unbounded | 5 min / 10 min |
| Max instances | 1,000 per function group | Windows: 100; Linux: 20–100 | 10–30 (100 in ASE) | 300–1,000 (default 10; quota-dependent) | 200 Windows, 100 Linux |
| Scale to zero | Yes, unless always-ready instances are set | No, at least one warm instance | No | Yes | Yes |
| VNet integration | Yes | Yes | Yes | Yes | No |
| Inbound private endpoint | Yes | Yes | Yes | Environment-level* | No |
| Deployment slots | No | Yes | Yes | No (revisions) | Windows only |
| Billing | Executions plus always-ready baseline | Pre-warmed and allocated instances | The plan | Container Apps pricing | Executions |

Any HTTP-triggered function has a 230-second response limit whatever the plan timeout. Dedicated needs Always On. Flex scales each function group independently; its 1,000-instance limit is per function group, not the whole app. Premium Linux can scale to 100 only in supported regions. Container Apps Functions can scale to 300–1,000 replicas depending on quota and deployment method (the portal creation path is limited to 300); the default maximum is 10. *Container Apps private endpoints are configured at the environment level; they require a workload profiles environment and public network access disabled. An internal environment using an internal load balancer is a different network-isolation option. [Private endpoints for Container Apps](https://learn.microsoft.com/azure/container-apps/how-to-use-private-endpoint).

Reference: [Functions scale and hosting](https://learn.microsoft.com/azure/azure-functions/functions-scale).

### Azure Container Apps workload profiles

| Profile | Capacity model | Fit |
|---|---|---|
| **Consumption** | Serverless; scale to zero; billed per vCPU-second and GiB-second | Variable workloads, microservices, event-driven apps |
| **Dedicated** | Reserved nodes of a chosen size (general purpose, memory optimised, GPU) | Predictable load, larger replicas, hardware needs |

A workload profiles environment can mix both and supports user-defined routes and NAT Gateway on a /27 or larger subnet. The older Consumption-only environment needs /23.

Reference: [Container Apps workload profiles](https://learn.microsoft.com/azure/container-apps/workload-profiles-overview).

### AKS pricing tiers

| Tier | Control-plane SLA | Use |
|---|---|---|
| **Free** | None | Dev/test, small clusters |
| **Standard** | 99.95% with availability zones, 99.9% without | Production |
| **Premium** | Same as Standard | Production needing long-term support for a Kubernetes version |

The tier covers the control plane only. Node resilience comes from zone-spread node pools.

### Logic Apps

| | Consumption | Standard |
|---|---|---|
| Hosting | Multitenant | Single-tenant (Workflow Standard plan, App Service Environment v3, or hybrid on your own Kubernetes) |
| Workflows per resource | One | Many |
| Workflow types | Stateful | Stateful and stateless |
| VNet integration / private endpoints | No | Yes |
| Reach on-premises systems | On-premises data gateway | VNet integration, or the gateway |
| Billing | Per action and connector execution | Plan capacity plus managed-connector calls |
| Fit | Low or spiky volume, simple integrations | Private networking, high throughput, many related workflows |

The integration service environment is retired; a question that needs "Logic Apps inside a VNet" now means Standard.

### Managed disk types

| Type | OS disk | Performance model | ZRS | Fit |
|---|---|---|---|---|
| **Ultra Disk** | No | IOPS and throughput set independently, changeable online | No | Top-tier databases, sub-millisecond latency |
| **Premium SSD v2** | No | IOPS and throughput set independently of size | No | Most production data disks; usually cheaper than Premium SSD for the same performance |
| **Premium SSD** | Yes | Fixed by disk size; bursting | Yes | Production OS disks and general production workloads |
| **Standard SSD** | Yes | Fixed by size | Yes | Web servers, dev/test, light production |
| **Standard HDD** | Yes | Fixed by size | No | Backup, archival, infrequent access |

Ultra Disk and Premium SSD v2 are zonal data disks with no host caching. A single-instance VM gets the 99.9% SLA only when every disk is Premium SSD or better. The VM size caps IOPS and throughput regardless of disk type.

**Shared disks and ZRS.**
- Shared disks allow one managed disk to attach to multiple VMs at the same time. Use them for clustered applications such as SQL Server failover cluster instances; the application/cluster software still coordinates access.
- Shared disks are available for Ultra Disk, Premium SSD v2, Premium SSD and Standard SSD. Host caching isn't supported on shared disks. Ultra Disk and Premium SSD v2 shared disks can't be shared across availability zones.
- ZRS managed disks are supported only for **Premium SSD and Standard SSD**. A shared ZRS disk can be attached to VMs in different zones for a cross-zone cluster. ZRS is not supported for Ultra Disk, Premium SSD v2 or Standard HDD.
- Shared-disk support does not mean every workload can safely write to the same disk. Use a cluster-aware filesystem/application and persistent reservations where required.

**Disk encryption.**
- Managed disks are encrypted at rest by default using server-side encryption (SSE) with platform-managed keys. Use a Disk Encryption Set (DES) with Key Vault or Managed HSM when customer-managed keys (CMK) are required.
- **Encryption at host** extends encryption to temporary disks, disk caches and data moving between the VM host and Storage. It can use platform-managed or customer-managed keys and doesn't use the VM's CPU.
- **Azure Disk Encryption (ADE)** encrypts inside the guest OS using BitLocker (Windows) or dm-crypt (Linux). It is scheduled to retire on **15 September 2028**; for new designs prefer SSE/CMK and encryption at host.
- Confidential disk encryption is an option for supported Confidential VM scenarios; don't confuse it with ordinary SSE or encryption at host.

References: [Shared disks](https://learn.microsoft.com/azure/virtual-machines/disks-shared) · [Managed disk redundancy](https://learn.microsoft.com/azure/virtual-machines/disks-redundancy) · [Managed disk encryption options](https://learn.microsoft.com/azure/virtual-machines/disk-encryption-overview).


## API and network services

### API Management

| | Consumption | Developer | Basic | Standard | Premium | Basic v2 | Standard v2 | Premium v2 |
|---|---|---|---|---|---|---|---|---|
| SLA | Yes | **No** | Yes | Yes | Yes | Yes | Yes | Yes |
| VNet injection | No | Yes | No | No | Yes | No | No | Yes |
| Outbound VNet integration | No | – | No | No | – | No | Yes | Yes |
| Inbound private endpoint | No | Yes | Yes | Yes | Yes | No | Yes | Yes |
| Availability zones | No | No | No | No | Yes | No | No | Yes |
| Multi-region | No | No | No | No | **Yes** | No | No | No |
| Self-hosted gateway | No | Yes (one node) | No | No | Yes | No | No | No |
| Workspaces | No | No | No | No | Yes | Yes | Yes | Yes |
| Backup and restore | No | Yes | Yes | Yes | Yes | No | No | No |
| Max scale units | Automatic | 1 | 2 | 4 | 12 per region | 10 | 10 | 30 |
| Built-in cache | None | 10 MB | 50 MB | 1 GB | 5 GB | 250 MB | 1 GB | 5 GB |

Read it this way:
- Reach private backends from a managed gateway without injecting it → Standard v2 or Premium v2.
- Gateway itself inside a VNet → classic Premium, Premium v2, or Developer for non-production.
- Multi-region managed deployment → classic Premium only.
- Self-hosted gateway → classic Developer or Premium only. Never a v2 tier.
- Availability zones → classic Premium or Premium v2.
- Consumption has no built-in cache and no by-key rate-limit or quota policies.
- Developer has no SLA and no autoscale. It is never the production answer.

References: [APIM feature comparison](https://learn.microsoft.com/azure/api-management/api-management-features) · [Gateway comparison](https://learn.microsoft.com/azure/api-management/api-management-gateways-overview).

### Azure Bastion

| | Developer | Basic | Standard | Premium |
|---|---|---|---|---|
| Cost | Free | Paid | Paid | Paid |
| Infrastructure | Shared | Dedicated, 2 instances fixed | Dedicated, 2–50 instances | Dedicated, 2–50 instances |
| `AzureBastionSubnet` (/26+) and public IP | No | Yes | Yes | Subnet yes; public IP optional |
| Peered VNets | No | Yes | Yes | Yes |
| Concurrent sessions | One VM at a time | 40 RDP / 80 SSH | 20 RDP / 40 SSH per instance | Same as Standard |
| Native client, IP-based connect, shareable links, custom ports, file transfer | No | No | Yes | Yes |
| Session recording | No | No | No | Yes |
| Private-only deployment | No | No | No | Yes |

Kerberos authentication and availability zones exist on every SKU, so neither tells SKUs apart. Upgrades are supported; downgrades need delete and recreate. Moving off Developer needs the subnet and a Standard static public IP first.

Selection clues: dev/test and one VM → Developer; basic production access → Basic; native client, IP connect, custom ports or scaling → Standard; session recording or no public IP on Bastion → Premium.

Reference: [Bastion SKU comparison](https://learn.microsoft.com/azure/bastion/bastion-sku-comparison).

### Azure Firewall

| Capability | Basic | Standard | Premium |
|---|---|---|---|
| Throughput | 250 Mbps | 30 Gbps | 100 Gbps |
| Stateful network rules, DNAT/SNAT, availability zones | Yes | Yes | Yes |
| Application-rule FQDN filtering | Yes | Yes | Yes |
| FQDN filtering in network rules | No | Yes | Yes |
| DNS proxy and custom DNS | No | Yes | Yes |
| Web categories | No | Yes | Yes |
| Threat intelligence | Alert only | Alert and deny | Alert and deny |
| Forced tunnelling | Yes | Yes | Yes |
| Deploy without a public IP in forced-tunnel mode | No | Yes | Yes |
| IDPS | No | No | Yes |
| TLS inspection, full URL filtering | No | No | Yes |

Forced tunnelling is not what separates Basic from Standard; DNS proxy, network-rule FQDNs, threat-intelligence deny and scale are. Older material may say Basic has no forced tunnelling. Premium TLS inspection needs an intermediate CA certificate in Key Vault and can break certificate-pinned applications.

Reference: [Firewall features by SKU](https://learn.microsoft.com/azure/firewall/features-by-sku).

### Application Gateway

| SKU | Capabilities | Choose it when |
|---|---|---|
| **Basic (preview)** | Entry-level Layer 7; no autoscale; 99.9% SLA | Only when preview status and the lower SLA are acceptable |
| **Standard_v2** | Autoscaling, zone redundancy, static VIP, header/URL rewrite, mTLS, Private Link, private-only deployment; 99.95% SLA | Production Layer 7 routing without WAF |
| **WAF_v2** | Standard_v2 plus Web Application Firewall | Need managed-rule protection at a regional entry point |

v1 retired on 28 April 2026. WAF policy can attach globally, per listener (per site) or per path rule (per URI). Detection mode logs only; Prevention mode blocks.

Reference: [Application Gateway v2 overview](https://learn.microsoft.com/azure/application-gateway/overview-v2).

### Azure Front Door

| | Standard | Premium |
|---|---|---|
| Global HTTP(S) routing, caching, compression, rules engine, managed certificates | Yes | Yes |
| WAF custom rules (IP, geo, rate limit) | Yes | Yes |
| WAF managed rule sets and bot protection | No | Yes |
| Private Link to origins | No | Yes |
| Security reports | No | Yes |

"Origin must not be reachable from the internet" or "managed OWASP rules at the edge" → Premium. Front Door (classic) retires on 31 March 2027.

### DDoS Protection

| | Infrastructure (default) | IP Protection | Network Protection |
|---|---|---|---|
| Cost | Free | Per protected public IP | Fixed monthly plan covering up to 100 public IPs across linked VNets |
| Adaptive tuning, telemetry, alerts | No | Yes | Yes |
| Rapid Response support, cost protection, WAF discount | No | No | Yes |

A handful of public IPs → IP Protection. Many IPs, or a need for cost protection or the response team → Network Protection. Both cover Layers 3 and 4 only; Layer 7 needs WAF.

### VPN Gateway SKUs

| Generation | SKU | S2S / VNet-to-VNet tunnels | P2S IKEv2/OpenVPN connections | Aggregate throughput benchmark | BGP | Zone-redundant |
|---|---|---:|---:|---:|---|---|
| Gen1 | **Basic** | 10 | IKEv2 supported; OpenVPN not supported (up to 128 SSTP connections) | 100 Mbps | No | No |
| Gen1 | **VpnGw1AZ** | 30 | 250 | 650 Mbps | Yes | Yes |
| Gen1 | **VpnGw2AZ** | 30 | 500 | 1 Gbps | Yes | Yes |
| Gen1 | **VpnGw3AZ** | 30 | 1,000 | 1.25 Gbps | Yes | Yes |
| Gen2 | **VpnGw2AZ** | 30 | 500 | 1.25 Gbps | Yes | Yes |
| Gen2 | **VpnGw3AZ** | 30 | 1,000 | 2.5 Gbps | Yes | Yes |
| Gen2 | **VpnGw4AZ** | 100 | 5,000 | 5 Gbps | Yes | Yes |
| Gen2 | **VpnGw5AZ** | 100 | 10,000 | 10 Gbps | Yes | Yes |

The IKEv2/OpenVPN connection limit is separate from the SSTP limit (up to 128 SSTP connections on these SKUs). Throughput figures are aggregate benchmarks, not per-tunnel guarantees.

- Non-AZ VpnGw1–5 SKUs stopped accepting new deployments on **1 November 2025**. Their migration window ran from September 2025 to September 2026, and the old SKUs are scheduled for deprecation after September 2026. For new deployments, use an AZ-supported SKU. Note that Gen1 and Gen2 throughput differs for VpnGw2AZ and VpnGw3AZ. Check the region and generation before comparing capacity. [SKU consolidation](https://learn.microsoft.com/azure/vpn-gateway/gateway-sku-consolidation).
- Basic has no BGP, no OpenVPN point-to-site, no RADIUS, no IPv6 and no active-active. It supports IKEv2 point-to-site and up to 128 SSTP connections. Avoid it for production.
- You can resize within VpnGw1AZ–5AZ. You cannot resize between Basic and the VpnGw family; that is delete and recreate.
- Throughput is an aggregate benchmark, not a per-tunnel guarantee. More than 100 site-to-site tunnels → Virtual WAN.

Reference: [VPN Gateway SKUs](https://learn.microsoft.com/azure/vpn-gateway/about-gateway-skus) · [SKU consolidation](https://learn.microsoft.com/azure/vpn-gateway/gateway-sku-consolidation).

### ExpressRoute circuit SKUs

| SKU | Reach | Data plan | Notes |
|---|---|---|---|
| **Local** | Azure regions at or near the peering location | Unlimited only; egress included | Cheapest for heavy transfer to one nearby region |
| **Standard** | All regions in the same geopolitical area | Metered or unlimited | Default choice |
| **Premium** | All regions globally | Metered or unlimited | Higher route limit (10,000 vs 4,000 on private peering) and more VNet links per circuit |

Bandwidth can be increased in place; decreasing means a new circuit. Metered can move to unlimited, not back. ExpressRoute Direct gives dedicated 10 or 100 Gbps port pairs and is the only option with MACsec.

### ExpressRoute virtual network gateway SKUs

The circuit bandwidth and the gateway are separate capacity choices.

| Gateway SKU | Throughput | FastPath | Max circuit connections |
|---|---:|---|---:|
| **ErGw1AZ** | 1 Gbps | No | 4 |
| **ErGw2AZ** | 2 Gbps | No | 8 |
| **ErGw3AZ** | 10 Gbps | Yes | 16 |
| **ErGwScale** | 1 Gbps per scale unit, 1–40 units, autoscale | Yes, from 10 units | 4, 8 or 16 depending on units |

Reference: [ExpressRoute gateway SKUs](https://learn.microsoft.com/azure/expressroute/expressroute-about-virtual-network-gateways).

### Azure Virtual WAN

| Type | Connectivity | Routing / security |
|---|---|---|
| **Basic** | Site-to-site VPN only | No ExpressRoute, point-to-site, inter-hub or VNet-to-VNet transit, no secured hub |
| **Standard** | Site-to-site, point-to-site, ExpressRoute | Full mesh between hubs, VNet transit, Azure Firewall or NVA in the hub, routing intent |

Basic upgrades to Standard; there is no downgrade.

Reference: [Virtual WAN types](https://learn.microsoft.com/azure/virtual-wan/virtual-wan-about).

## Messaging and event ingestion

### Azure Service Bus

| | Basic | Standard | Premium |
|---|---|---|---|
| Queues | Yes | Yes | Yes |
| Topics, sessions, transactions, duplicate detection, auto-forwarding | No | Yes | Yes |
| Capacity | Shared | Shared, pay per operation | Dedicated messaging units (1, 2, 4, 8, 16) |
| Max message size | 256 KB | 256 KB | 100 MB |
| Private endpoints and VNet service endpoints | No | No | Yes |
| IP firewall rules | No | Yes | Yes |
| JMS 2.0 | No | No | Yes |
| Geo-DR (metadata) and Geo-Replication (metadata + data) | No | No | Yes |
| Customer-managed keys | No | No | Yes |
| Availability zones | Yes | Yes | Yes |

Private Endpoints or VNet service-endpoint rules require Premium. Standard also supports IP firewall rules, but not the Premium trusted-services exception. The 100 MB Premium message limit applies to AMQP; HTTP has a 1 MB maximum, and large-message support doesn't support batching. Partitioning is chosen per entity on Standard and per namespace, at creation, on Premium. Geo-DR versus Geo-Replication is covered in [08](08-backup-and-disaster-recovery-design.md).

Reference: [Service Bus Premium](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-premium-messaging).

### Azure Event Hubs

| | Basic | Standard | Premium | Dedicated |
|---|---|---|---|---|
| Capacity unit | Throughput unit | Throughput unit (auto-inflate to 40) | Processing unit | Capacity unit |
| Retention | 1 day | 7 days | 90 days | 90 days |
| Consumer groups per hub | 1 | 20 | 100 | 1,000 |
| Max event size | 256 KB | 1 MB | 1 MB | 20 MB |
| Partitions per hub | 32 | 32 | 100 | 1,024 |
| Kafka endpoint | No | Yes | Yes | Yes |
| Capture | No | Yes, charged | Included | Included |
| Private Link, IP firewall | No | Yes | Yes | Yes |
| Customer-managed keys | No | No | Yes | Yes |
| Geo-DR (metadata only) | No | Yes | Yes | Yes |
| Geo-Replication (metadata + data) | No | No | Yes | Yes |

One throughput unit is 1 MB/s or 1,000 events/s in, 2 MB/s or 4,096 events/s out. Partition count is fixed after creation on Basic and Standard. Capture writes the stream to Blob or Data Lake; it does not process it. Premium uses processing units (PUs), while Dedicated uses capacity units (CUs); don't compare these as if they were interchangeable.

Reference: [Event Hubs tier comparison](https://learn.microsoft.com/azure/event-hubs/compare-tiers).

### Azure Event Grid

| Tier | What it gives |
|---|---|
| **Basic** | System topics, custom topics, domains and partner topics with push delivery |
| **Standard (namespaces)** | Namespace topics with pull delivery, MQTT broker, higher throughput through throughput units |

### Azure IoT Hub

| Tier | Features | Choose it when |
|---|---|---|
| **Free (F1)** | Standard feature set; 500 devices, 8,000 messages/day; one per subscription; cannot be upgraded | Evaluation only |
| **Basic (B1–B3)** | Device-to-cloud telemetry, per-device identity, message routing; supports integration with the separate Device Provisioning Service (DPS). No cloud-to-device messaging, twins, direct methods or IoT Edge | Devices only send telemetry |
| **Standard (S1–S3)** | All IoT Hub capabilities, including twins, direct methods, cloud-to-device and IoT Edge; also supports integration with DPS | Bidirectional communication or device management |

Size 1/2/3 sets the daily quota per unit: 400,000, 6 million, 300 million messages. Basic upgrades to Standard in place; Standard cannot go down to Basic. The device-to-cloud partition count (maximum 32) is fixed at creation.

Reference: [IoT Hub scaling and tiers](https://learn.microsoft.com/azure/iot-hub/iot-hub-scaling).

## Data capacity and caching

### Cosmos DB throughput modes

| Mode | Billing | Best fit | Limitation |
|---|---|---|---|
| **Provisioned (manual)** | Reserved RU/s per hour | Sustained, predictable load | Pay for idle capacity |
| **Autoscale** | Highest RU/s reached each hour, between 10% and 100% of the configured maximum, at a higher unit rate than manual | Variable load with a known peak | A hot partition still throttles |
| **Serverless** | RUs consumed | Intermittent, low average use | Single region only; per-container throughput and storage ceilings; no multi-region writes |

Capacity mode (provisioned or serverless) and API are account-level choices made at creation. Dedicated container throughput isolates a workload; shared database throughput is cheaper for many small containers but has no per-container guarantee. Free tier gives 1,000 RU/s and 25 GB on one account per subscription.

Backup is a tier-like choice: periodic (default) or continuous with a 7-day or 30-day window. See [06](06-semi-structured-and-unstructured-data.md).

Reference: [Provisioned throughput vs serverless](https://learn.microsoft.com/azure/cosmos-db/throughput-serverless).

### Azure Managed Redis

| Tier | Memory to vCPU | Fit |
|---|---|---|
| **Memory Optimized** | 8:1 | Memory-heavy caches, dev/test |
| **Balanced** | 4:1 | Default for most workloads |
| **Compute Optimized** | 2:1 | Highest throughput |
| **Flash Optimized** | NVMe-backed | Very large datasets at lower cost per GB |

Feature support differs by tier; don't assume the performance tiers have identical capabilities. High availability and private networking are supported across the service, but active geo-replication is **not** supported on Flash Optimized or Balanced B0/B1. Active geo-replication requires HA, supports only RediSearch and RedisJSON, and cannot be combined with data persistence. Flash Optimized supports RedisJSON only; it doesn't support RediSearch, RedisBloom, RedisTimeSeries or active geo-replication. [Managed Redis geo-replication](https://learn.microsoft.com/azure/redis/how-to-active-geo-replication) · [Flash Optimized features](https://learn.microsoft.com/azure/redis/best-practices-flash-optimized).

Older questions use Azure Cache for Redis tiers, which retire on 30 September 2028 (Enterprise on 31 March 2027):

| Legacy tier | What it added |
|---|---|
| Basic | Single node, no SLA |
| Standard | Replicated pair with SLA |
| Premium | Clustering, persistence, VNet injection, passive geo-replication, zones |
| Enterprise / Enterprise Flash | Redis modules, active geo-replication |

## Other service plans

### Azure Static Web Apps

| Plan | Fit | Key differences |
|---|---|---|
| **Free** | Personal projects, prototypes | No SLA, no private endpoint, managed HTTP Functions only |
| **Standard** | Production | SLA, private endpoint, custom authentication providers and roles, more staging environments and custom domains, bring your own Functions app |

Managed Functions are HTTP only. Timers, queues or Durable Functions need a linked Functions app, which needs Standard.

Reference: [Static Web Apps plans](https://learn.microsoft.com/azure/static-web-apps/plans).

### Azure SignalR Service

| | Free | Standard | Premium |
|---|---|---|---|
| Connections per unit | 20 | 1,000 | 1,000 |
| Max units | 1 | 100 | 100 (P1), 1,000 (P2) |
| Messages per unit per day | 20,000 | 1 million included | 1 million included |
| SLA | None | 99.9% | 99.95% |
| Availability zones, autoscale, custom domain, geo-replication | No | No | Yes |

Moving between Free and a paid tier changes the service IP and causes downtime. Standard to Premium does not.

Service mode is a separate choice: Default (your hub servers), Serverless (no hub server, usually with Functions), Classic (legacy).

Reference: [Scaling SignalR](https://learn.microsoft.com/azure/azure-signalr/signalr-howto-scale-signalr).

### Azure Key Vault and Managed HSM

| Option | Key protection | Stores | Use it when |
|---|---|---|---|
| **Key Vault Standard** | Software-protected keys | Keys, secrets, certificates | General secret, certificate and key management |
| **Key Vault Premium** | HSM-protected keys in shared HSMs | Keys, secrets, certificates | Need HSM-backed keys, not a dedicated HSM |
| **Managed HSM** | Dedicated single-tenant HSM pool | Keys only | Key sovereignty, dedicated capacity, separation of duties |

Standard and Premium differ only in HSM-backed keys. Managed HSM is a separate service with its own local RBAC and a security domain you must back up. Cloud HSM is the IaaS-style option for applications that need PKCS#11.

Reference: [Key management solution comparison](https://learn.microsoft.com/azure/security/fundamentals/key-management-choose).

### Azure App Configuration

All tiers support availability-zone redundancy. Developer supports Private Link despite being a non-production tier; Free does not. Geo-replication is available on Standard and Premium.

| Tier | What it adds |
|---|---|
| **Free** | Small quota, no SLA, no Private Link, no geo-replication |
| **Developer** | Low-cost non-production tier; no SLA; supports Private Link |
| **Standard** | 99.9% SLA (99.95% with geo-replication); Private Link, CMK, soft delete/purge protection and geo-replication |
| **Premium** | Higher request/throughput limits; 99.9% SLA (99.99% with geo-replication); includes a replica |

### Azure Container Registry

| Tier | Use |
|---|---|
| **Basic** | Development; lowest storage and throughput |
| **Standard** | Most production workloads |
| **Premium** | Geo-replication, private endpoints, customer-managed keys, connected registry, highest throughput. Legacy Docker Content Trust (DCT) is being retired: it cannot be enabled on new registries from 31 May 2026 and is removed on 31 March 2028. Use Notary Project-based signing for new designs. |

"Registry reachable only privately" or "one registry replicated to several regions" → Premium.

### Log Analytics table plans

| Plan | Query | Alerts | Fit |
|---|---|---|---|
| **Analytics** | Full KQL, fast | Yes | Data you monitor and alert on |
| **Basic** | Full KQL; workspace query scope; query charges apply | Simple log alerts only | Troubleshooting and incident response; no resource-context queries |
| **Auxiliary** | Full KQL; workspace query scope; slower, query charges apply | No | Low-touch verbose, audit or compliance data; use search jobs for long-term retrieval |

Analytics retention is 30 days by default (90 days for Sentinel and Application Insights) and can be extended up to 730 days. Total retention can reach 12 years. Use search jobs to retrieve long-term data; restore is available for Analytics and Basic, but not Auxiliary. Basic supports simple log alerts; Auxiliary doesn't support alerts. Commitment tiers start at 100 GB/day; a dedicated cluster needs the same minimum and adds customer-managed keys and availability zones. [Azure Monitor Logs feature comparison](https://learn.microsoft.com/azure/azure-monitor/logs/data-platform-logs) · [Restore logs](https://learn.microsoft.com/azure/azure-monitor/logs/restore).

### Azure Backup VM policy types

| | Standard policy | Enhanced policy |
|---|---|---|
| Frequency | Once a day | Up to every 4 hours |
| Instant-restore snapshot retention | 1–5 days | 1–30 days |
| Zone-redundant snapshots | No | Yes |
| Trusted Launch VMs | Supported through CLI, PowerShell and REST API (not portal) | Supported; portal path available |
| Ultra Disk and Premium SSD v2 | No | Yes (required) |

### Azure Files

| Tier | Media / billing | Redundancy | Protocol |
|---|---|---|---|
| **HDD (standard)** | Pay-as-you-go or provisioned v2; Transaction Optimized, Hot and Cool access tiers | LRS, ZRS, GRS, GZRS | SMB |
| **SSD (premium)** | Provisioned | LRS, ZRS | SMB and NFS 4.1 |

NFS shares need SSD and have no identity-based authentication. SSD shares live in a premium file-share account, not a general-purpose v2 account.

Reference: [Azure Files planning](https://learn.microsoft.com/azure/storage/files/storage-files-planning).

### Azure NetApp Files service levels

Service level is set on the **capacity pool**.

| Service level | Throughput model | Choose it when |
|---|---|---|
| **Standard** | 16 MiB/s per TiB | General enterprise NAS |
| **Premium** | 64 MiB/s per TiB | Higher throughput |
| **Ultra** | 128 MiB/s per TiB | Highest fixed-ratio performance |
| **Flexible** | Capacity and throughput set independently; manual QoS pools only | Small volumes that need high throughput |
| **Elastic (preview)** | Zone-redundant, 32 MiB/s per TiB | Zone resilience without cross-zone replication |

With auto QoS, volume throughput follows the volume quota. With manual QoS, you assign throughput per volume within the pool total.

Reference: [Azure NetApp Files service levels](https://learn.microsoft.com/azure/azure-netapp-files/azure-netapp-files-service-levels).

## Storage access tiers and redundancy

### Blob access tiers

| Tier | State | Minimum retention | Notes |
|---|---|---|---|
| **Hot** | Online | None | Highest storage cost, lowest access cost |
| **Cool** | Online | 30 days | Early-deletion charge is prorated |
| **Cold** | Online | 90 days | Same latency as Hot and Cool |
| **Archive** | Offline | 180 days | Rehydrate first: standard priority up to 15 hours, high priority under 1 hour for blobs below 10 GB |

Archive is a blob-level tier, block blobs only, and exists only on LRS, GRS and RA-GRS accounts. Premium block blob accounts have no access tiers.

### Storage redundancy

| Option | Copies | Survives | Secondary readable before failover | Durability |
|---|---|---|---|---|
| **LRS** | 3 in one datacentre | Disk, node, rack failure | No secondary | 11 nines |
| **ZRS** | 3 across zones, synchronous | Zone failure | No secondary | 12 nines |
| **GRS** | LRS + asynchronous LRS copy in the paired region | Regional outage | No | 16 nines |
| **RA-GRS** | GRS | Regional outage | Yes, read-only | 16 nines |
| **GZRS** | ZRS + asynchronous LRS copy in the paired region | Zone and regional outage | No | 16 nines |
| **RA-GZRS** | GZRS | Zone and regional outage | Yes, read-only | 16 nines |

- Premium accounts (block blob, file share, page blob) support LRS and ZRS only.
- LRS, GRS and RA-GRS switch between each other with a setting change. Moving to or from ZRS-based options is a conversion that takes time and is blocked while the account holds archived blobs.
- Access tier is about cost and access frequency. Redundancy is about failure scope. They are separate choices with the Archive constraint above.

Reference: [Azure Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy).

## Final selection checks

- Which single feature does the scenario require, and which tiers lack it?
- Is the feature GA or preview?
- Is the choice fixed at creation (zone redundancy, partition count, capacity mode, network model)?
- Do limits fit: message size, connections, instances, database size, retention?
- Does a tier change mean downtime, a new resource or a one-way move?
- Is the higher tier needed for a capability, or only for capacity the workload does not need?
