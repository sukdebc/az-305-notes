# Application Architecture Design

Azure Service Bus • Event Grid • Event Hubs • API Management • Logic Apps • SignalR • Caching • Messaging Patterns

Choose an integration pattern from the communication requirement first: synchronous request/response, reliable command processing, event notification or high-volume streaming. Then select the Azure service that provides the required delivery, ordering, replay, throughput and operational model.

This note covers messaging, event-driven architecture, API integration and caching. Compute hosting is in [Note 10 – Compute Design](10-compute-design.md); data integration and analytics pipelines are in [Note 07 – Data Integration and Analytics](07-data-integration-and-analytics.md).

---

## Start with the interaction pattern

| Requirement | Pattern | Azure service to consider |
|---|---|---|
| Caller needs an immediate response | Synchronous API | Azure API Management with an API hosted on App Service, Functions, AKS or another backend |
| Simple asynchronous work backlog without advanced broker features | Queue-based messaging | Azure Queue Storage |
| One component must reliably hand work to another | Queue-based messaging | Azure Service Bus queue |
| Several independent consumers need the same business event | Publish/subscribe | Service Bus topic/subscriptions or Event Grid, depending on whether it is a message or notification |
| React to a resource or application state change | Event routing | Azure Event Grid |
| Ingest a continuous, high-volume stream for multiple consumers | Event streaming | Azure Event Hubs |
| Reduce repeated reads against a slower data store | Distributed cache | Azure Managed Redis |
| Orchestrate workflows across APIs and SaaS/enterprise systems | Workflow integration | Azure Logic Apps; combine with Service Bus/Event Grid where asynchronous decoupling is needed |

Do not treat every asynchronous requirement as the same problem. A command that must be processed reliably is different from a notification that something happened, and both differ from a retained stream of telemetry.

## Service Bus: reliable business messaging

Azure Service Bus is a managed enterprise message broker. Use it when the sender needs to hand a message to a receiver reliably without requiring both systems to be available at the same time.

### Queues and topics

- **Queue:** point-to-point work distribution. Multiple competing consumers can read from the queue, but each successfully completed message is normally processed by one consumer.
- **Topic and subscription:** publish/subscribe. A publisher sends one message to a topic; each matching subscription receives its own copy. Subscription filters allow consumers to receive only relevant messages.

Choose a queue for work sharing; choose a topic when multiple independent subscribers need the same published message.

### Delivery and reliability features

| Feature | What it provides | Design point |
|---|---|---|
| Peek-Lock | Receiver locks a message while processing; completes it after success or abandons it for retry | Prefer for business processing where a message must not be removed before work succeeds |
| Receive-and-Delete | Message is removed when delivered | Use only when loss after delivery is acceptable; there is no processing acknowledgement |
| Dead-letter queue (DLQ) | Holds messages that cannot be delivered or processed successfully | Monitor and build a controlled inspection/replay process; messages do not fix themselves |
| Duplicate detection | Broker can discard duplicate sends within a configured history window using a message ID | Helps with repeated sends; does not replace idempotent consumer logic |
| Sessions | Group related messages and provide ordered processing within a session | Useful when all messages for an entity/order must be processed in sequence; design session IDs consistently |
| Transactions | Atomically group supported broker operations | Does not create a distributed transaction across arbitrary databases and external services |
| Scheduled delivery | Delays message availability until a specified time | Useful for deferred work and scheduled business actions |
| TTL and expiry | Limits how long a message remains available | Set expiry according to business value; expired messages may be dead-lettered depending on entity configuration |

Service Bus delivery is generally at least once. A consumer can complete work and fail before acknowledging the message, so it might receive the message again. Make processing idempotent: repeated delivery of the same business operation must not create duplicate side effects.

The Basic, Standard and Premium tiers are compared in [17 – Azure Service Bus](17-service-tier-comparisons.md#azure-service-bus). Basic has queues only; Standard adds topics and the broker features; Premium adds dedicated capacity, larger message support (up to 100 MB with AMQP; the limit depends on protocol and tier), private networking and geo-resilience. Do not assume the 100 MB limit applies to every protocol/client. Regional behaviour is in [08](08-backup-and-disaster-recovery-design.md).

Settings and limits that questions test:
- **Lock duration:** 1 minute by default; configurable up to 5 minutes per lock. Use automatic lock renewal for longer processing, but remember the overall maximum lock-renewal duration is a separate client setting.
- **Max delivery count:** 10 by default; the next failure moves the message to the dead-letter queue.
- **Duplicate detection window:** 10 minutes by default; configurable from 20 seconds up to 7 days. It detects repeated sends with the same `MessageId`; it does not prevent duplicate processing after delivery.
- **Fixed at entity creation:** sessions, duplicate detection and partitioning cannot be turned on later. Recreate the entity.
- **Subscription filters:** SQL filters (expressions over message properties), correlation filters (efficient equality matching), and boolean filters. A topic supports up to 2,000 subscriptions.
- **Auto-forwarding** chains a queue or subscription into another entity in the same namespace.
- **Access:** Microsoft Entra roles Azure Service Bus Data Sender, Data Receiver and Data Owner. Disable local (SAS) authentication where possible.

Use [Service Bus queues, topics and subscriptions](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-queues-topics-subscriptions), [Premium messaging](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-premium-messaging) and [message transfers, locks and settlement](https://learn.microsoft.com/azure/service-bus-messaging/message-transfers-locks-settlement) for implementation details.

## Azure Queue Storage vs Service Bus queues

Azure Queue Storage is a simple, durable queue service within a storage account. It is useful for a large backlog of basic asynchronous work when advanced broker features are not required.

| Requirement | Azure Queue Storage | Service Bus queue |
|---|---|---|
| Simple work backlog and basic producer/consumer decoupling | Good fit | Also supported, but may be more capability than needed |
| Very large queue capacity within storage-account limits | Designed for large message backlogs | Broker quotas and tier limits apply |
| Message size | Up to 64 KB per message | Larger messages are supported subject to tier/protocol limits; large payloads are often stored externally and referenced |
| FIFO ordering / sessions | No ordering guarantee | Sessions provide ordered processing within a session |
| Duplicate detection | Not a built-in broker feature | Supported within a configured detection window |
| Transactions | No Service Bus-style broker transactions | Supported broker transactions for supported operations |
| Topics / pub-sub | No | Yes, using topics and subscriptions |
| Dead-lettering | No built-in DLQ equivalent; implement poison-message handling | Built-in dead-letter queue |
| Delivery | At-least-once; duplicates can occur | At-least-once with Peek-Lock; Receive-and-Delete is at-most-once |

**Choose Storage Queue** for simple, cost-conscious asynchronous work where the application can handle retries, poison messages and duplicate delivery. **Choose Service Bus** when you need brokered enterprise messaging such as sessions/FIFO, transactions, duplicate detection, topics, dead-lettering or richer message settlement.

[Storage Queues overview](https://learn.microsoft.com/azure/storage/queues/storage-queues-introduction) · [Storage Queues vs Service Bus](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-azure-and-service-bus-queues-compared-contrasted).

## Event Grid: react to discrete events

Event Grid is a managed event-routing service. A publisher announces that something happened; subscribers react. The event usually describes a state change rather than carrying a command that a specific consumer must complete.

Examples:
- A blob is created, so a function starts document processing.
- A resource changes state, so an automation workflow responds.
- An order status changes, so independent systems update their own views.

Key design points:
- Event Grid routes events to subscribed handlers and supports filtering, so consumers receive only events they need.
- It is designed for event notification, not as a durable business-work queue or a high-volume analytics event log.
- Delivery is at least once; duplicate events are possible. Consumers should be idempotent.
- Failed delivery is retried according to the configured delivery policy. Configure dead-lettering where supported and operationally appropriate, and monitor delivery failures.
- Event Grid supports push delivery to endpoints and pull delivery for supported event sources/scenarios. Select the delivery model based on the integration.

Event Grid resource types:

| Resource | Events from | Use |
|---|---|---|
| **System topic** | An Azure service (Storage, Key Vault, Resource Manager, Container Registry, and others) | React to Azure resource events |
| **Custom topic** | Your application | Publish your own events to one endpoint |
| **Event domain** | Your application, across thousands of topics | Multitenant publishing with per-tenant topics and one management point |
| **Partner topic** | A SaaS partner or Microsoft Graph | React to third-party events |
| **Namespace topic** | Your application, MQTT clients | Pull delivery (consumer receives and acknowledges) and MQTT pub/sub for devices |

Delivery facts:
- For Event Grid event subscriptions, retries use a fixed best-effort schedule for up to 24 hours or 30 attempts by default, whichever comes first. The retry schedule itself isn't configurable; the TTL and maximum-attempt limits can be reduced. Namespace topics have a separate retry policy and different defaults/limits.
- Without a **dead-letter** destination (a Storage blob container) undelivered events are dropped.
- Maximum event size for Event Grid event subscriptions is 1 MB. Namespace-topic message limits and MQTT constraints are a separate model; don't transfer this limit blindly to every Event Grid capability.
- Handlers: webhooks, Functions, Logic Apps, Event Hubs, Service Bus queues and topics, Storage queues, Hybrid Connections.
- Push delivery cannot reach a private endpoint. To deliver privately, send to Event Hubs, Service Bus or Storage with managed-identity delivery and consume from there, or use pull delivery.
- Filters: event type, subject prefix/suffix, and advanced filters on data fields.

Choose Event Grid when the requirement is “notify interested components that this event occurred.” Choose Service Bus when the requirement is “ensure this business message is processed reliably.”

See [Event Grid overview](https://learn.microsoft.com/azure/event-grid/overview) and [Event Grid delivery and retry](https://learn.microsoft.com/azure/event-grid/delivery-and-retry).

## Event Hubs: high-throughput event streams

Event Hubs is a scalable event ingestion and streaming service. It is designed for large volumes of time-ordered events, such as telemetry, clickstream data, application logs and IoT data.

- Events are written to an append-only stream and distributed across **partitions**.
- Ordering is guaranteed within a partition, not across the whole event hub. Choose a partition key that keeps related events together while avoiding hot partitions.
- **Consumer groups** allow independent applications to read the same stream at their own pace.
- Consumers track their position using offsets/checkpoints. A consumer can resume from a prior position, subject to the stream's retention window.
- Event Hubs Capture can persist the stream to storage for downstream processing and long-term analysis.
- Kafka-compatible endpoints can support workloads using the Kafka protocol without operating a Kafka cluster.

Choose Event Hubs for telemetry and streaming ingestion, not as a substitute for Service Bus transaction processing. Event Hubs does not provide the same queue semantics, per-message settlement, DLQ and broker transactions as Service Bus.

See [What is Azure Event Hubs?](https://learn.microsoft.com/azure/event-hubs/event-hubs-about) and [Event Hubs features](https://learn.microsoft.com/azure/event-hubs/event-hubs-features).

## Service Bus vs Event Grid vs Event Hubs

| Decision factor | Service Bus | Event Grid | Event Hubs |
|---|---|---|---|
| Main purpose | Reliable enterprise messaging | Discrete event routing | High-throughput event streaming |
| Typical payload meaning | Command or business message | Notification that something happened | Time-ordered data point/event |
| Main pattern | Queue or topic/subscription | Publish/subscribe routing | Partitioned event log with consumer groups |
| Ordering | Sessions can provide ordered processing within a session | No general ordering guarantee | Within a partition |
| Replay | Not a retained event log; messages are settled/expired | Not designed as a replayable event store | Read again within retention using offsets/checkpoints |
| Transactions | Supported broker transactions | No Service Bus-style broker transactions | No Service Bus-style broker transactions |
| DLQ | Yes | Delivery-failure dead-lettering supported | No built-in per-event DLQ equivalent |
| Strong scenario clue | Process an order/payment/work item reliably | React when a file/resource/order state changes | Ingest millions of telemetry events for analytics |

A solution can use all three. For example, Event Hubs ingests device telemetry, Service Bus carries commands that must be processed reliably, and Event Grid notifies downstream services when a business state changes.

## API integration with Azure API Management

Azure API Management (APIM) provides a managed API gateway and API management platform. It creates a controlled façade between API consumers and backend services.

### Main components

- **Gateway (data plane):** receives API requests and forwards them to configured backends. It can apply policies for authentication, routing, transformation, throttling, quotas, caching and observability.
- **Management plane:** manages API configuration, products, users, policies and service settings.
- **Developer portal:** gives developers a place to discover APIs, read documentation and obtain access according to the API provider's configuration.

Use APIM when an organisation needs a consistent, governed API entry point across multiple backends or teams. It can hide backend topology and allow backend implementations to change without changing the consumer-facing contract.

### Common API gateway capabilities

| Requirement | APIM capability |
|---|---|
| Authenticate/authorise API callers | Validate JWT, integrate with Microsoft Entra ID, subscription keys or supported certificate/client authentication patterns |
| Protect a backend from bursts | Rate limits and quotas; distinguish short-term rate limiting from longer-period quota controls |
| Route to different backend services | API and operation configuration, rewrite/set-backend policies |
| Transform requests/responses | Inbound, backend, outbound and on-error policies |
| Reuse responses for repeated GET calls | Gateway response caching where suitable; do not cache user-specific or sensitive responses without correct cache variation and security design |
| Publish and document APIs | Products, subscriptions and developer portal |
| Observe API usage | Metrics, logs, tracing and integration with monitoring services |

APIM is not the application backend and does not replace application-level authorisation. The backend must still enforce access to its data and operations. A subscription key identifies a subscription/product context; do not treat it as strong user authentication on its own.

### Policies, products and versions

Policies run in four sections (inbound, backend, outbound, on-error) and at five scopes: global, workspace, product, API, operation. `<base />` marks where the parent scope's policies run; leaving it out skips them.

| Requirement | Policy |
|---|---|
| Limit calls per subscription in a short window | `rate-limit` |
| Limit calls per client IP, user or token claim | `rate-limit-by-key` |
| Cap total calls or bandwidth over a longer period | `quota`, `quota-by-key` |
| Validate a JWT from any issuer / from Microsoft Entra | `validate-jwt` / `validate-azure-ad-token` |
| Allow or deny by caller IP | `ip-filter` |
| Require a client certificate | `validate-client-certificate` |
| Call the backend with APIM's managed identity | `authentication-managed-identity` |
| Route to a different backend | `set-backend-service` |
| Change the URL, headers or body | `rewrite-uri`, `set-header`, `set-body`, `find-and-replace` |
| Cache responses | `cache-lookup` with `cache-store` |
| Return a canned response before the backend exists | `mock-response` |
| Browser cross-origin calls | `cors` |
| Limit tokens to an AI backend | `llm-token-limit` |

- The by-key rate-limit and quota policies are not available on Consumption.
- **Products** bundle APIs. A product can require a subscription and approval. A **subscription** key can be scoped to all APIs, a product or one API.
- **Revisions** are for non-breaking changes: edit and test a revision privately, then make it current. **Versions** are for breaking changes and are selected by path, header or query string.
- **Named values** hold reusable settings and can reference Key Vault secrets.
- A common private topology: Application Gateway with WAF in front of APIM in internal VNet mode.

### APIM design considerations

- Select the tier from the one requirement that only some tiers meet: private networking, availability zones, multi-region or a self-hosted gateway. See tier selection below.
- Use managed identity where supported to avoid storing credentials for APIM-to-Azure-resource access.
- Use Key Vault integration for certificates and secrets that APIM needs.
- Apply policies consistently, but keep complex business logic in backend services rather than turning the gateway into a monolith.
- Consider internal/private gateway access when APIs must not be publicly reachable. Private networking options depend on the APIM tier and architecture.

See [API Management key concepts](https://learn.microsoft.com/azure/api-management/api-management-key-concepts), [policies](https://learn.microsoft.com/azure/api-management/api-management-policies) and [tier comparison](https://learn.microsoft.com/azure/api-management/api-management-features).

### API Management tier selection

The full tier matrix (networking, zones, multi-region, self-hosted gateway, scale units) is in [17 – API Management](17-service-tier-comparisons.md#api-management). The shortcuts:

- Classic and v2 tiers are not feature-equivalent. Check the feature matrix before choosing a v2 tier; similarly named classic and v2 tiers are not feature-equivalent.
- Multi-region and self-hosted gateway: classic Premium only (Developer for trials).
- Private backends without VNet injection: Standard v2 or Premium v2.
- Developer has no SLA.

[APIM networking options](https://learn.microsoft.com/azure/api-management/virtual-network-concepts) · [APIM reliability](https://learn.microsoft.com/azure/api-management/high-availability).

### Self-hosted gateway

A self-hosted gateway runs the APIM gateway component in a container on infrastructure you manage: on-premises, another cloud or Azure. It is useful when API traffic must be processed close to private backends or within a local network while API definitions, policies and management remain centralised in Azure API Management.

**Requirements and operation:**
1. Use a supported classic APIM tier: Developer for evaluation or Premium for production.
2. Create a self-hosted gateway resource in the APIM instance and associate it with the relevant APIs/products.
3. Deploy the gateway container to Docker for evaluation or Kubernetes for production; provide the gateway token/credentials and configuration.
4. Allow outbound connectivity from the gateway to its APIM configuration endpoint so it can download configuration and report status/telemetry.
5. Provide local scaling, load balancing, monitoring, persistent storage for configuration backup and high availability.

More gateway facts:
- The gateway authenticates to its APIM instance with a gateway token (which expires and must be rotated) or with Microsoft Entra ID.
- It needs outbound 443 to the instance's configuration endpoint. No inbound connection from Azure is required.
- Developer tier allows a single gateway node. Premium bills per self-hosted gateway deployment.

If connectivity to Azure is lost, the gateway is designed to **fail static**: a running gateway continues with its in-memory configuration. With configuration backup on a persistent volume, a stopped gateway can also restart using the last downloaded configuration. It cannot receive configuration updates or upload telemetry until connectivity returns.

The self-hosted gateway does not remove the need for a managed APIM instance. Azure remains the control plane; you own the container platform, local availability, network connectivity and lifecycle of the gateway.

Learn more: [Self-hosted gateway overview](https://learn.microsoft.com/azure/api-management/self-hosted-gateway-overview) · [Gateway feature comparison](https://learn.microsoft.com/azure/api-management/api-management-gateways-overview).

## Workflow integration with Logic Apps

Azure Logic Apps is a managed workflow integration service. It is useful when a process coordinates connectors, APIs, SaaS applications and enterprise systems, especially when the workflow is more integration/configuration driven than custom-code driven.

Choose Logic Apps when:
- A business process connects several systems using available connectors.
- The workflow needs orchestration, approvals, scheduled triggers or event-driven triggers.
- Low-code workflow authoring and managed connector operations reduce custom integration code.

**Consumption or Standard.** The two hosting options are compared in [17 – Logic Apps](17-service-tier-comparisons.md#logic-apps). Consumption is multitenant and typically one workflow per Logic App resource, with consumption-based billing. Standard is single-tenant, can host multiple workflows, supports stateful and stateless workflows, and provides VNet integration and private endpoint capabilities. Choose Standard when the workflow runtime itself must integrate with a virtual network or be privately exposed; the on-premises data gateway can let supported connectors in either model reach on-premises systems. Do not confuse the on-premises data gateway with VNet integration.

Use Functions or application code when the requirement is specialised computation or complex domain logic. Logic Apps can work alongside APIM, Service Bus and Event Grid: APIM exposes the API, Logic Apps orchestrates the workflow, and messaging services decouple longer-running work.

See [Azure Logic Apps overview](https://learn.microsoft.com/azure/logic-apps/logic-apps-overview) and [enterprise integration architecture](https://learn.microsoft.com/azure/architecture/reference-architectures/enterprise-integration/).

## Azure Static Web Apps

Static Web Apps hosts frontend assets (HTML, CSS, JavaScript and images) with global distribution, managed TLS, custom domains and CI/CD integration with GitHub or Azure DevOps. It can provide serverless APIs through Azure Functions.

The Free and Standard plans are compared in [17 – Azure Static Web Apps](17-service-tier-comparisons.md#azure-static-web-apps). Production means Standard: it is the only plan with an SLA, private endpoints and the option to link your own Functions app.

- The managed Functions API for Static Web Apps is optimised for HTTP APIs. It does not support every Functions trigger or runtime capability.
- If you need Durable Functions, timer triggers, queue triggers or a broader Functions feature set, use a separate Functions app and link it to the Static Web App where supported.
- Use App Service when the workload is a full server-rendered web application or needs broader backend hosting/runtime control. Use Storage static website hosting for simpler static content without the integrated app/API workflow.

Learn more: [Static Web Apps overview](https://learn.microsoft.com/azure/static-web-apps/overview) · [Free and Standard plans](https://learn.microsoft.com/azure/static-web-apps/plans).

## Azure SignalR Service

Azure SignalR Service provides managed real-time client connections and server-to-client messaging using WebSockets and SignalR. Use it for chat, live dashboards, collaboration and push notifications where clients need low-latency updates without every application server maintaining all client connections.

**Service modes:**

| Mode | Application model | Choose it when |
|---|---|---|
| **Default** | Application servers host SignalR hubs and connect to the SignalR service; the service proxies client connections to those servers | Existing ASP.NET Core SignalR application or you need hub-server logic |
| **Serverless** | No hub server is required; clients connect to SignalR and backend functions/services send messages through bindings, REST API or SDK | Event-driven app using Azure Functions and no persistent hub server |
| **Classic** | Mixed behaviour based on whether a hub server is connected | Backward compatibility only; not recommended for new designs |

In Default mode, client connections are routed to a hub server and are sticky for the connection lifetime. Keep at least one hub server connected; if the server handling a connection goes offline, those client connections are dropped and must reconnect.

In Serverless mode, SignalR manages client connections and can deliver client events to configured upstream endpoints. There is no connection stickiness and the server SDK cannot establish normal hub-server connections.

Pricing tiers and unit limits are in [17 – Azure SignalR Service](17-service-tier-comparisons.md#azure-signalr-service). Availability zones, autoscale, custom domains and geo-replication are Premium-only features (check the current SKU/region matrix for exact availability).

SignalR is not an event ingestion platform. Use Event Hubs for high-volume event streaming and SignalR to push selected updates to connected users.

Learn more: [SignalR service modes](https://learn.microsoft.com/azure/azure-signalr/concept-service-mode) · [Scale SignalR](https://learn.microsoft.com/azure/azure-signalr/signalr-howto-scale-signalr).

## Caching and Azure Managed Redis

A cache stores data closer to the application to reduce latency and load on the source data store. Caching is most effective for frequently read data that changes less often than it is read. It is not a replacement for the system of record.

### Cache-aside pattern

1. Application checks the cache for the requested item.
2. If present, return the cached value (cache hit).
3. If absent, read from the source database, return the value and populate the cache (cache miss).
4. On data changes, invalidate or update the corresponding cache entry according to the consistency requirement.

The application controls when data is loaded and invalidated. This makes cache-aside flexible, but stale data is possible if invalidation or expiry is not designed properly.

### Other patterns

- **Read-through:** cache abstraction loads data from the source on a miss.
- **Write-through:** writes update the cache and backing store as part of the write path.
- **Write-behind (write-back):** application writes to cache first and the cache updates the backing store asynchronously. This can improve write performance but introduces durability and data-loss risks; use only when the platform and business requirements explicitly support it.

### Azure Managed Redis design points

Azure Managed Redis is Microsoft's managed Redis offering for shared in-memory data structures and caching. It can serve multiple application instances and supports more than simple key/value storage.

Consider:
- **TTL:** set expiry based on how stale the application can tolerate data becoming. Longer TTL reduces source reads but increases stale-data risk.
- **Invalidation:** decide how updates to the source invalidate or refresh cached entries. Cache invalidation is a correctness concern, not just a performance setting.
- **Cache stampede:** when a popular key expires, many requests can hit the source simultaneously. Use techniques such as request coalescing, staggered expiry or pre-warming where justified.
- **Hot keys and memory:** distribute keys sensibly, monitor memory and eviction, and avoid caching large low-value objects.
- **Failure behaviour:** decide whether the application can fall back to the source database when cache is unavailable. Do not make a cache a hidden single point of failure.
- **Security:** use private networking where appropriate, strong authentication/authorisation, TLS and least privilege. Do not store secrets or sensitive data in a cache without a clear protection and expiry model.

Capabilities to design with (tiers are in [17 – Azure Managed Redis](17-service-tier-comparisons.md#azure-managed-redis)):
- **High availability** replicates each shard and spreads replicas across zones. Run production with it on.
- **Clustering policy** controls how clients connect to the internally clustered service: OSS exposes Redis Cluster behaviour and requires a cluster-aware client; Enterprise presents a single endpoint through a proxy; Non-clustered avoids sharding for smaller caches. Select the policy at provisioning because changing it later is restricted.
- **Persistence** (RDB snapshots or AOF) reloads data after a full outage. It is recovery for the cache, not a database backup.
- **Active geo-replication** links instances in several regions as writable peers. It requires HA on every linked instance; all instances must have matching configuration. It cannot be combined with data persistence, is unavailable on Flash Optimized and Balanced B0/B1, and supports only RediSearch and RedisJSON modules. Use it for a globally distributed cache or session store only when eventual consistency is acceptable.
- **Network access** is by private endpoint. There is no VNet injection, unlike the legacy Premium tier.
- **Authentication:** Microsoft Entra ID in preference to access keys.

Azure Cache for Redis is being retired in favour of Azure Managed Redis. Basic, Standard and Premium caches retire on 30 September 2028; Enterprise and Enterprise Flash retire on 31 March 2027. New-customer creation restrictions began 1 April 2026 for Basic/Standard/Premium, while existing customers can continue creating those tiers until retirement. Older exam material may still use the legacy tier names.

Cache data that is safe to recompute or retrieve again. Do not make the cache the only durable copy of important business data unless the selected service and design explicitly provide the required durability guarantees.

See [Azure caching guidance](https://learn.microsoft.com/azure/architecture/best-practices/caching) and [Azure Managed Redis architecture](https://learn.microsoft.com/azure/redis/architecture).

## Dapr for microservice building blocks

**Distributed Application Runtime (Dapr)** provides language-independent APIs through a sidecar alongside each microservice. It abstracts common distributed-application capabilities so services don't need to implement each integration directly.

| Building block | What it provides |
|---|---|
| Service invocation | Service discovery and service-to-service calls, with supported retries and mTLS |
| State management | CRUD/transaction APIs over supported state stores |
| Pub/sub | Publish and subscribe through a pluggable message broker component |
| Bindings | Trigger an application from an external event or invoke an external system |
| Secrets | Retrieve secrets from supported secret stores |
| Actors | Stateful, single-threaded virtual actors |
| Observability | Distributed tracing and metrics integration |

Dapr runs as a sidecar and uses components to connect to back-end services. For example, the pub/sub API can use Azure Service Bus or Event Hubs components; state management can use Cosmos DB, Blob Storage, Table Storage or SQL Server components, subject to the supported component list.

**Dapr is not a service mesh or a traffic-splitting solution.** It focuses on application building blocks. A service mesh focuses on network-level service-to-service traffic, policy and routing. In Azure Container Apps, use **multiple revision mode** and traffic weights for canary/blue-green traffic splitting. In AKS, use an appropriate ingress or service-mesh capability for traffic routing/splitting.

For AKS, the Dapr extension installs and manages the Dapr control plane. For Azure Container Apps, Dapr is an integrated platform feature. Container Apps supports a subset of the open-source Dapr components.

Learn more: [Dapr overview for AKS](https://learn.microsoft.com/azure/aks/dapr-overview) · [Dapr in Container Apps](https://learn.microsoft.com/azure/container-apps/dapr-overview) · [Container Apps revisions and traffic splitting](https://learn.microsoft.com/azure/container-apps/revisions).

## Additional exam traps

- **Service Bus duplicate detection is send-side protection.** It does not guarantee exactly-once business processing; consumers still need idempotency.
- **Event Grid is not an ordered event log.** Delivery is at least once and events can arrive out of order; use Event Hubs when replay within a retention window and ordered processing within partitions are required.
- **Event Hubs tier choice changes quotas.** Basic has one consumer group and one-day retention; Standard has up to 20 consumer groups and seven-day retention; Premium supports up to 100 consumer groups and 90-day retention; Dedicated supports up to 1,000 consumer groups and 90-day retention. Check current limits for partitions and capacity units in [Note 17](17-service-tier-comparisons.md#event-hubs).
- **APIM policy availability is tier-dependent.** For example, `rate-limit-by-key` and `quota-by-key` aren't available on Consumption; subscription-based rate limiting/quota policies are available. Check the policy reference, not just the general APIM tier feature list.
- **Logic Apps Standard is not simply “Consumption with more features”.** It is single-tenant hosting with different networking, workflow, runtime and billing characteristics.
- **SignalR Default mode needs at least one connected hub server.** Client connections are sticky to a hub server; when that server goes offline, its client connections drop and must reconnect. Serverless mode has no hub-server connection or stickiness.
- **Azure Managed Redis active geo-replication is eventually consistent.** It is not a strongly consistent multi-region database and cannot be combined with data persistence.

## Common architecture patterns

### Queue-based load levelling

A queue buffers bursts between producers and consumers. Consumers process at a rate the backend can sustain. This smooths demand but increases end-to-end latency and requires queue-depth/age monitoring and a scaling strategy for consumers.

### Competing consumers

Multiple workers consume from one queue to increase throughput. Ensure processing is idempotent, concurrency is safe and ordering requirements are understood. If strict per-entity ordering is required, use Service Bus sessions or another partitioning strategy.

### Publish/subscribe

A publisher emits a message/event once and multiple subscribers receive it independently. Add subscribers without requiring the publisher to know their identities. Use Service Bus topics for reliable business messages; Event Grid for state-change notifications.

### Saga / distributed workflow

A business transaction spanning multiple services cannot normally rely on one database transaction. A saga coordinates local transactions and compensating actions when a later step fails. Use durable messaging/workflow state; design for retries, duplicate delivery, timeouts and compensation failures.

### API gateway

APIM centralises cross-cutting API concerns and provides a stable interface to backends. Keep domain logic and authoritative data access in backend services.

## Exam decision signals and traps

| Scenario wording | Likely design choice | Watch out |
|---|---|---|
| Order must be processed even if receiver is offline | Service Bus queue | Event Grid is not a business-work queue |
| Several systems need their own copy of an order message | Service Bus topic/subscriptions | A queue distributes work among competing consumers; it does not broadcast a copy to each consumer |
| Preserve order for messages belonging to one customer/order | Service Bus sessions | Ordering is limited to the relevant session; this does not provide global FIFO across all messages |
| React when a blob is created or resource changes | Event Grid | It routes notifications; it is not a retained analytics stream |
| Ingest high-volume telemetry with multiple independent readers | Event Hubs | Ordering is per partition; choose partition key carefully |
| Need to replay recent telemetry | Event Hubs offsets/checkpoints within retention | Event Grid is not a replay store |
| Expose many backend APIs through one governed endpoint | API Management | APIM does not replace backend authorisation or business logic |
| Connect SaaS applications and orchestrate a business workflow | Logic Apps | Use code/Functions for specialised computation |
| Frequently read data is slow to retrieve from database | Cache-aside with Managed Redis | Define TTL and invalidation; cache can return stale data |
| Must not lose a message if processing fails | Service Bus Peek-Lock and DLQ strategy | Consumer must settle only after successful processing and remain idempotent |

## Architecture review questions

- Is communication synchronous because the caller needs an immediate answer, or can it be asynchronous?
- Is the payload a command/message, a discrete notification or a continuous stream?
- What delivery, ordering, replay, duplicate-handling and retention guarantees are required?
- Can consumers be unavailable or slower than producers? How are backlogs measured and drained?
- Are retries bounded, and where do poison messages go?
- Does the API gateway enforce the right cross-cutting controls without absorbing domain logic?
- What data is cached, how stale can it be, and how is it invalidated?
- Can the solution continue safely if the broker, event handler, API gateway or cache is unavailable?

## Microsoft Learn references

- [Choose between Event Grid, Event Hubs and Service Bus](https://learn.microsoft.com/azure/service-bus-messaging/compare-messaging-services)
- [Architecture best practices for Azure Service Bus](https://learn.microsoft.com/azure/well-architected/service-guides/azure-service-bus)
- [Architecture best practices for Azure Event Grid](https://learn.microsoft.com/azure/well-architected/service-guides/azure-event-grid)
- [Architecture best practices for Azure Event Hubs](https://learn.microsoft.com/azure/well-architected/service-guides/azure-event-hubs)
- [Basic enterprise integration on Azure](https://learn.microsoft.com/azure/architecture/reference-architectures/enterprise-integration/)
