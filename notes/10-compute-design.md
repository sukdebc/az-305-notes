# Compute Design

Azure Virtual Machines • Containers • Azure Kubernetes Service • App Service • Azure Functions • Batch • Compute Selection

Choose compute from the workload's operating model, control requirements, scaling pattern and operational capacity. The main decision is how much of the runtime and infrastructure the team needs to manage.

This note covers virtual machines, containers, platform-hosted applications, serverless functions and batch processing. Application integration patterns are in [Note 11 – Application Architecture Design](11-application-architecture-design.md); availability design is in [Note 09 – High Availability Design](09-high-availability-design.md).

---

## Start with the workload

| Requirement | Likely starting point | Why |
|---|---|---|
| Full OS control, custom agents, legacy software or specialised drivers | Azure Virtual Machines | You control the guest OS and runtime |
| Web application with standard runtime and minimal infrastructure management | Azure App Service | Managed web hosting, deployment slots and platform scaling |
| Package an application and its dependencies consistently | Containers | Portable, repeatable runtime packaging |
| Run containers without managing Kubernetes | Azure Container Apps or Azure Container Instances | Managed container execution at different levels of orchestration |
| Orchestrate many containerised services with Kubernetes APIs and ecosystem | Azure Kubernetes Service (AKS) | Managed Kubernetes control plane; you still operate cluster workloads and configuration |
| Execute short event-triggered code with automatic scaling | Azure Functions | Event-driven serverless execution |
| Run large numbers of independent or parallel compute jobs | Azure Batch | Job, task, pool and compute-node management |

Do not select a service just because it can run the code. Match the operational model to the requirement. A VM can run containers, and a container can run in several Azure services; the distinction is who manages scheduling, scaling, networking and the underlying compute.

## Virtual machines

Choose an Azure VM when the workload needs control that a PaaS service does not provide: operating-system access, custom software, legacy dependencies, specialised hardware, or migration with minimal application change.

### VM size families

Select a family based on measured workload characteristics, not just vCPU count.

| Family | Optimised for | Typical signal |
|---|---|---|
| General purpose | Balanced CPU-to-memory | Web/app servers, small/medium databases and dev/test |
| Compute optimised | High CPU-to-memory | CPU-bound application or batch processing |
| Memory optimised | High memory-to-CPU | In-memory analytics, large caches and memory-heavy databases |
| Storage optimised | High disk throughput and IOPS | High-throughput transactional or data workloads |
| GPU | Parallel processing and graphics/AI workloads | Model training/inference, rendering or visualisation |
| HPC | High-performance CPU/GPU and low-latency interconnect options | Scientific simulation and tightly coupled parallel workloads |

Consider vCPU, RAM, temporary disk, managed-disk throughput/IOPS, network bandwidth, accelerated networking, generation, processor architecture and regional/SKU availability. A larger VM does not automatically improve an I/O-bound workload. Benchmark with representative data and load.

### Reading a VM size name

| Series | Optimised for | Typical use |
|---|---|---|
| **B** | Burstable CPU credits | Dev/test, low-traffic servers |
| **D** | General purpose | Most application and web servers |
| **E** | Memory | Relational databases, in-memory caches |
| **F** | Compute | Batch, gaming, CPU-bound services |
| **L** | Storage (local NVMe) | NoSQL, data warehousing on local disks |
| **M** | Very large memory | SAP HANA, the largest databases |
| **N** | GPU (NC compute, ND deep learning, NV visualisation) | Training, inference, rendering |
| **H** | HPC (HB, HC, HX), InfiniBand | Tightly coupled simulation |
| **DC / EC** | Confidential computing | Data protected in use |

Suffix letters: `a` AMD-based processor, `p` Arm-based processor, `d` includes local temporary disks, `s` supports Premium SSD, and `i` denotes an isolated VM size. Other suffixes can describe network, memory or storage characteristics, so use the current naming guide rather than assuming every letter has one universal meaning. Constrained-vCPU sizes retain memory and I/O while reducing the visible vCPU count, which can lower per-core software licensing costs.

### Disks

Disk types are compared in [17 – Managed disk types](17-service-tier-comparisons.md#managed-disk-types). Design points:

- **ZRS disks** (Premium SSD and Standard SSD) replicate synchronously across three availability zones. A VM is still zonal, but after a zone failure you can force-detach the data disk and attach it to a VM in another zone. ZRS is not supported for Ultra Disk or Premium SSD v2.
- **Shared disks** let several VMs attach one disk for clustered applications such as SQL Server failover cluster instances. Ultra Disk, Premium SSD v2, Premium SSD and Standard SSD support shared-disk mode, but only Premium SSD with ZRS can be shared across availability zones. Ultra Disk and Premium SSD v2 shared disks cannot span zones. Shared disks need cluster-aware software; they do not provide simultaneous safe multi-writer file access by themselves.
- **Ephemeral OS disks** live on the VM's local storage rather than remote Azure Storage. They are designed for stateless workloads and fast reimage; stop/deallocate is not supported, and redeploy, resize to another VM size or certain healing operations can reprovision the OS and lose its changes. They don't support Azure Backup, snapshots or Azure Site Recovery. Use for stateless scale sets and AKS nodes.
- Ultra Disk and Premium SSD v2 are data disks only, zonal, and let you change performance without resizing.

Disk encryption options:

| Option | Encrypts | Keys | Use when |
|---|---|---|---|
| **Server-side encryption** (always on) | Data at rest on OS and data disks | Platform-managed, or customer-managed through a disk encryption set | Default; add customer-managed keys for key control |
| **Encryption at host** | Temp disk, disk caches and the data flow to storage | Same as above | End-to-end encryption with no in-guest overhead; the usual answer to "temp disk must be encrypted" |
| **Azure Disk Encryption** | Volumes inside the guest (BitLocker or dm-crypt) | Key Vault | Legacy guest-level encryption option. For new designs, prefer server-side encryption and encryption at host where they meet the requirement; check the ADE retirement guidance before choosing it. |
| **Confidential disk encryption** | OS disk bound to the VM's TPM | Platform or customer | Confidential VMs |
| **Double encryption at rest** | Two layers with different keys | Platform plus customer | A compliance rule demands two layers |

**Exam traps**
- ZRS is a disk redundancy choice, not VM zone redundancy. The VM itself still needs a design that can run in another zone.
- A shared disk is a building block for a cluster; the guest OS/application must coordinate access and failover.
- Ephemeral OS disk is not a backup or recovery option. It is for disposable/stateless VM instances.

### VM security and image options

- **Trusted Launch** (Generation 2 VMs): secure boot and a virtual TPM. The default for new VMs.
- **Confidential VMs:** memory encrypted by the CPU so the host cannot read it.
- **Azure Compute Gallery:** versioned images replicated to the regions you deploy in, shareable across subscriptions and tenants.
- **Azure Hybrid Benefit:** bring Windows Server or SQL Server licences with Software Assurance, or RHEL/SLES subscriptions.
- **Capacity reservation:** reserves compute capacity for a specific VM size in a region or zone, subject to matching configuration and availability. Capacity reservation is billed at the VM rate; an Azure Reservation can provide a discount against eligible reserved capacity. A capacity reservation is not itself a price discount.

### VM cost and placement choices

- **Pay-as-you-go:** flexible, with no long-term commitment.
- **Azure Reservations / savings plans:** can reduce eligible compute costs in exchange for a commitment. Check scope, term, flexibility and eligible usage before choosing.
- **Azure Spot VMs:** use spare Azure capacity at a substantial discount, but capacity can be evicted. Suitable for interruptible workloads such as stateless batch jobs, CI workers and fault-tolerant processing; not for workloads requiring guaranteed availability.
- **Azure Dedicated Host:** provides physical servers dedicated to one organisation, useful for host-level isolation, compliance or licensing requirements. It costs more and constrains available hardware/regions.
- **Proximity Placement Groups:** keep supported Azure compute resources physically close to reduce inter-VM network latency. They do not guarantee application availability and can constrain placement capacity.

Use [VM size guidance](https://learn.microsoft.com/azure/virtual-machines/sizes/overview) and [VM pricing options](https://learn.microsoft.com/azure/virtual-machines/spot-vms) to verify the selected family and purchasing model. Spot is a pricing/capacity option, not a resilience strategy.

### When not to choose a VM

Avoid VMs when the application can run on a managed platform and there is no requirement for guest OS control. With VMs, the customer remains responsible for guest OS patching, runtime maintenance, capacity planning, backup configuration and much of the operational security.

## Application hosting with Azure App Service

App Service is a managed platform for web apps, REST APIs and supported background workloads. It removes the need to manage the underlying VM and web server while retaining application-level configuration and deployment control.

Choose App Service when:
- The workload is a conventional web application or API.
- The required language/runtime is supported by the platform.
- The team wants managed patching and platform capabilities rather than OS administration.
- Built-in deployment slots, autoscale, custom domains, TLS and platform authentication fit the design.

An App Service plan defines the compute resources shared by apps in that plan. Multiple apps can share a plan, but they also share its capacity. Scale the plan to add capacity for its apps; consider separate plans when isolation, independent scaling or cost ownership matters.

Tier features and limits are in [17 – App Service plans](17-service-tier-comparisons.md#app-service-plans). The gates to remember: custom domains start at Shared; TLS bindings, Always On, VNet integration and private endpoints at Basic; autoscale and deployment slots at Standard; zone redundancy at Premium v2; full network isolation at Isolated v2.

Networking features by direction:
- **Inbound:** access restrictions (IP, service tag or VNet rules), private endpoint, or an App Service Environment.
- **Outbound:** regional VNet integration (delegated subnet), or Hybrid Connections for a single TCP host and port on-premises with no VPN.

A deployment slot is a staging mechanism, not a separate compute platform or a substitute for a multi-region design.

## Containers

A container packages an application and its dependencies into an image. It provides a consistent runtime, but it does not by itself provide orchestration, persistent storage, service discovery or resilience.

### Choose the container service

| Service | Best fit | What you manage | Main trade-off |
|---|---|---|---|
| Azure Container Instances (ACI) | Simple, isolated container execution; short-lived tasks; quick start without orchestration | Container image, configuration, networking and lifecycle | No Kubernetes orchestration; limited platform for complex multi-service applications |
| Azure Container Apps (ACA) | Microservices, APIs, background workers and event-driven containers | Container image and app configuration; platform manages orchestration | Less Kubernetes control; ideal when you want managed container hosting rather than a cluster |
| Azure Kubernetes Service (AKS) | Complex container platforms needing Kubernetes APIs, custom scheduling, ecosystem integrations or extensive control | Workloads, cluster configuration, policies, upgrades planning, networking and operations; Azure manages the control plane | Highest operational complexity of these options |

**ACI** is useful when a container needs to run without creating a Kubernetes cluster. It can also be used for burst workloads or as a building block for other services. Do not treat it as a full application platform for complex service orchestration.

**Azure Container Apps** is a managed application platform built around containers. It supports revisions, ingress, traffic splitting, scale rules and KEDA-based event-driven scaling. It is a good default for many microservice and containerised API workloads when Kubernetes control is not a requirement. Consumption workloads can scale to zero; this can reduce idle cost but may introduce startup latency. Dedicated workload profiles provide dedicated compute for workloads that need it.

**AKS** is appropriate when Kubernetes itself is a requirement: Kubernetes APIs/operators, complex scheduling, portability of Kubernetes manifests, service mesh or a platform engineering model built around clusters. AKS is not automatically the best choice for every container workload. The control plane is managed, but nodes, workloads, upgrades, identity, network policy, observability and cluster configuration still require design and operations.

### Container Instances details

- A **container group** is the unit: containers that share a lifecycle, network and volumes, like a pod.
- Restart policy: `Always` (services), `OnFailure` or `Never` (run-to-completion tasks). Billing is per second of vCPU and memory.
- No autoscaling and no built-in load balancing. Scale by creating more groups.
- Deploy with a public IP and DNS label, or into a delegated VNet subnet for private access.
- Volumes: Azure Files share, secret, empty directory, Git repo.

### Container Apps details

- An **environment** is the boundary: one VNet, one Log Analytics destination, shared by its apps. Environment types and subnet sizes are in [17](17-service-tier-comparisons.md#azure-container-apps-workload-profiles).
- Ingress is per app: disabled, **internal** (environment VNet only) or **external**. Whether the environment itself is internal or external is fixed at creation.
- Scale rules: HTTP concurrency, TCP connections, or any KEDA scaler (Service Bus, Event Hubs, Kafka, cron). CPU and memory rules cannot scale to zero.
- Revision mode: **single** (new revision replaces the old) or **multiple** (several active, traffic split by weight or label).
- Secrets can reference Key Vault through the app's managed identity.
- Linux containers only. No access to the Kubernetes API and no privileged containers; those needs point to AKS.

### AKS design choices

**Networking**
- **Azure CNI Overlay:** pods get addresses from a private overlay range. Conserves VNet address space and is a strong default for many clusters where direct pod IP reachability from outside the cluster isn't required.
- **Azure CNI Pod Subnet:** pods get real VNet addresses and are directly reachable. Needs large subnets.
- **kubenet:** legacy; retires on 31 March 2028.
- Egress type: load balancer (default), NAT Gateway, or user-defined routing through a firewall.

**Node pools**
- **System** pools run cluster services; **user** pools run workloads. Keep them separate in production.
- Each pool has one VM size and its zones are fixed at creation. Windows pools need a Linux system pool.
- Spot node pools are user pools only. User pools can scale to zero.

**Scaling**

| Mechanism | Scales | Trigger |
|---|---|---|
| Horizontal Pod Autoscaler | Pod replicas | CPU, memory or custom metrics |
| KEDA add-on | Pod replicas, to zero | Events such as queue length |
| Cluster autoscaler | Nodes | Pods that cannot be scheduled |
| Virtual nodes | Pods onto Container Instances | Fast burst without waiting for nodes |

**Identity and access**
- Integrate the cluster with Microsoft Entra ID. Authorise with Kubernetes RBAC or with Azure RBAC for Kubernetes; disable local accounts.
- Pods reach Azure services with workload identity. The kubelet identity pulls images from Container Registry (AcrPull).
- A **private cluster** exposes the API server on a private endpoint. Authorised IP ranges are the lighter option for a public API server.
- The Secrets Store CSI driver mounts Key Vault secrets into pods.

**Ingress and storage**
- Ingress: the application routing add-on (managed NGINX), Application Gateway for Containers, or the Istio add-on for a service mesh.
- Storage: Azure Disk for ReadWriteOnce volumes (zonal unless ZRS), Azure Files for ReadWriteMany, Blob or NetApp Files for specialised needs.

**Operations**
- Auto-upgrade channels and planned maintenance windows control when Kubernetes and node images update.
- Azure Policy for Kubernetes, Defender for Containers, GitOps with Flux and Azure Backup are add-ons.
- AKS Automatic preconfigures these production defaults; AKS Standard leaves every choice to you.

### Container design considerations

- Store images in **Azure Container Registry (ACR)**; use managed identity and role-based access rather than embedding registry credentials.
- Keep images small, versioned and scanned; deploy immutable image versions rather than relying on mutable `latest` tags.
- Externalise configuration and secrets. Do not bake credentials into an image.
- Design containers to be replaceable. Persist required data outside the container's writable layer.
- Define CPU/memory requests and limits where the platform supports them; monitor throttling, restarts and saturation.
- Use a platform-native scale rule that reflects the workload: HTTP concurrency, queue length, event count or CPU/memory.
- Understand cold-start and scale-to-zero implications for latency-sensitive services.

See [Container Apps overview](https://learn.microsoft.com/azure/container-apps/overview), [AKS overview](https://learn.microsoft.com/azure/aks/what-is-aks) and [ACI overview](https://learn.microsoft.com/azure/container-instances/container-instances-overview).

### Azure Container Apps Jobs

Use Container Apps Jobs for containerised work that starts, runs to completion and stops. A regular Container App is designed for a continuously running service, API or background worker.

| Job type | Trigger | Example |
|---|---|---|
| **Manual** | Started on demand through portal, CLI or API | One-off data conversion or administrative task |
| **Schedule** | Cron expression | Nightly report generation or periodic cleanup |
| **Event** | Event scaler such as a queue/message source | Start a container execution to process a queued message or batch |

Configuration to recognise:
- **Replica timeout:** maximum time a replica can run.
- **Replica retry limit:** retries after a failed replica.
- **Parallelism:** number of replicas in each execution.
- **Completions:** number of successful replicas required for an execution.
- **Polling interval / scale rule:** how often an event trigger is checked and how job executions scale.

Scheduled job cron expressions are evaluated in UTC. Event-driven jobs use KEDA scalers. A job execution is finite; a continuously running message consumer is normally a Container App with an event-based scale rule. Dapr isn't supported for Container Apps Jobs.

Learn more: [Container Apps Jobs](https://learn.microsoft.com/azure/container-apps/jobs).

## Serverless compute: Azure Functions

Azure Functions runs code in response to triggers such as HTTP requests, timers, queues, Event Hubs and storage events. It suits event-driven tasks, lightweight APIs, automation and background processing where the application should scale with events rather than run on permanently provisioned servers.

### Durable Functions: stateful orchestration

Durable Functions extends Azure Functions with durable workflow state. Use it when a process runs across multiple steps, waits for external events, needs timers/retries, or must resume after an interruption.

Main function types:

| Type | Responsibility |
|---|---|
| **Orchestrator** | Defines workflow order, branching, parallel work, retries and waiting for external events |
| **Activity** | Performs an individual unit of work, such as calling an API or writing to a database |
| **Entity** | Maintains small pieces of durable state with controlled operations |

Common orchestration patterns:
- **Function chaining:** run activities in sequence.
- **Fan-out/fan-in:** start multiple activities in parallel and wait for all results.
- **Async HTTP API:** accept a request, return a status URL and let the workflow continue in the background.
- **Human interaction:** wait for an external event or approval, optionally with a durable timeout.
- **Monitor:** use durable timers to check a condition periodically.

Important behaviour:
- Orchestrator code must be **deterministic**. The runtime replays orchestrator code to rebuild state; avoid direct calls to current time, random values, network APIs or other non-deterministic operations inside the orchestrator. Put those operations in activity functions.
- Activity execution is at least once. An activity can run again if the host fails after the activity completed but before its result was recorded. Make side effects idempotent.
- Durable state is persisted by the runtime using a configured storage provider. Consider storage cost, retention/cleanup and orchestration history growth.
- Use an external event to resume a waiting orchestration; don't keep a function process alive while waiting.

**Durable Functions vs Logic Apps:** Durable Functions is code-first orchestration for developer-controlled workflows. Logic Apps is a visual workflow/integration platform with a broad connector ecosystem and low-code authoring. Choose based on developer control, connector needs and operational model.

Learn more: [Durable Functions overview](https://learn.microsoft.com/azure/azure-functions/durable/durable-functions-overview) · [Orchestrator, activity and entity types](https://learn.microsoft.com/azure/azure-functions/durable/durable-functions-types-features-overview).

### Choose a hosting plan

The plans are compared in [17 – Azure Functions hosting plans](17-service-tier-comparisons.md#azure-functions-hosting-plans), with timeouts, instance limits, networking and slots. Choosing:

- New event-driven app with no special needs → **Flex Consumption**.
- Windows, a custom container on the Functions platform, or always-warm instances → **Premium**.
- Spare capacity on an existing App Service plan, or predictable flat cost → **Dedicated**, with Always On.
- Functions packaged as containers alongside other microservices → **Container Apps**.
- **Consumption** is legacy: keep existing Windows apps there, start nothing new on it.

**Flex Consumption constraints worth remembering:** it is Linux-only and supports code deployments, not custom containers. If the workload requires Windows or a custom container, consider Premium/Dedicated (for supported container scenarios) or Azure Container Apps. Flex Consumption has a default function execution timeout of 30 minutes and no enforced maximum execution timeout, subject to platform grace periods. However, an HTTP-triggered invocation still cannot return a response after the **230-second HTTP front-end limit**; use an asynchronous pattern (return status/location and process in the background) for longer work. The legacy Linux Consumption hosting option is scheduled to retire on 30 September 2028; Windows Consumption is a separate legacy option and is not currently included in that retirement notice.

[Functions hosting and timeout limits](https://learn.microsoft.com/azure/azure-functions/functions-scale) · [Flex Consumption](https://learn.microsoft.com/azure/azure-functions/flex-consumption-plan).

Functions are not ideal for every long-running or stateful process. Use Durable Functions for orchestrated stateful workflows, or a continuously running/container-based compute platform when the workload needs persistent execution or more runtime control. Check trigger-specific limits and execution timeout behaviour.

See [Functions hosting options](https://learn.microsoft.com/azure/azure-functions/functions-scale) and [event-driven scaling](https://learn.microsoft.com/azure/azure-functions/event-driven-scaling).

## Batch processing: Azure Batch

Azure Batch is a managed service for running large-scale parallel and high-performance batch workloads on pools of compute nodes. It manages job scheduling and task execution; the application supplies the work and the compute configuration.

Core concepts:

- **Account:** namespace and endpoint for Batch resources.
- **Pool:** collection of compute nodes with a selected VM size, OS image and configuration.
- **Job:** logical collection of tasks, optionally associated with a pool.
- **Task:** unit of work executed on a node; tasks can run in parallel and can have dependencies.
- **Node:** VM allocated to execute tasks.

Choose Batch when work can be split into many independent or coordinated tasks: rendering, simulations, parameter sweeps, media processing, financial risk calculations or large-scale data transformation.

Design considerations:
- Select pool size and VM family based on task CPU, memory, storage and network profile.
- Use autoscale formulas or pool resizing to match demand; avoid paying for idle nodes.
- Use Spot VMs for interruptible tasks with checkpointing/retry, and regular VMs for tasks that cannot tolerate eviction.
- Make tasks retryable and idempotent. Write checkpoints and outputs to durable storage, not only to the node's temporary disk.
- Stage input and output efficiently; avoid making every task download the same large dataset independently.
- Consider task duration, startup time, queue latency and parallelism when choosing node count.

Batch details that appear in questions:
- **Pool allocation mode:** *Batch service* (default; nodes run in Microsoft-managed subscriptions) or *user subscription* (nodes are created in your subscription, so your reservations, policies and VNet rules apply; needs a Key Vault).
- **Start task** prepares each node as it joins. **Application packages** deploy versioned binaries to nodes.
- **Multi-instance tasks** run MPI workloads across several nodes. **Task dependencies** order tasks within a job. A **job schedule** creates recurring jobs.
- Autoscale is a formula evaluated on an interval (minimum five minutes), usually driven by pending tasks.
- Pools can join a VNet to reach licence servers or private storage.

Batch is not the same as Azure Data Factory. Batch provides compute and task scheduling for custom batch applications; Data Factory orchestrates data movement and transformation pipelines across services. They can be used together: Data Factory can orchestrate a pipeline that submits work to Batch.

See [Azure Batch overview](https://learn.microsoft.com/azure/batch/batch-technical-overview).

## Azure CycleCloud for HPC clusters

Azure CycleCloud is an orchestration and management tool for building and autoscaling high-performance computing (HPC) clusters on Azure. It works with schedulers such as Slurm, PBS Pro, LSF, Grid Engine and HTCondor.

Use CycleCloud when an organisation already has an HPC scheduler or cluster model and needs Azure compute nodes to scale with queued jobs.

CycleCloud:
- Deploys and manages cluster infrastructure, VM/scale-set compute nodes and supporting resources.
- Uses scheduler queues and autoscaling plugins to add or remove compute capacity based on workload demand.
- Supports cluster templates and customisation for different HPC environments.
- Integrates with Azure monitoring and cost-management tools.

**Important distinction:** CycleCloud is not itself a job scheduler. Slurm/PBS/LSF or another scheduler decides which jobs run; CycleCloud provisions and scales the compute resources that the scheduler uses.

| Requirement | Better fit |
|---|---|
| HPC cluster with scheduler, queues and autoscaling nodes | Azure CycleCloud |
| Large set of independent batch tasks without managing an HPC scheduler | Azure Batch |
| Containerised finite tasks triggered by a schedule or event | Azure Container Apps Jobs |
| Kubernetes-native batch workloads and custom orchestration | AKS, when Kubernetes control is required |

Learn more: [Azure CycleCloud overview](https://learn.microsoft.com/azure/cyclecloud/overview).

## Compute selection: quick comparison

| Scenario clue | Prefer | Avoid assuming |
|---|---|---|
| Needs administrator access to OS or legacy software | VM | App Service can provide arbitrary OS access |
| Standard web app/API, managed runtime | App Service | A VM is required for every web application |
| One/few containers, no orchestration | ACI | ACI is a Kubernetes replacement |
| Microservices with managed scaling and ingress | Container Apps | AKS is mandatory for microservices |
| Kubernetes APIs, operators or advanced cluster control | AKS | Managed control plane means no cluster operations |
| Event-triggered code with variable demand | Functions Flex Consumption | Legacy Consumption is the default for new apps |
| Functions need warm instances or advanced hosting | Functions Premium | All Functions plans have identical cold-start/networking behaviour |
| Massive parallel custom compute jobs | Azure Batch | Data Factory is a general-purpose compute-node scheduler |
| Cheap, interruptible compute | Spot VMs / Spot nodes where supported | Spot capacity is guaranteed |
| Physical host isolation or host-level licensing requirement | Dedicated Host | Dedicated Host is simply a larger VM size |

## Exam decision sequence

1. **Does the workload require OS-level control?** If yes, start with VMs. If no, prefer a managed platform where possible.
2. **Is it a web app/API?** Consider App Service before building and operating a VM fleet.
3. **Is it packaged as containers?** Decide whether simple execution (ACI), managed container applications (Container Apps) or Kubernetes control (AKS) is actually required.
4. **Is execution event-driven and short-lived?** Consider Functions; choose the hosting plan based on cold start, networking, scaling and container requirements.
5. **Is it a large set of parallel tasks?** Consider Azure Batch, not a hand-built VM scheduler.
6. **Can the work tolerate interruption?** Consider Spot to reduce cost, but design checkpointing and retries.
7. **What is the operational burden?** Prefer the service that meets requirements with the least unnecessary infrastructure management.

## Common exam traps

- **Container does not mean AKS.** Container Apps and ACI run containers without asking you to operate a Kubernetes cluster.
- **AKS is not fully managed Kubernetes operations.** Azure manages the control plane; the customer still designs and operates cluster workloads and configuration.
- **Functions plan choice matters.** Flex Consumption, Premium, Dedicated and legacy Consumption have different networking, scaling, container and billing characteristics.
- **App Service plan capacity is shared.** Apps in the same plan compete for the plan's resources; separating plans gives isolation and independent scaling at additional cost.
- **Spot is interruptible.** Never choose it for a task that cannot be evicted unless the application can checkpoint, retry or otherwise recover.
- **Batch is for compute jobs.** Data Factory orchestrates data pipelines; Batch provisions and schedules compute tasks.
- **A larger VM is not always the answer.** Identify CPU, memory, disk or network bottleneck before resizing.

## Microsoft Learn

- [Azure Virtual Machines overview](https://learn.microsoft.com/azure/virtual-machines/overview)
- [VM sizes](https://learn.microsoft.com/azure/virtual-machines/sizes/overview)
- [Azure App Service overview](https://learn.microsoft.com/azure/app-service/overview)
- [Azure Container Instances overview](https://learn.microsoft.com/azure/container-instances/container-instances-overview)
- [Azure Container Apps overview](https://learn.microsoft.com/azure/container-apps/overview)
- [Azure Kubernetes Service overview](https://learn.microsoft.com/azure/aks/what-is-aks)
- [Azure Functions hosting options](https://learn.microsoft.com/azure/azure-functions/functions-scale)
- [Azure Batch technical overview](https://learn.microsoft.com/azure/batch/batch-technical-overview)
