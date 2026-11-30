# Architecture Design Foundations

Business Requirements • Well-Architected Framework • Design Principles • Reliability • Security • Cost Optimisation • Operational Excellence

Start with the business requirements. The same Azure service may suit one workload and be a poor fit for another because its availability, security, performance, cost or operational needs differ.

This note covers design principles that apply across the AZ-305 domains. Later notes look at the service choices in more detail.

---

## Start with the workload requirements

Separate requirements into two groups:

| Requirement type | Examples | Design impact |
|---|---|---|
| Functional | Workload processes orders, exposes an API, stores customer records | Determines capabilities and service choices |
| Non-functional | Availability, latency, throughput, recovery, security, compliance, cost | Determines architecture, configuration and service tier |

Clarify the measurable targets before selecting services:

- **Availability:** required uptime and acceptable service interruption.
- **RTO (Recovery Time Objective):** maximum acceptable time to restore service after an outage.
- **RPO (Recovery Point Objective):** maximum acceptable amount of data loss, expressed as time.
- **Performance:** expected throughput, latency, concurrency and growth.
- **Security and compliance:** identity boundaries, data classification, residency, encryption and audit requirements.
- **Cost:** budget, predictable baseline, variable demand and acceptable operational effort.

The aim is to meet the business target, not to maximise every technical measure. Multi-region active-active, for example, can improve resilience, but it also adds cost, data-consistency challenges and operational overhead.

## Azure Well-Architected Framework

The Well-Architected Framework (WAF) provides five pillars for assessing workload quality. Consider them together. An improvement in one pillar can create a trade-off in another.

[Microsoft Learn – Well-Architected Framework pillars](https://learn.microsoft.com/azure/well-architected/pillars)

| Pillar | Main concern | Design questions |
|---|---|---|
| **Reliability** | Availability, resilience and recovery | What can fail? What is the required RTO/RPO? Is the design resilient to instance, zone or regional failure? |
| **Security** | Confidentiality, integrity and availability | How is identity verified? How is access limited? How are data, secrets and network paths protected? |
| **Cost Optimization** | Business value for the spend | Is capacity over-provisioned? Can managed services, autoscaling or commitment discounts reduce cost? |
| **Operational Excellence** | Safe operation and continuous improvement | Can the workload be deployed, monitored, diagnosed and recovered consistently? |
| **Performance Efficiency** | Meeting demand efficiently | Where are the bottlenecks? Can the workload scale out? Have realistic load patterns been tested? |

Use the [Azure Well-Architected Review](https://learn.microsoft.com/assessments/) to assess a workload and identify improvement areas. It is an assessment aid, not a substitute for workload-specific requirements or design decisions.

### Common trade-offs

| Tension | Typical trade-off |
|---|---|
| Higher availability vs cost | More instances, zones or regions improve resilience but increase cost and complexity. |
| Stronger security vs usability | More restrictive access and network controls reduce exposure but can add operational friction. |
| Performance vs cost | Larger compute, premium storage and caching can reduce latency but may be expensive when underused. |
| Consistency vs availability | Distributed data designs may need to trade immediate consistency for availability or lower latency. |
| Managed service vs control | PaaS reduces platform operations, while IaaS offers more control over the operating system and runtime. |

### Composite SLO estimate: understand the dependency chain

When an application requires several components to be available at the same time, the critical path and its dependencies constrain the workload SLO. The arithmetic below is a simplified way to reason about dependencies. It is not a contractual, combined Azure SLA.

- **Serial dependencies (all must work):** a simple model multiplies component availabilities. Example: 99.9% × 99.9% = 99.8001% for two independent mandatory components.
- **Redundant independent paths (either can serve):** combine availability as `1 - (1 - A1) × (1 - A2)`. Two 99.9% paths give 99.9999%, assuming independent failures, effective failover and no shared failure point.
- **Do not use a multiplied service SLA as a promised workload SLA.** Microsoft cautions that service SLAs have different scopes, preconditions and exclusions, and independence assumptions are often unrealistic. Define and measure a workload SLO using critical user flows and failure-mode analysis.

List the mandatory dependencies and check whether the redundant paths are genuinely independent. A highly available database, for example, will not protect an application that still runs on one instance or relies on a shared DNS or network component. See [Microsoft guidance on composite reliability targets](https://learn.microsoft.com/azure/well-architected/reliability/metrics) and [how to read service SLAs](https://learn.microsoft.com/azure/reliability/concept-service-level-agreements).

## Azure application design principles

These principles help make workloads resilient and easier to change. Apply them in a way that fits the workload; not every solution needs to implement them in exactly the same way.

[Microsoft Learn – Design principles for Azure applications](https://learn.microsoft.com/azure/architecture/guide/design-principles/)

- **Design for failure:** instances, networks and dependencies can fail. Use health checks, retries with backoff, timeouts, circuit breakers and graceful degradation where appropriate.
- **Remove single points of failure:** use redundancy at the layer that matches the required failure boundary. Multiple instances in one zone do not protect against zone failure.
- **Prefer scale-out where practical:** stateless services are easier to add or remove instances for. Avoid relying on local instance state or sticky sessions unless required.
- **Decouple components:** queues and events reduce synchronous dependencies and allow producers and consumers to scale independently. Account for eventual consistency and message duplication.
- **Partition around limits:** partition data and workload where service limits, throughput or contention require it. Choose partition keys carefully to avoid hot partitions.
- **Design for operations:** include telemetry, health signals, deployment automation and recovery procedures from the start.
- **Use managed services when they fit:** PaaS and serverless can reduce patching and infrastructure management, but check runtime, networking, scaling and platform constraints.
- **Design for change:** use clear service boundaries, versioned APIs and configuration outside application code so components can evolve independently.

## Cloud Adoption Framework

**CAF (Cloud Adoption Framework):** Organisation-level guidance for planning, adopting, governing and managing cloud adoption. It covers the overall cloud journey, organisational readiness, landing zones and governance.

**WAF (Well-Architected Framework):** Workload-level guidance for designing, reviewing and improving the quality of an individual workload.

[Microsoft Learn – Cloud Adoption Framework overview](https://learn.microsoft.com/azure/cloud-adoption-framework/overview)

| CAF methodology | Main question / outcome |
|---|---|
| **Strategy** | Why adopt Azure, and what business outcomes should it deliver? |
| **Plan** | What people, skills, workload inventory and plans are required? |
| **Ready** | How should the Azure landing zone and platform foundation be prepared? |
| **Adopt** | How will workloads be migrated, modernised or built cloud-native? |
| **Govern** | How will risks, policies, cost and compliance be controlled? |
| **Secure** | How will identities, workloads, data and infrastructure be protected? |
| **Manage** | How will workloads be operated, monitored and improved? |

CAF is an ongoing process. Governance, security and management continue after workloads have been adopted; they are not activities that finish at migration.

An **Azure landing zone** is the target environment for hosting workloads. It provides a governed foundation for identity, connectivity, management, security and platform services. Workload teams deploy into this foundation rather than designing every platform control independently.

[Microsoft Learn – Azure landing zones](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/)

## Turning a scenario into an architecture decision

When comparing designs, work through the requirements in this order:

```text
Business outcome
      ↓
Functional and non-functional requirements
      ↓
Constraints (existing systems, skills, compliance, budget, region)
      ↓
Failure boundaries and integration needs
      ↓
Azure service / architecture pattern
      ↓
Configuration, resilience and security choices
      ↓
Cost and operational trade-offs
```

A single keyword is not enough to choose a service. "High availability", for example, does not automatically mean multi-region. Establish which failure the design must survive and the recovery target first.

### Design review questions

- What is the business impact if this component is unavailable?
- Which failures must the design tolerate: process, VM, zone, region, dependency or operator error?
- Does the design meet the stated RTO and RPO, and has the recovery path been tested?
- Are identity, data and network boundaries explicit?
- Can each component scale independently where needed?
- What happens when a downstream dependency is slow or unavailable?
- Can the team deploy, observe, troubleshoot and operate the design with its available skills?
- Are the ongoing cost and complexity justified by the requirement?

These foundations apply across the exam. Detailed service choices are covered in the relevant domain notes rather than repeated here.
