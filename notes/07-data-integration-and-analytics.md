# Data Integration and Analytics Design

Azure Data Factory • Event Hubs • Stream Analytics • Databricks • Synapse Analytics • Azure Data Explorer • Data Pipelines

Choose the service from the workload, not from the fact that it handles data.

---

## Start with the data movement pattern

| Requirement | Typical choice | Why |
|---|---|---|
| Move data between many systems on a schedule | Azure Data Factory (ADF) | Managed pipelines, connectors, scheduling and orchestration |
| Ingest and transform large-scale batch data | ADF + Azure Databricks or Synapse | Separate orchestration from distributed processing |
| Process events continuously with SQL-like queries | Azure Stream Analytics | Managed streaming engine with windowing and event-time processing |
| Ingest a very high volume of events from many producers | Azure Event Hubs | Durable event-ingestion service; consumers process independently |
| Explore and analyse large volumes of telemetry/log/time-series data | Azure Data Explorer | Fast interactive analytics using Kusto Query Language (KQL) |
| Build a lakehouse for engineering, BI and data science | Azure Databricks | Spark-based processing, Delta Lake and shared data governance |
| Run an integrated analytics workspace with SQL and Spark options | Azure Synapse Analytics | Workspace combining data integration, SQL and Spark capabilities |

**Important:** Event Hubs is primarily an ingestion and event-streaming platform, not the stream-processing engine. Pair it with Stream Analytics, Databricks or another consumer when transformation or analytics is required.

## Azure Data Factory

ADF is a cloud data-integration and orchestration service. It connects source and destination systems and coordinates data movement and transformation.

### Main building blocks

- **Pipeline:** logical workflow containing activities.
- **Activity:** an operation, such as Copy, Execute Pipeline, stored procedure, notebook or data flow.
- **Linked service:** connection information for a data store or compute service.
- **Dataset:** describes the data structure or location used by an activity.
- **Integration Runtime (IR):** compute and connectivity infrastructure used to move data, dispatch activities and, where applicable, run data flows.
- **Trigger:** starts a pipeline on a schedule, at a tumbling-window interval, or in response to an event.

### Integration Runtime choice

| Runtime | Use it when |
|---|---|
| Azure IR | Data movement between publicly reachable or Azure-connected stores; managed data flows and dispatching activities |
| Self-hosted IR | A source or destination is inside a private on-premises network or otherwise requires a customer-managed network bridge |
| Azure-SSIS IR | You need to run existing SQL Server Integration Services (SSIS) packages in Azure |

Do not confuse a self-hosted IR with a gateway for every scenario: it is the ADF/Synapse runtime installed in an environment that can reach the private data source.

Integration runtime details:

| | Azure IR | Self-hosted IR | Azure-SSIS IR |
|---|---|---|---|
| Runs | Managed, in Azure | Software on your Windows machines | Managed VM cluster |
| Region | Auto-resolve, or pinned for data residency | Where you install it | You choose |
| Private data | Managed VNet with managed private endpoints to Azure PaaS | On-premises or VNet sources with no private endpoint path | Join a VNet to reach on-premises |
| High availability | Built in | Up to four nodes, active-active | Multiple nodes |
| Extra needs | – | Outbound 443 only; no inbound ports | SSISDB in Azure SQL Database or Managed Instance |

- Managed VNet plus managed private endpoints is the answer for "copy between private Azure services without managing a VM".
- A self-hosted IR can be shared with other factories as a linked runtime.
- Stop the Azure-SSIS IR when idle; it bills while running. Azure Hybrid Benefit applies to its SQL licence.

Trigger types: schedule (wall-clock), tumbling window (fixed, contiguous, non-overlapping slices with retry, dependency and backfill), storage event (blob created or deleted) and custom event (Event Grid).

### Copy, transform and orchestrate

- **Copy Activity** moves data from a source to a sink. It is not itself a general-purpose transformation engine.
- **Mapping Data Flow** provides visual, managed transformations without writing Spark code.
- **External compute activity** can invoke Databricks notebooks, stored procedures or other processing services. Use this when transformation needs specialised code or compute.
- **Control-flow activities** provide branching, loops, dependencies and pipeline composition.

For incremental loads, use a reliable change marker such as a watermark column, change tracking or change data capture (CDC), where supported. A full reload is simpler but can be expensive and disruptive for large datasets.

**Security design:** use managed identity where supported, keep credentials in Azure Key Vault when secrets are required, and use private connectivity where data must not traverse public endpoints. Validate the connector and runtime support for the chosen network configuration.

## Synapse Analytics and Databricks

These platforms overlap, but they are not interchangeable in every scenario.

### Azure Synapse Analytics

A Synapse workspace brings together analytics capabilities, including:

- **Dedicated SQL pool:** provisioned MPP data warehouse compute. Suitable for predictable, large-scale relational analytics and warehouse workloads.
- **Serverless SQL pool:** query data in supported data-lake formats without provisioning a dedicated SQL pool. Useful for exploration and lake queries; cost is based on data processed.
- **Apache Spark pools:** distributed processing for data engineering, notebooks and analytics.
- **Pipelines:** orchestration and data movement based on ADF pipeline concepts.

Choose a dedicated SQL pool when you need provisioned warehouse capacity and predictable performance. Choose serverless SQL when querying lake data on demand is more appropriate than maintaining a continuously provisioned warehouse.

Dedicated SQL pool design facts:
- Capacity is in DWUs. Pausing stops compute billing; storage is still charged.
- Table distribution: **hash** for large fact tables (pick a join/group column with even spread), **round-robin** for staging and tables with no good key, **replicated** for small dimension tables so joins avoid data movement.
- Load with the `COPY` statement or PolyBase from Data Lake. Singleton inserts are slow.

Serverless SQL pool bills per TB of data processed and stores nothing itself; it reads Parquet, Delta, CSV and JSON through `OPENROWSET` or external tables.

Azure Synapse Link gives near-real-time analytics over Cosmos DB (analytical store) or SQL without building pipelines.

### Azure Databricks

Databricks is a managed analytics platform built around Apache Spark and the lakehouse pattern.

- Use Spark for distributed transformation and processing of large datasets.
- Delta Lake adds table capabilities such as ACID transactions and schema enforcement to data-lake storage.
- Unity Catalog provides centralised data and AI governance, access control and lineage capabilities.
- A medallion pattern organises data by refinement: **Bronze** (raw), **Silver** (validated/cleaned), **Gold** (business-ready).

Choose Databricks when Spark-based engineering, large-scale transformations, data science or a lakehouse architecture is central. It is usually unnecessary for a simple scheduled copy between two stores.

### Quick comparison

| Need | Better starting point |
|---|---|
| Schedule and orchestrate movement across many connectors | ADF pipelines |
| SQL-based warehouse with provisioned MPP capacity | Synapse dedicated SQL pool |
| Query lake files without provisioning a warehouse | Synapse serverless SQL pool |
| Distributed Spark engineering and lakehouse workloads | Azure Databricks or Synapse Spark, based on platform needs |
| Visual, low-code transformations in a pipeline | ADF Mapping Data Flow |

## Event ingestion and stream analytics

### Azure Event Hubs

Use Event Hubs to ingest and buffer high-throughput event streams from applications, devices and services.

- Producers publish events to an event hub.
- Consumers read events independently using consumer groups.
- Partitions provide parallelism and ordering within a partition; ordering is maintained within a partition, not across the entire event hub.
- Event Hubs retains events for a configured period, allowing consumers to read or replay within that retention window. It is not a permanent data lake or a replacement for a database.

Use Kafka-compatible endpoints when an existing Kafka client ecosystem is useful; this does not mean Event Hubs is a self-managed Kafka cluster.

### Event Hubs: Capture, Kafka and tiers

**Event Hubs Capture** automatically writes the incoming event stream to Azure Blob Storage or ADLS Gen2 for downstream analytics and long-term retention. It is a storage/archival path, not a stream-processing engine. Configure the destination and time/size window; the service writes files when the configured threshold is reached. Use Stream Analytics, Databricks or another consumer to transform and analyse the events.

**Kafka compatibility** lets existing Kafka producers and consumers connect to Event Hubs using the Kafka protocol and endpoint. It avoids operating a separate Kafka cluster, but Event Hubs remains a managed Azure event-ingestion service; it is not a fully interchangeable self-managed Kafka deployment. Check Kafka version/API and feature compatibility for the client and workload.

The Basic, Standard, Premium and Dedicated tiers, with retention, consumer-group and event-size limits, are compared in [17 – Azure Event Hubs](17-service-tier-comparisons.md#azure-event-hubs).

Do not confuse Event Hubs **Geo-Disaster Recovery** with **Geo-Replication**. Metadata Geo-DR is available from Standard and above and does not replicate event data. Geo-Replication is available on Premium and Dedicated and replicates metadata and event data. Failover/promotion is customer initiated.

Learn more: [Event Hubs tier comparison](https://learn.microsoft.com/azure/event-hubs/compare-tiers) · [Event Hubs Capture](https://learn.microsoft.com/azure/event-hubs/event-hubs-capture-overview) · [Kafka support](https://learn.microsoft.com/azure/event-hubs/azure-event-hubs-kafka-overview).

### Azure IoT Hub

Use IoT Hub when the workload is specifically about securely connecting and managing IoT devices, not simply ingesting a large event stream.

Core capabilities:
- Per-device identity and authentication.
- Device-to-cloud telemetry and message routing.
- Cloud-to-device communication.
- Device twins (desired and reported properties).
- Direct methods for immediate device commands.
- File upload from devices.
- Device Provisioning Service (DPS) for zero-touch provisioning at scale.

Tiers are compared in [17 – Azure IoT Hub](17-service-tier-comparisons.md#azure-iot-hub). The rule: **Basic** is one-way telemetry from device to cloud; anything that talks back to the device (cloud-to-device messages, device twins, direct methods) or uses IoT Edge needs **Standard**. Free has the Standard feature set but is for evaluation and cannot be upgraded.

Do not confuse the three cloud-to-device options:
- **Direct method:** immediate request/response; device must be online.
- **Desired property in a device twin:** durable desired state; the device can read it when it reconnects.
- **Cloud-to-device message:** one-way notification/message, retained for a limited period.

**IoT Hub vs Event Hubs:** IoT Hub adds device identity, device management and bidirectional communication. Event Hubs is a high-throughput event stream for general producers and consumers. IoT Hub uses an Event Hubs-compatible endpoint for telemetry ingestion, but the services are not interchangeable.

Learn more: [IoT Hub vs Event Hubs](https://learn.microsoft.com/azure/iot-hub/iot-hub-compare-event-hubs) · [IoT Hub tiers](https://learn.microsoft.com/azure/iot-hub/iot-hub-scaling) · [Cloud-to-device options](https://learn.microsoft.com/azure/iot-hub/iot-hub-devguide-c2d-guidance).

### Azure Stream Analytics

Use Stream Analytics for managed, continuous stream processing, especially when SQL-like queries, time windows and straightforward outputs meet the requirement.

- Inputs can include Event Hubs, IoT Hub and supported storage sources.
- Queries can filter, aggregate, join reference data and group events over time windows.
- Outputs can include supported data stores and services such as Azure SQL, Blob Storage and Power BI.
- Streaming units control job resources; sizing and partitioning affect throughput and parallelism.

Window types, by name:

| Window | Behaviour | Example |
|---|---|---|
| **Tumbling** | Fixed size, no overlap; every event in exactly one window | Count per 5 minutes |
| **Hopping** | Fixed size, overlaps by a hop | 10-minute average, updated every 5 minutes |
| **Sliding** | Output only when an event enters or leaves the window | Alert when more than 3 errors occur within any 10 minutes |
| **Session** | Groups events separated by less than a timeout gap | User activity sessions |
| **Snapshot** | Groups events with the same timestamp | Simultaneous readings |

Reference data for joins comes from Blob Storage or Azure SQL. Late-arrival and out-of-order tolerances are job settings. A job can also run on IoT Edge for processing at the device.

**Event Hubs vs Stream Analytics:** Event Hubs receives and buffers events. Stream Analytics processes the stream. A common design is Event Hubs → Stream Analytics → storage/dashboard/action.

Use Databricks Structured Streaming instead when the processing requires Spark, complex transformations, richer engineering workflows or a lakehouse pipeline.

## Azure Data Explorer

Azure Data Explorer (ADX) is designed for fast interactive analysis of large volumes of telemetry, logs, metrics and time-series data using KQL.

Choose ADX when users need to explore high-volume event or operational data with low-latency analytical queries. It is not the default choice for transactional application data or a traditional relational warehouse.

A common pattern is to ingest events from Event Hubs into ADX, then use KQL for investigation, dashboards and operational analytics.

## Microsoft Fabric Eventhouse

An **Eventhouse** is the real-time analytics engine in Fabric, built around KQL databases. Use it for high-volume, time-based and semi-structured event data such as telemetry, application logs, IoT events and security records.

Typical flow:

```text
Event sources
   |
   v
Fabric Eventstream (ingest / filter / transform / route)
   |
   v
Eventhouse / KQL database
   |
   +--> KQL queries and dashboards
   +--> Real-Time Intelligence / Activator
   +--> OneLake and other Fabric workloads
```

An Eventhouse can contain multiple KQL databases that share capacity and management. Eventstreams bring events into Fabric, apply optional transformations and route data to Eventhouse or other destinations.

**Eventhouse vs Azure Data Explorer:**
- Both use KQL and are designed for fast interactive analytics over large event/time-series datasets.
- Eventhouse is the managed real-time analytics experience inside Microsoft Fabric, integrated with Eventstreams, Real-Time Intelligence, OneLake and Fabric capacity.
- Azure Data Explorer is a standalone Azure analytics service with its own cluster/database architecture and capacity model.
- Choose based on the wider platform, integration, governance and operational model—not just KQL query capability.

Do not confuse Eventhouse with Event Hubs. Event Hubs ingests and retains event streams for consumers; Eventhouse stores and queries event data for analytics. Eventstreams can connect sources such as Event Hubs, Kafka and other event producers to Fabric destinations.

Learn more: [Eventhouse overview](https://learn.microsoft.com/fabric/real-time-analytics/eventhouse) · [Fabric Eventstreams](https://learn.microsoft.com/fabric/real-time-intelligence/event-streams/overview).

## Data warehouse, data lake and lakehouse

| Pattern | Main purpose | Typical data |
|---|---|---|
| Data warehouse | Curated, structured data for BI and reporting | Relational, modelled data |
| Data lake | Store large volumes of raw data in varied formats | Structured, semi-structured and unstructured files |
| Lakehouse | Combine lake flexibility with managed table and warehouse-style capabilities | Raw through curated analytical data |

A data lake is not automatically a warehouse: raw files still need governance, quality controls, metadata and suitable query/processing services. A lakehouse adds table semantics and governance over lake storage.

## Microsoft Fabric: integrated analytics platform

Microsoft Fabric is a SaaS analytics platform that combines Data Factory, Data Engineering, Data Science, Real-Time Intelligence, Data Warehouse and Power BI experiences over a shared data foundation called **OneLake**. OneLake is built on ADLS Gen2 and provides a tenant-wide logical data lake.

Consider Fabric when the requirement is an integrated analytics and BI platform with shared data, governance and workloads rather than assembling each capability independently. It does not make ADF, Synapse or Databricks universally obsolete: compare required engineering/runtime capabilities, existing platform investment, networking, governance, capacity model and integration constraints.

**Exam distinction:** Fabric is the integrated SaaS analytics experience; OneLake is its shared logical data lake. Azure Data Factory remains a standalone Azure data integration/orchestration service, while Databricks is a Spark/lakehouse platform with its own compute and governance model.

[Microsoft Fabric overview](https://learn.microsoft.com/fabric/get-started/microsoft-fabric-overview).

## Design considerations

- **Batch or streaming?** Batch is suitable when minutes or hours of latency are acceptable. Streaming is appropriate when events must be acted on continuously.
- **Orchestration or processing?** ADF coordinates work; Databricks, Synapse Spark, SQL engines or Stream Analytics perform the relevant processing.
- **Incremental or full load?** Prefer incremental extraction for large or frequently updated sources when a dependable change mechanism exists.
- **Private data sources?** Check whether Azure IR with managed virtual network/private endpoints or a self-hosted IR is required. Confirm network and connector support rather than assuming every connector supports every path.
- **Data governance?** Apply least-privilege access, classify sensitive data, manage secrets, and track lineage. For Databricks lakehouses, consider Unity Catalog.
- **Resilience and replay?** Use durable event ingestion and appropriate retention/checkpointing. Design consumers to handle retries and duplicate delivery; end-to-end exactly-once processing is not guaranteed across every service boundary.
- **Cost?** Consider data volume processed, pipeline activity and data movement, provisioned warehouse/Spark capacity, streaming units, retention and cross-region transfer.

## Scenario signals and exam traps

| Scenario wording | Design direction |
|---|---|
| Copy from on-premises SQL Server to Azure on a schedule | ADF pipeline with self-hosted IR if the source is reachable only from the private network |
| Orchestrate multiple copy and transformation steps | ADF pipeline with activities and dependencies |
| Transform large datasets using distributed Spark | Databricks or Synapse Spark |
| Query files in a data lake without keeping a dedicated SQL warehouse running | Synapse serverless SQL pool |
| Predictable warehouse workload requiring provisioned MPP compute | Synapse dedicated SQL pool |
| Ingest millions of events from distributed producers | Event Hubs |
| Continuously aggregate events using SQL-like window queries | Stream Analytics, commonly consuming from Event Hubs |
| Analyse large volumes of logs and telemetry using KQL | Azure Data Explorer |
| Organise raw, cleansed and curated lakehouse data | Bronze/Silver/Gold medallion pattern |

**Common traps**

- ADF is primarily orchestration and data movement; it is not the same as a distributed analytics engine.
- Event Hubs ingests and buffers events; it does not replace Stream Analytics or Databricks for stream processing.
- A consumer group gives an independent view of an Event Hubs stream; partitions provide parallelism and per-partition ordering.
- Synapse serverless SQL does not mean a dedicated SQL pool that automatically scales to zero. They are different compute models.
- Databricks is not required just because data is stored in a data lake. Match the platform to transformation complexity and team requirements.
- Data Factory's self-hosted IR is often the key requirement when a pipeline must reach a private on-premises source.

## Related notes

- [Semi-structured and unstructured data](06-semi-structured-and-unstructured-data.md) – storage services and data protection.
- [Relational data design](05-relational-data-design.md) – transactional database platform selection.
- [Application architecture design](11-application-architecture-design.md) – messaging and event-driven application integration.
- [Logging and monitoring design](04-logging-and-monitoring-design.md) – operational monitoring and diagnostic data.

## Microsoft Learn

- [Azure Data Factory and Synapse pipelines: pipelines and activities](https://learn.microsoft.com/azure/data-factory/concepts-pipelines-activities)
- [Copy activity overview](https://learn.microsoft.com/azure/data-factory/copy-activity-overview)
- [Linked services](https://learn.microsoft.com/azure/data-factory/concepts-linked-services)
- [Azure Data Factory tutorials and integration patterns](https://learn.microsoft.com/azure/data-factory/data-factory-tutorials)
- [Azure Databricks architecture](https://learn.microsoft.com/azure/databricks/getting-started/architecture)
- [What is a data lakehouse?](https://learn.microsoft.com/azure/databricks/lakehouse)
- [Medallion lakehouse architecture](https://learn.microsoft.com/azure/databricks/lakehouse/medallion)
- [Azure Stream Analytics documentation](https://learn.microsoft.com/azure/stream-analytics/)
- [Process Event Hubs data with Stream Analytics](https://learn.microsoft.com/azure/event-hubs/process-data-azure-stream-analytics)
