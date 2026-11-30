# AZ-305 Exam Domains Overview

---

This file is the exam-scope checklist for the AZ-305 notes repository. It follows the **Microsoft AZ-305 skills measured as of 17 April 2026**. Use the official Microsoft study guide as the source of truth because Microsoft can update the exam outline.

Official source: [Study guide for Exam AZ-305](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305)

## Skills at a glance

| Exam domain | Weighting | Main notes |
|---|---:|---|
| Design identity, governance, and monitoring solutions | 25–30% | [02 – Identity and access](notes/02-identity-and-access-design.md), [03 – Governance and compliance](notes/03-governance-and-compliance-design.md), [04 – Logging and monitoring](notes/04-logging-and-monitoring-design.md) |
| Design data storage solutions | 20–25% | [05 – Relational data](notes/05-relational-data-design.md), [06 – Semi-structured and unstructured data](notes/06-semi-structured-and-unstructured-data.md), [07 – Data integration and analytics](notes/07-data-integration-and-analytics.md) |
| Design business continuity solutions | 15–20% | [08 – Backup and disaster recovery](notes/08-backup-and-disaster-recovery-design.md), [09 – High availability](notes/09-high-availability-design.md) |
| Design infrastructure solutions | 30–35% | [10 – Compute](notes/10-compute-design.md), [11 – Application architecture](notes/11-application-architecture-design.md), [12 – Deployment and configuration](notes/12-application-deployment-and-configuration.md), [13 – Migration](notes/13-migration-design.md), [14 – Network architecture](notes/14-network-architecture-design.md) |

## 1. Design identity, governance, and monitoring solutions (25–30%)

### Design solutions for logging and monitoring

- [ ] Recommend a logging solution.
- [ ] Recommend a solution for routing logs.
- [ ] Recommend a monitoring solution.

**Study notes:** [04 – Logging and monitoring design](notes/04-logging-and-monitoring-design.md)

### Design authentication and authorization solutions

- [ ] Recommend an authentication solution.
- [ ] Recommend an identity management solution.
- [ ] Recommend a solution for authorizing access to Azure resources.
- [ ] Recommend a solution for authorizing access to on-premises resources.
- [ ] Recommend a solution to manage secrets, certificates, and keys.

**Study notes:** [02 – Identity and access design](notes/02-identity-and-access-design.md)

### Design governance

- [ ] Recommend a structure for management groups, subscriptions, and resource groups, and a strategy for resource tagging.
- [ ] Recommend a solution for managing compliance.
- [ ] Recommend a solution for identity governance.

**Study notes:** [03 – Governance and compliance design](notes/03-governance-and-compliance-design.md), which also covers Azure Lighthouse, Resource Graph, Azure Arc and Update Manager.

## 2. Design data storage solutions (20–25%)

### Design data storage solutions for relational data

- [ ] Recommend a solution for storing relational data.
- [ ] Recommend a database service tier and compute tier.
- [ ] Recommend a solution for database scalability.
- [ ] Recommend a solution for data protection.

**Study notes:** [05 – Relational data design](notes/05-relational-data-design.md)

### Design data storage solutions for semi-structured and unstructured data

- [ ] Recommend a solution for storing semi-structured data.
- [ ] Recommend a solution for storing unstructured data.
- [ ] Recommend a data storage solution to balance features, performance, and costs.
- [ ] Recommend a data solution for protection and durability.

**Study notes:** [06 – Semi-structured and unstructured data](notes/06-semi-structured-and-unstructured-data.md)

### Design data integration

- [ ] Recommend a solution for data integration.
- [ ] Recommend a solution for data analysis.

**Study notes:** [07 – Data integration and analytics design](notes/07-data-integration-and-analytics.md)

## 3. Design business continuity solutions (15–20%)

### Design solutions for backup and disaster recovery

- [ ] Recommend a recovery solution for Azure and hybrid workloads that meets recovery objectives.
- [ ] Recommend a backup and recovery solution for compute.
- [ ] Recommend a backup and recovery solution for databases.
- [ ] Recommend a backup and recovery solution for unstructured data.

**Study notes:** [08 – Backup and disaster recovery design](notes/08-backup-and-disaster-recovery-design.md)

### Design for high availability

- [ ] Recommend a high availability solution for compute.
- [ ] Recommend a high availability solution for relational data.
- [ ] Recommend a high availability solution for semi-structured and unstructured data.

**Study notes:** [09 – High availability design](notes/09-high-availability-design.md)

## 4. Design infrastructure solutions (30–35%)

### Design compute solutions

- [ ] Specify components of a compute solution based on workload requirements.
- [ ] Recommend a virtual machine-based solution.
- [ ] Recommend a container-based solution.
- [ ] Recommend a serverless-based solution.
- [ ] Recommend a compute solution for batch processing.

**Study notes:** [10 – Compute design](notes/10-compute-design.md)

### Design an application architecture

- [ ] Recommend a messaging architecture.
- [ ] Recommend an event-driven architecture.
- [ ] Recommend a solution for API integration.
- [ ] Recommend a caching solution for applications.
- [ ] Recommend an application configuration management solution.
- [ ] Recommend an automated deployment solution for applications.

**Study notes:** [11 – Application architecture](notes/11-application-architecture-design.md), [12 – Application deployment and configuration](notes/12-application-deployment-and-configuration.md)

### Design migrations

- [ ] Evaluate a migration solution that leverages the Microsoft Cloud Adoption Framework for Azure.
- [ ] Evaluate on-premises servers, data, and applications for migration.
- [ ] Recommend a solution for migrating workloads to infrastructure as a service (IaaS) and platform as a service (PaaS).
- [ ] Recommend a solution for migrating databases.
- [ ] Recommend a solution for migrating unstructured data.

**Study notes:** [13 – Migration design](notes/13-migration-design.md). [01 – Architecture design foundations](notes/01-architecture-design-foundations.md) provides supporting CAF context.

### Design network solutions

- [ ] Recommend a connectivity solution that connects Azure resources to the internet.
- [ ] Recommend a connectivity solution that connects Azure resources to on-premises networks.
- [ ] Recommend a solution to optimize network performance.
- [ ] Recommend a solution to optimize network security.
- [ ] Recommend a load-balancing and routing solution.

**Study notes:** [14 – Network architecture design](notes/14-network-architecture-design.md)

## Supporting revision notes

These notes support revision across the four domains; they are not separate exam domains:

- [01 – Architecture design foundations](notes/01-architecture-design-foundations.md): Well-Architected Framework, Cloud Adoption Framework and requirement-led design.
- [15 – Decision trees](notes/15-decision-trees.md): quick service-selection paths across the domains.
- [16 – Exam patterns](notes/16-exam-patterns.md): scenario-reading approach, service discriminators and common traps.
- [17 – Service tiers and capacity choices](notes/17-service-tier-comparisons.md): consolidated comparison of high-value service tiers, SKUs and capacity models.

## Candidate checklist

Use the checkboxes above to track your own revision. A checked item means you have reviewed the topic and can explain the relevant architecture choices; it does not imply that Microsoft has published a more detailed weighting for that sub-skill.

Microsoft notes that the bullets under each skill are illustrative and that related topics may also appear on the exam. Most questions cover generally available features, although commonly used preview features may also be tested. Recheck the official study guide before your exam.
