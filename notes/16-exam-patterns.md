# AZ-305 Exam Patterns

Scenario Analysis • Requirement Mapping • Service Selection • Constraints • SKU Choices • Common Exam Traps • Architecture Trade-offs

Use this as a scenario-reading guide, not another service catalogue. The decision trees help narrow the service; these patterns help identify the constraint the question is really testing. In each scenario, separate the stated requirement from assumptions that are not actually given.

---

## 1. Read the requirement before choosing a service

A typical AZ-305 scenario combines several requirements. Identify the one that rules out otherwise reasonable options.

| Wording in the scenario | What to establish before choosing |
|---|---|
| **Minimise management / operational overhead** | Is a managed PaaS service compatible with the workload, required features and control needs? |
| **Must retain full control / support legacy software** | Does the solution require OS access, custom drivers, instance-level features or unsupported dependencies? If yes, IaaS may be necessary. |
| **Lowest cost** | Is the workload steady, variable, intermittent, interruptible or predictable? Include licensing, data transfer, storage transactions and operational cost. |
| **Minimal application changes / migrate quickly** | Prefer rehost where appropriate; do not assume a full redesign is required. |
| **Global users / low latency** | Is the requirement global content delivery, global application entry, regional failover or globally distributed data? These are different problems. |
| **No public internet exposure** | Look for private connectivity and private endpoints, then check DNS, routing and network controls. A private endpoint alone does not complete the design. |
| **Strict ordering / duplicate protection / reliable processing** | Check the messaging service's ordering, delivery, sessions, duplicate detection and transaction capabilities; design consumers to be idempotent. |
| **Near-zero downtime** | Clarify acceptable RTO/RPO, whether the change is a migration or an outage, and whether the source/target supports online replication or cutover. |
| **Survive a regional outage** | Zone redundancy alone is insufficient. Design regional data replication, traffic failover, dependencies and operational recovery. |

## 2. Identity, security and governance patterns

### Workload needs to access Azure resources

Prefer a managed identity when the hosting service supports it. Choose system-assigned when identity lifecycle should follow one resource; choose user-assigned when the identity is shared or must exist independently of a resource. Grant only the required permissions at the narrowest practical scope.

**Trap:** a managed identity removes credential management; it does not automatically grant access. The target resource still needs an appropriate role assignment or permission.

### Users need access based on sign-in context

Use Conditional Access for conditions such as user, location, device or sign-in risk. Use Azure RBAC to authorise management-plane actions on Azure resources. Do not confuse Entra directory roles with Azure resource roles.

**Trap:** authentication answers *who are you?* Authorisation answers *what can you do?* A successful sign-in does not imply permission to a resource.

### Apply a rule consistently across subscriptions

Use management groups for hierarchy and inherited governance; assign Azure Policy at the scope that matches the intended boundary. Use initiatives to group related policy definitions. Use tags for metadata and cost allocation, not enforcement.

**Trap:** `audit` reports; `deny` blocks; `modify` changes supported properties; `deployIfNotExists` deploys a related resource/configuration and needs remediation permissions and setup.

### Protect secrets and cryptographic material

Use Key Vault for secrets, certificates and keys. Consider Managed HSM when dedicated HSM-backed key control is required. Prefer managed identities or federated credentials for application access rather than embedding long-lived credentials.

**Trap:** App Configuration is for application settings and feature flags; Key Vault is for secrets and cryptographic material. A reference from configuration to a secret does not make the setting itself a secret store.

## 3. Monitoring and operations patterns

### Need to monitor both Azure resources and application behaviour

Use Azure Monitor as the platform; select the signal based on the question:

- Metrics for numeric time-series and alerting on thresholds.
- Logs for detailed, queryable records and investigation.
- Activity Log for subscription-level control-plane operations.
- Application Insights for application requests, dependencies, exceptions and distributed telemetry.

Diagnostic settings route supported resource logs and metrics to destinations such as Log Analytics, Storage or Event Hubs. VM guest collection uses Azure Monitor Agent and Data Collection Rules for supported scenarios.

**Trap:** enabling a diagnostic setting does not mean every possible log category is available for every resource. Categories differ per resource type, and a resource allows at most five diagnostic settings.

### Need central monitoring across many subscriptions

Design workspace placement, access boundaries, retention, ingestion volume and query needs deliberately. Centralisation simplifies cross-resource analysis but may create data residency, access-control or cost trade-offs.

**Trap:** more logs are not automatically better. Collect what supports operational, security and compliance requirements; control ingestion and retention cost.

## 4. Data platform patterns

### Application needs SQL compatibility

Start with the compatibility and control requirement, not just the word “SQL”:

- Azure SQL Database for database-level managed PaaS.
- Azure SQL Managed Instance when instance-level compatibility and managed operations are needed.
- SQL Server on Azure VM when OS/instance control or unsupported features are essential.

For PostgreSQL or MySQL applications, assess Flexible Server compatibility and operational requirements before considering self-managed VMs.

**Trap:** do not select the most feature-rich option by default. The question may explicitly prioritise lower administration or database-level isolation.

### Many databases have uneven utilisation

Consider an elastic pool when multiple Azure SQL databases share a pool of compute and have variable or non-correlated peaks. It is not a universal answer for a single database with a consistently high workload.

**Trap:** pooling shares resources; it does not guarantee every database can consume unlimited capacity simultaneously.

### Need globally distributed JSON/document data

Cosmos DB may fit, but the partition key, request-unit demand, consistency level, region topology and write pattern are central design decisions.

**Trap:** a poor partition key can create hot partitions and limit scale. “Global” does not automatically mean every region can accept writes without conflict or consistency trade-offs.

### Need object storage or a data lake

Use Blob Storage for object data. Use ADLS Gen2 hierarchical namespace when directory semantics and analytics integration justify it. Select access tier and redundancy separately: access frequency determines tier; failure boundary determines redundancy.

**Trap:** Archive is offline and has rehydration delay. It is not suitable when data must be read immediately. Cool/Cold/Archive also have minimum-duration and retrieval-cost implications.

### Azure SQL: zone resilience vs regional failover

Zone redundancy protects against an availability-zone failure in the primary region. For regional continuity, select active geo-replication or an auto-failover group. A failover group is the stronger clue when several databases must fail over together and the application needs stable listener endpoints. Replication is asynchronous; forced failover can lose recent writes not yet replicated. Keep PITR/LTR for historical recovery.

## 5. Analytics and integration patterns

### Data arrives on a schedule and must be copied or orchestrated

Azure Data Factory is primarily an orchestration and data movement service. Use the appropriate Integration Runtime for network reachability and data source connectivity. Use Databricks or Spark when distributed transformation/engineering is the actual requirement.

**Trap:** Data Factory is not itself the general-purpose stream-processing engine, and an Integration Runtime is not a data transformation language.

### Need ingest and process high-volume event streams

Event Hubs is the ingestion/event-stream platform. Stream Analytics can process streaming data using continuous queries. Azure Data Explorer is suited to interactive analysis of high-volume telemetry and time-series data using KQL.

**Trap:** Event Grid routes discrete event notifications; Event Hubs ingests ordered partitioned streams. They are not interchangeable.

### Need a data warehouse or SQL over a lake

Choose the analytical execution model:

- Synapse serverless SQL for querying supported data in a lake without provisioning a dedicated SQL pool.
- Synapse dedicated SQL pool for provisioned, distributed analytical warehousing.
- Spark/Databricks for distributed data engineering and lakehouse workloads.

**Trap:** serverless SQL is not a continuously running dedicated warehouse, and dedicated SQL pool capacity has a cost even when query demand is low.

## 6. Business continuity patterns

### Recover deleted or corrupted data

Choose backup, point-in-time restore, snapshots or versioning according to the service and recovery requirement. Confirm retention, restore granularity and whether recovery is within the same region or across regions.

### Keep the application running through a component failure

Design high availability: multiple instances, health probes, zone placement where supported, resilient dependencies and application retry/reconnect behaviour.

### Recover service after a regional outage

Design disaster recovery: replicated data, secondary-region capacity, traffic redirection, dependency recovery, failover authority and a tested runbook.

**Trap:** backup, HA and DR solve different problems. Replication can reproduce accidental deletion or corruption; backups provide recovery points. A multi-zone deployment does not by itself provide regional DR.

### Choose between synchronous and asynchronous replication

A very low RPO may require synchronous replication, where supported, but can introduce latency and distance constraints. Asynchronous replication supports longer distances and often lower latency, but has a non-zero potential data-loss window.

**Trap:** do not promise zero data loss or a particular RTO without checking the selected service's documented behaviour, region support and configuration.

## 7. Compute and application architecture patterns

### Azure Functions plan constraints

Flex Consumption is Linux-only. Code-package deployment is generally available; Windows and full Function App container images aren't supported. A worker-only Linux container model for OS-level dependencies is in preview, so don't treat it as general-purpose custom-container hosting. The default function timeout is 30 minutes, with no enforced maximum execution timeout; however, HTTP-triggered responses still have a 230-second limit. For Windows dependencies or a full custom Function App container, evaluate Premium, Dedicated or Container Apps; for long HTTP work, return promptly and process asynchronously.

### Choose the compute platform

- Need OS access, custom runtime or legacy dependency → VM.
- Need managed web/API hosting and deployment slots → App Service.
- Need a simple container instance without orchestration → Container Instances.
- Need managed container apps, revisions, ingress and event-driven scaling → Container Apps.
- Need Kubernetes APIs/ecosystem and accept cluster operations → AKS.
- Need event-triggered functions → Functions, with hosting plan selected from networking, scale, startup and cost constraints.
- Need large parallel batch processing → Azure Batch.

**Trap:** “uses containers” is not enough to justify AKS. Choose Kubernetes only when its capabilities are required.

### Storage Queue vs Service Bus

A simple work backlog with basic at-least-once delivery points to Storage Queue. If the question explicitly requires sessions/FIFO, topics, duplicate detection, broker transactions or built-in dead-lettering, choose Service Bus. Event Hubs is a retained event stream for high-volume ingestion, not a business-work queue.

### Choose the integration service

| Requirement | Likely fit | Key discriminator |
|---|---|---|
| Reliable business messages, queues/topics, dead-lettering | Service Bus | Delivery and broker semantics |
| Discrete event notification and routing | Event Grid | Event distribution and filtering |
| High-throughput telemetry/event stream | Event Hubs | Partitioned stream ingestion and replay |
| Secure API façade, policies and throttling | API Management | API lifecycle and gateway controls |
| Connector-based workflow orchestration | Logic Apps | Workflow and integration connectors |
| Repeated reads with lower latency | Distributed cache | Cache strategy, expiry and invalidation |

**Trap:** queues decouple components but introduce eventual consistency, retries and duplicate-delivery considerations. Consumers should be idempotent where duplicate processing is possible.

## 8. Network architecture patterns

### Need private access to an Azure PaaS service

Use Private Link/private endpoints where supported. Plan private DNS resolution, VNet connectivity, routing and any public network access restrictions. Service Endpoints provide a different model: traffic remains on the Azure backbone but the service is accessed through its public endpoint with VNet-based restrictions.

**Trap:** Private Link and Service Endpoints are not equivalent. A private endpoint gives the service a private IP in the VNet; DNS must resolve the service name to that endpoint for clients to use it.

### Connect on-premises to Azure

- Site-to-Site VPN for encrypted connectivity over the internet.
- ExpressRoute for private connectivity through a connectivity provider, with circuit design and resiliency considerations.
- Point-to-Site VPN for individual remote clients.

**Trap:** ExpressRoute is not inherently end-to-end encryption. If encryption is explicitly required, assess an additional encryption design.

### ExpressRoute resilience and features

ExpressRoute uses provider connectivity and BGP. Premium extends reach across geopolitical regions; Local targets a nearby Azure region and can reduce data-transfer costs under Local SKU rules; Global Reach connects on-premises sites through Microsoft. FastPath can bypass the virtual network gateway on supported paths. A circuit's dual Microsoft-side connections do not guarantee end-to-end resilience: use diverse circuits/peering locations and provider/customer edge paths for maximum resiliency.

### Choose a load-balancing service

- Global HTTP(S) entry, acceleration and edge routing → Front Door.
- Regional Layer 7 HTTP(S), TLS termination and WAF → Application Gateway.
- Regional Layer 4 TCP/UDP → Azure Load Balancer.
- DNS-based global endpoint selection/failover → Traffic Manager.

**Trap:** Traffic Manager is DNS-based; it does not proxy application traffic. Front Door and Application Gateway operate at Layer 7 but solve different global-versus-regional problems.

### Front Door, Load Balancer and Traffic Manager refinements

Front Door Standard handles global HTTP(S) delivery; Premium is required for supported Private Link origins. Application Gateway is regional Layer 7; regional Load Balancer is Layer 4; **Cross-region Load Balancer** (Global tier) provides cross-region Layer 4 distribution across regional public load balancers. Traffic Manager is DNS-based and supports Priority, Weighted, Performance, Geographic, Multivalue and Subnet routing. Choose based on protocol, scope and whether the client should be redirected by DNS or traffic should be proxied at the edge.

### Need central network security and routing

Use Azure Firewall for centralised network traffic policy, NSGs for subnet/NIC-level filtering, and route tables for explicit next-hop control. Choose hub-and-spoke or Virtual WAN based on scale, topology and operational model.

**Trap:** NSGs are not a replacement for a full central firewall design. A route table changes path selection; it does not itself provide traffic inspection.

## 9. Migration patterns

### Business says “move to Azure with minimal change”

Assess dependencies and compatibility, then consider rehost. Do not introduce refactoring unless the scenario's business or technical requirements justify it.

### Need modernisation but cannot rewrite the application

Consider replatforming to a managed service if compatibility, extensions, networking, performance and downtime requirements fit. If they do not, retain the existing platform or choose a different target.

### Need to move a database with minimal downtime

Check source/target support for online migration, replication and final cutover. “Online migration” is not a generic property of every source/target pair. Plan schema conversion, validation, application connection changes and rollback boundaries.

### Large data volume and limited network bandwidth

Compare online transfer time and cost with offline transfer using Data Box. Include preparation, shipping, ingestion and validation time; physical transfer is not automatically faster for every workload.

**Trap:** Azure Migrate assesses and helps migrate supported workloads; it is not a universal data-copy tool for every database and file source.

## 10. Deployment and configuration patterns

### Need to change application settings without redeploying

Use App Configuration for non-secret settings and feature flags, with labels/environment strategy and refresh behaviour designed explicitly. Use Key Vault for secrets and cryptographic material.

### Need repeatable environment creation

Use infrastructure as code and reusable modules. Validate parameterisation, dependencies, role assignments, secrets handling and deployment scope. Use a preview/what-if step where available before applying changes.

### Need safer production releases

Choose the rollout based on traffic control, infrastructure cost, state compatibility and rollback:

- Rolling: replace instances incrementally.
- Blue-green: switch traffic between two environments.
- Canary: expose a small portion of traffic/users, then increase gradually.
- App Service slots: warm and validate a new version before swapping, subject to slot and plan constraints.

**Trap:** application rollback is not automatically database rollback. Schema changes should be backward-compatible across the transition or have a separate recovery plan.

## 11. Additional requirement-to-answer pairs

One line each. The detail is in the linked domain note.

| Requirement | Answer | Trap |
|---|---|---|
| Manage servers or clusters that stay outside Azure | Azure Arc ([03](03-governance-and-compliance-design.md)) | Azure Migrate moves them; Arc does not |
| One team manages Azure resources in many customer tenants | Azure Lighthouse ([03](03-governance-and-compliance-design.md)) | Not B2B guests, not Microsoft 365 Lighthouse |
| Query current resource inventory across subscriptions | Azure Resource Graph ([03](03-governance-and-compliance-design.md)) | It holds configuration, not logs |
| Pipeline or pod authenticates with no stored secret | Workload identity federation ([02](02-identity-and-access-design.md)) | Federation removes the secret, not the need for a role assignment |
| Governed, expiring access to a bundle of resources | Entitlement management access package ([03](03-governance-and-compliance-design.md)) | PIM is for privileged roles; access reviews only attest |
| Tamper-evident relational rows | Azure SQL Ledger ([05](05-relational-data-design.md)) | Confidential Ledger is a separate service; immutable Blob is WORM for objects |
| Messages must survive a regional outage | Service Bus Premium Geo-Replication ([08](08-backup-and-disaster-recovery-design.md)) | Geo-DR copies metadata only. Promotion is always manual. |
| KQL analytics over event streams inside Fabric | Eventhouse ([07](07-data-integration-and-analytics.md)) | Event Hubs ingests; it does not analyse |
| Microservice state, pub/sub and service invocation APIs | Dapr ([11](11-application-architecture-design.md)) | Dapr does not split traffic; Container Apps revisions do |
| Stateful, code-first long-running workflow | Durable Functions ([10](10-compute-design.md)) | Orchestrators must be deterministic; activities must be idempotent |
| Container that runs to completion on a schedule or event | Container Apps job ([10](10-compute-design.md)) | A Container App is for services that keep running |
| HPC cluster with an existing scheduler | CycleCloud ([10](10-compute-design.md)) | Batch is for task farms without a scheduler |
| Silence notifications during maintenance | Alert processing rule ([04](04-logging-and-monitoring-design.md)) | The alert still fires and stays visible |
| Restore block blobs to an earlier time | Blob point-in-time restore ([06](06-semi-structured-and-unstructured-data.md)) | Needs soft delete, versioning and change feed first; no HNS accounts |
| Time-limited delegated access to storage | User delegation SAS, maximum 7 days ([06](06-semi-structured-and-unstructured-data.md)) | Longer than 7 days needs a service SAS with a stored access policy |
| Why is this packet denied? | Network Watcher IP flow verify ([14](14-network-architecture-design.md)) | Traffic Analytics shows patterns, not a single verdict |
| Ongoing flow visibility | VNet flow logs with Traffic Analytics ([14](14-network-architecture-design.md)) | NSG flow logs are retired for new use |
| On-premises must resolve private endpoint names | DNS Private Resolver inbound endpoint ([14](14-network-architecture-design.md)) | Peering alone does not make a private zone resolvable |
| What changed inside the guest OS? | Change Tracking and Inventory ([04](04-logging-and-monitoring-design.md)) | Resource property changes are Resource Graph Change Analysis; who did it is the Activity Log |
| Scheduled external HTTP check | Application Insights standard availability test ([04](04-logging-and-monitoring-design.md)) | Multi-step journeys need a custom test |
| Patch Azure and Arc servers on a schedule | Update Manager with a maintenance configuration ([03](03-governance-and-compliance-design.md)) | Azure VMs need Customer Managed Schedules orchestration |
| Lock a deployed environment against change | Deployment stack with deny settings ([12](12-application-deployment-and-configuration.md)) | Blueprints is deprecated |

## 12. Cross-cutting exam traps

- **Do not optimise a requirement the question did not ask for.** A multi-region architecture may be unnecessary when zone resilience is sufficient.
- **Do not confuse service capability with configured capability.** A feature may require a specific SKU, tier, region, network setting or role assignment.
- **A managed service still needs design and operational attention.** PaaS still needs identity, networking, capacity, monitoring, data protection and recovery design.
- **A private endpoint does not guarantee connectivity on its own.** Private endpoints need correct DNS and network paths; access policies and identity still apply.
- **Do not treat scalability as availability.** Autoscaling adds/removes capacity; it does not automatically protect against a zone or regional failure.
- **Do not treat redundancy as backup.** Replication protects availability but may replicate logical corruption or deletion.
- **Do not ignore data gravity and egress.** Cross-region reads, replication and data movement can add cost and latency.
- **Do not choose by product name alone.** Read the protocol, consistency, throughput, latency, compatibility and control requirements.
- **Do not overlook operational responsibility.** AKS, VMs and self-managed databases provide control but require more patching, capacity, security and recovery work.
- **Feature availability varies by region, SKU and tier; preview status can also matter.** Region, SKU, tier and preview status all gate features; [17](17-service-tier-comparisons.md) lists the gates.

## 13. A repeatable approach for scenario questions

1. **Extract the hard constraints.** Compatibility, downtime, RPO/RTO, latency, throughput, security boundary, location, budget or operational effort.
2. **Identify the workload pattern.** Transactional, analytical, event-driven, batch, interactive, stateful, stateless or legacy.
3. **Select the service category.** Compute, database, messaging, storage, network, identity, monitoring or continuity.
4. **Compare only plausible options.** Eliminate choices that violate a stated constraint before comparing secondary benefits.
5. **Check the failure boundary.** Component, zone, region, data loss, credential compromise or operator error.
6. **Check dependencies and prerequisites.** SKU, region, networking, DNS, identity permissions, quotas and application changes.
7. **Choose the simplest design that meets every requirement.** Do not add complexity for benefits the scenario does not need.

For the detailed service-selection paths, use [15 – Decision Trees](15-decision-trees.md). For the full architecture reasoning, return to the relevant domain note linked from the [README](../README.md).
