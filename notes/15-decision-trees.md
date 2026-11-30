# AZ-305 Decision Trees

Identity • Governance • Data Storage • Business Continuity • Compute • Application Architecture • Migration • Networking

Use these as quick selection paths when a scenario gives you a requirement and asks for the most appropriate Azure design. Start with the constraint that matters most: compatibility, control, availability, latency, scale, security or cost. Then confirm SKU, region and feature dependencies in the relevant domain note.

---

## 1. Identity and access

**Who or what needs an identity?**

- **Employee, administrator or external user** → Microsoft Entra ID user identity.
- **Azure-hosted workload accessing Azure resources** → managed identity where supported.
  - Azure resource with a lifecycle tied to one resource → system-assigned managed identity.
  - Identity shared across resources or with an independent lifecycle → user-assigned managed identity.
- **Application or service requiring an application identity** → service principal / app registration; prefer certificate or federated credentials over a long-lived client secret where possible.

**What is being controlled?**

- Sign-in conditions (who, where, device, risk) → Conditional Access.
- Access to Azure resource management operations → Azure RBAC.
- Permissions inside an application or Microsoft Graph → application permissions / delegated permissions, as appropriate.
- Elevated, time-limited admin access → Privileged Identity Management (PIM), where licensed and supported.
- Secrets, keys or certificates → Key Vault; use Managed HSM when dedicated HSM-backed key control is required.

See [02 – Identity and access](02-identity-and-access-design.md).

## 2. Governance and compliance

**Where should policy and administration boundaries sit?**

- Apply governance consistently across many subscriptions → management group.
- Separate billing, quotas, policy or administrative boundaries → subscription.
- Group resources with the same lifecycle and deployment → resource group.
- Add metadata for ownership, cost allocation or environment → tags (they do not enforce compliance by themselves).

**How should a rule behave?**

- Audit non-compliant resources without blocking → `audit`.
- Prevent a non-compliant create/update → `deny`.
- Add or modify a property during create/update → `modify` (subject to policy support and remediation requirements).
- Deploy a related configuration when a resource is created → `deployIfNotExists` (requires the appropriate managed identity and remediation setup).
- Apply an exemption to a justified scope → policy exemption, with governance and expiry controls.

Use resource locks to protect against accidental deletion or modification; do not treat locks as a replacement for RBAC or backup.

See [03 – Governance and compliance](03-governance-and-compliance-design.md).

**Need to track project cost across subscriptions?**

- Attribute spend to a project/application → standardise resource tags and use Cost Management cost analysis.
- Notify when actual/forecast spend reaches a threshold → Cost Management budget.
- Enforce a resource configuration or required tag → Azure Policy.
- Remember: a budget sends alerts; it does not stop resources or cap spend.

## 3. Monitoring and logging

**What signal do you need?**

- Numeric value over time, such as CPU or request count → metrics.
- Detailed events and queryable records → logs in Log Analytics.
- Resource creation, update or deletion in Azure → Activity Log.
- Application requests, dependencies, exceptions and distributed traces → Application Insights / Azure Monitor application telemetry.

**Where should platform or resource logs go?**

- Configure diagnostic settings on the resource and route supported categories to Log Analytics, Storage or Event Hubs.
- Need central analysis across resources → Log Analytics workspace design with appropriate access and retention boundaries.
- Need downstream SIEM or streaming consumer → Event Hubs export.
- Need low-cost retention/archive or later reprocessing → Storage, with lifecycle and retention design.

**How should collection be configured for VMs?**

- Use Azure Monitor Agent with Data Collection Rules (DCRs) for supported guest OS data collection; avoid designing around the legacy Log Analytics agent.

See [04 – Logging and monitoring](04-logging-and-monitoring-design.md).

## 4. Relational data

**How much SQL Server compatibility and instance-level control is required?**

- Database-level managed platform; minimal administration → Azure SQL Database.
  - Variable or intermittent workload with supported workload pattern → consider serverless compute.
  - Predictable database workload → provisioned compute.
  - Many databases with shared, variable utilisation → consider an elastic pool.
- Need instance-level features or multiple databases with cross-database dependencies, but want a managed platform → Azure SQL Managed Instance.
- Need OS/instance control, unsupported SQL Server features or specialised third-party software → SQL Server on Azure VM.

**Is the application designed for PostgreSQL or MySQL?**

- Prefer managed open-source database service → Azure Database for PostgreSQL Flexible Server or Azure Database for MySQL Flexible Server, based on engine compatibility.
- Need a different engine or extension/feature not supported by the managed service → reassess compatibility; a VM may be required.

Choose compute tier, storage and scaling from measured workload requirements. See [05 – Relational data](05-relational-data-design.md).

### Azure SQL regional resilience

- Need one database with a readable geo-secondary and database-level failover control → **Active geo-replication**.
- Need multiple databases to fail over together and stable read-write/read-only listener endpoints → **Auto-failover group**.
- Need restore to a historical point after deletion/corruption → **PITR/LTR**, not geo-replication alone.

## 5. Semi-structured and unstructured data

**What is the access pattern?**

- Object/file data, images, backups, documents or data-lake files → Azure Blob Storage; use ADLS Gen2 hierarchical namespace when filesystem semantics and analytics workloads need it.
- SMB/NFS file shares for applications → Azure Files; use Azure NetApp Files for demanding enterprise file workloads requiring its specific performance and protocol capabilities.
- JSON/document database with flexible schema and globally distributed access → Azure Cosmos DB for NoSQL, after validating partition key and consistency requirements.
- Simple key/attribute storage with low complexity → Azure Table Storage.

**How frequently is blob data accessed?**

- Frequent → Hot.
- Infrequent but still online → Cool or Cold, depending on access and cost profile.
- Rarely accessed and acceptable offline rehydration delay → Archive.

**What failure boundary must survive?**

- Local datacentre failure → ZRS (where supported).
- Regional failure → GRS/GZRS; choose read-access variants if secondary-region reads are required before failover.

Check minimum storage duration, retrieval charges, redundancy availability and service feature support before selecting a tier. See [06 – Semi-structured and unstructured data](06-semi-structured-and-unstructured-data.md).

## 6. Data integration and analytics

**How does data arrive and how quickly must it be processed?**

- Scheduled/orchestrated batch movement and transformation → Azure Data Factory pipelines.
- Large-scale distributed transformation or lakehouse engineering → Azure Databricks or Synapse Spark, depending on platform and workload requirements.
- SQL over files in a data lake without provisioning a dedicated warehouse → Synapse serverless SQL pool.
- Predictable, provisioned analytical SQL warehouse → Synapse dedicated SQL pool.
- High-volume telemetry/event ingestion → Event Hubs.
- Real-time filtering, aggregation and streaming queries → Stream Analytics (or a suitable stream-processing platform such as Databricks).
- Interactive exploration of time-series/log telemetry using KQL → Azure Data Explorer.

Do not confuse orchestration (Data Factory) with stream ingestion (Event Hubs) or stream processing (Stream Analytics). See [07 – Data integration and analytics](07-data-integration-and-analytics.md).

## 7. Backup and disaster recovery

**What is the recovery requirement?**

- Recover deleted, corrupted or changed data to an earlier point → backup / point-in-time restore / versioning, depending on workload.
- Recover a workload in another region after a major outage → disaster recovery design, such as Azure Site Recovery or database-native geo-recovery.
- Keep service running during a component or zone failure → high availability, not backup.

**Which objective dominates?**

- Very low RPO/RTO → synchronous or near-synchronous replication and a pre-planned failover design, where supported and affordable.
- Higher RPO/RTO acceptable → asynchronous replication, restore-based recovery or lower-cost backup strategy may be sufficient.

Map the required recovery point and recovery time to the specific service's supported restore/failover options. Test recovery; a configured backup is not proof of recoverability.

See [08 – Backup and disaster recovery](08-backup-and-disaster-recovery-design.md) and [09 – High availability](09-high-availability-design.md).

## 8. High availability

**What failure must the service tolerate?**

- Single VM/host failure → multiple instances across fault domains / availability zones as appropriate, plus a load balancer or application-level traffic distribution.
- Datacentre/zone failure → zone-redundant architecture, if the service and region support it.
- Regional failure → multi-region architecture and a deliberate traffic/data failover strategy.
- Database connection interruption during failover → application retry, reconnect and idempotency handling; infrastructure redundancy alone is not enough.

For managed databases, use the service-native HA option where it meets the RPO/RTO requirement. Zone redundancy, cross-region replication and backup solve different problems; choose against the required failure and recovery scenario.

See [09 – High availability](09-high-availability-design.md).

## 9. Compute

**How much platform control is required?**

- Full OS/runtime control, custom software or legacy workload → Azure Virtual Machines.
- Web application/API with managed runtime and deployment slots → App Service.
- Run a container briefly without managing an orchestrator → Azure Container Instances.
- Event-driven or scale-to-zero container application with managed ingress and revisions → Azure Container Apps.
- Kubernetes APIs, ecosystem, portability or complex orchestration required → AKS; accept the operational responsibility.
- Short-lived event-driven code or serverless functions → Azure Functions; choose hosting plan based on scale, networking, startup and cost requirements.
- Large parallel or high-performance batch jobs → Azure Batch.

**Is interruption acceptable?**

- Yes, and workload is restartable → consider Spot VMs for suitable compute workloads.
- No → use regular capacity and design for resilience.

### Azure Functions hosting constraints

- New code-based serverless app on Linux, without a production custom-container requirement → **Flex Consumption**. Flex Consumption is Linux-only; custom-container support is a worker-only preview, so don't treat it as a generally available production option.
- Requires Windows or a generally available custom Linux container → assess **Premium/Dedicated** or **Container Apps** according to runtime and networking needs.
- HTTP request may exceed 230 seconds → asynchronous processing pattern; increasing function execution timeout does not extend the HTTP response limit.

See [10 – Compute design](10-compute-design.md).

## 10. Application integration and caching

**What is the communication contract?**

- Reliable business command/message, competing consumers, ordering or transactions → Service Bus.
- Notify subscribers that something happened; event routing and filtering → Event Grid.
- High-throughput event/telemetry stream with partitioned consumption and replay → Event Hubs.
- Synchronous API façade, policy enforcement, authentication, throttling and developer access → API Management.
- Orchestrate connectors and workflow steps with low-code integration → Logic Apps.
- Reduce repeated reads and latency for frequently accessed data → distributed cache, commonly cache-aside with Azure Managed Redis where appropriate.

### Azure Storage Queue or Service Bus?

- Simple, inexpensive asynchronous work backlog; no broker features needed → **Storage Queue**.
- Need FIFO within sessions, topics/subscriptions, duplicate detection, transactions or built-in DLQ → **Service Bus**.
- Need high-throughput retained event stream/replay → **Event Hubs**, not either queue by default.

If the sender and receiver must not be tightly coupled in time, prefer asynchronous messaging over a synchronous request chain. See [11 – Application architecture](11-application-architecture-design.md).

## 11. Configuration, deployment and release

**What needs to be stored?**

- Non-secret application settings and feature flags → Azure App Configuration.
- Passwords, tokens, certificates and cryptographic keys → Key Vault.
- Repeatable Azure infrastructure deployment → Bicep/ARM or Terraform, chosen to fit team skills and platform requirements.
- Build/test/release automation → Azure Pipelines or GitHub Actions.

**How should a change reach production?**

- Need a warm standby version and controlled swap for App Service → deployment slots (where supported by the plan/runtime).
- Need gradual exposure to a subset of users → canary or progressive rollout.
- Need switch between two complete environments → blue-green deployment.
- Need replace instances incrementally while maintaining capacity → rolling deployment.

Choose the release pattern based on rollback speed, state compatibility, traffic control and operational complexity. See [12 – Application deployment and configuration](12-application-deployment-and-configuration.md).

## 12. Migration

**What is the desired change to the workload?**

- Move quickly with minimal code change → rehost.
- Move to a managed platform with limited application change → replatform.
- Change code to use a managed platform, same architecture → refactor.
- Change the architecture for cloud-native benefits → rearchitect.
- Start again cloud-native → rebuild.
- Replace with a SaaS/product alternative → replace.
- Keep temporarily or permanently for a reason → retain.
- Remove unused workload → retire.

**What needs to move?**

- Servers and dependencies → Azure Migrate assessment and migration tooling appropriate to the source.
- Relational database → select a database migration path based on source/target compatibility, downtime tolerance and online migration support.
- Large volume of files/objects → online transfer (for example AzCopy or Storage Mover) when connectivity and time allow; Data Box when offline physical transfer is more appropriate.

Assess dependencies and business downtime before choosing a migration wave or cutover. See [13 – Migration design](13-migration-design.md).

## 13. Network architecture

**How does the network connect?**

- Branch/on-premises network over internet with encrypted tunnel → Site-to-Site VPN.
- Individual remote users → Point-to-Site VPN or an appropriate remote-access solution.
- Private, predictable enterprise connectivity to Azure → ExpressRoute; add VPN backup if required by resilience design.
- Centralised multi-region/multi-branch transit and routing → consider Azure Virtual WAN; simpler controlled topology → hub-and-spoke.

**How should a PaaS service be reached?**

- Private IP connectivity and private DNS integration → Private Link/private endpoint.
- Access through the Azure backbone while the service remains on its public endpoint model → service endpoint, if supported and sufficient.

**Which traffic service fits?**

- Global HTTP(S), edge acceleration and web application protection → Front Door; use Premium for supported private origins via Private Link.
- Regional HTTP(S) Layer 7 routing, TLS termination and WAF → Application Gateway.
- Regional Layer 4 TCP/UDP load distribution → Azure Load Balancer.
- Cross-region Layer 4 distribution across regional public load balancers → **Cross-region Load Balancer** (Global tier; public frontend only).
- DNS-based global endpoint selection/failover → Traffic Manager.

**What controls the traffic?**

- Subnet-level traffic filtering → NSG.
- Centralised stateful network inspection and policy → Azure Firewall.
- Custom route selection/forced tunnelling → route tables (UDRs), with routing design validated end to end.

See [14 – Network architecture](14-network-architecture-design.md).

## 14. Additional service choices

- Need central management of on-premises/multicloud servers or Kubernetes → **Azure Arc**. Need to manage Azure resources delegated from another Entra tenant → **Azure Lighthouse**.
- Need to query current Azure resource inventory across subscriptions → **Azure Resource Graph**. Need historical telemetry and events → **Azure Monitor Logs**.
- Need workload authentication from GitHub/AKS/another cloud without stored secrets → **Workload identity federation**. Azure-hosted workload with supported identity → **Managed identity**.
- Need a governed bundle of time-limited access to groups/apps/sites → **Entra Entitlement Management access package**. Need privileged role activation → **PIM**. Need recurring attestation of existing access → **Access review**.
- Need to change notification handling after an alert fires → **Alert processing rule**. Need to define when an alert is generated → **Alert rule**.
- Need tamper-evident relational row history → **Azure SQL Ledger**. Need an independent append-only confidential ledger → **Azure Confidential Ledger**.
- Need stateful, code-first long-running orchestration → **Durable Functions**. Need connector-rich visual workflow → **Logic Apps**.
- Need real-time device identity and management → **IoT Hub**. Need high-throughput event ingestion → **Event Hubs**. Need KQL analytics over streaming events in Fabric → **Eventhouse**.
- Need event archive to Blob/ADLS → **Event Hubs Capture**. Need Kafka protocol compatibility → **Event Hubs Kafka endpoint**.
- Need finite container execution → **Container Apps Jobs**. Need large independent task scheduling → **Azure Batch**. Need HPC scheduler/cluster autoscaling → **CycleCloud**.
- Need live client push updates → **SignalR**. Need event stream ingestion/replay → **Event Hubs**.
- Need static frontend with integrated managed HTTP APIs → **Static Web Apps**. Need full web app/runtime control → **App Service**.
- Need an APIM gateway close to on-premises/other-cloud backends → **Self-hosted gateway**; the APIM service must use the **Developer or Premium** tier. The gateway itself runs in customer-managed container infrastructure.
- Need Service Bus regional DR with messages replicated → **Geo-Replication**. Metadata-only namespace continuity → **Geo-DR**.
- Need Azure SQL MI and SQL Server near-real-time synchronisation → **Managed Instance Link**. One-time/managed database migration → **Azure Database Migration Service** where supported.

Use [17 – Service Tiers and Capacity Choices](17-service-tier-comparisons.md) whenever the answer depends on a tier, SKU or capacity model. It is the only note that holds tier tables.

## Final scenario check

Before selecting an answer, ask:

1. Is the requirement about identity, governance, monitoring, data, continuity, compute, integration, migration or networking?
2. Is the key constraint compatibility, control, latency, throughput, availability, security, downtime or cost?
3. Does the proposed service meet the required scope: single resource, zone, region, tenant or hybrid estate?
4. Does the choice depend on a tier, SKU, region, protocol, feature or licence?
5. Is a managed service sufficient, or does the scenario genuinely require more operational control?
6. Does the design include the application behaviour needed to handle retries, failover, data consistency and recovery?

If two answers appear plausible, prefer the one that meets every stated requirement with the least operational complexity. Do not add services the scenario does not need.

---
