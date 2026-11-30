# Microsoft Certified: Azure Solutions Architect Expert (AZ-305) Notes

[![Microsoft Certified](https://img.shields.io/badge/Microsoft-Azure%20Solutions%20Architect-0078D4?logo=microsoft)](https://learn.microsoft.com/credentials/certifications/azure-solutions-architect/)

I put these notes together while preparing for AZ-305. I'm sharing them in case they're useful to anyone else studying for the exam.

They focus on Azure architecture decisions, service choices and trade-offs. The notes cover why a service may fit a requirement, what could rule it out, and which configuration details, limits or dependencies matter when comparing design options. They are personal revision notes, not a complete guide to Azure or a guarantee of what will appear in the exam.

## Before you start

The notes are aligned to the AZ-305 skills measured as of 17 April 2026. Microsoft can change the exam objectives, service capabilities and limits, so check the [official AZ-305 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-305) before preparing for a later exam date.

## Exam domains

| Domain | Weight | Notes |
|---|---:|---|
| Design identity, governance and monitoring solutions | 25–30% | [02 – Identity and access](notes/02-identity-and-access-design.md), [03 – Governance and compliance](notes/03-governance-and-compliance-design.md), [04 – Logging and monitoring](notes/04-logging-and-monitoring-design.md) |
| Design data storage solutions | 20–25% | [05 – Relational data](notes/05-relational-data-design.md), [06 – Semi-structured and unstructured data](notes/06-semi-structured-and-unstructured-data.md), [07 – Data integration and analytics](notes/07-data-integration-and-analytics.md) |
| Design business continuity solutions | 15–20% | [08 – Backup and disaster recovery](notes/08-backup-and-disaster-recovery-design.md), [09 – High availability](notes/09-high-availability-design.md) |
| Design infrastructure solutions | 30–35% | [10 – Compute](notes/10-compute-design.md), [11 – Application architecture](notes/11-application-architecture-design.md), [12 – Deployment and configuration](notes/12-application-deployment-and-configuration.md), [13 – Migration](notes/13-migration-design.md), [14 – Network architecture](notes/14-network-architecture-design.md) |

For the detailed skills checklist and links to the relevant notes, see the [exam domains overview](exam_domains_overview.md).

## How the notes are organised

The notes are grouped by subject rather than following the exam domains in order.

### Architecture foundations

- [01 – Architecture design foundations](notes/01-architecture-design-foundations.md)

### Identity, governance and monitoring

- [02 – Identity and access design](notes/02-identity-and-access-design.md)
- [03 – Governance and compliance design](notes/03-governance-and-compliance-design.md)
- [04 – Logging and monitoring design](notes/04-logging-and-monitoring-design.md)

### Data storage and analytics

- [05 – Relational data design](notes/05-relational-data-design.md)
- [06 – Semi-structured and unstructured data](notes/06-semi-structured-and-unstructured-data.md)
- [07 – Data integration and analytics design](notes/07-data-integration-and-analytics.md)

### Business continuity

- [08 – Backup and disaster recovery design](notes/08-backup-and-disaster-recovery-design.md)
- [09 – High availability design](notes/09-high-availability-design.md)

### Infrastructure

- [10 – Compute design](notes/10-compute-design.md)
- [11 – Application architecture design](notes/11-application-architecture-design.md)
- [12 – Application deployment and configuration](notes/12-application-deployment-and-configuration.md)
- [13 – Migration design](notes/13-migration-design.md)
- [14 – Network architecture design](notes/14-network-architecture-design.md)

### Revision

- [15 – Decision trees](notes/15-decision-trees.md)
- [16 – Exam patterns](notes/16-exam-patterns.md)
- [17 – Service tiers and capacity choices](notes/17-service-tier-comparisons.md)

## How I used the notes

My revision approach was to understand the design requirement first, then work through the service choices and the details that could change the answer.

When revising a topic, I found it useful to:

1. Understand the requirement and constraints in the scenario.
2. Compare the Azure services that could meet the requirement.
3. Check the relevant features, prerequisites, tiers and limitations.
4. Practise questions and review why an option was right or wrong.
5. Verify details against Microsoft Learn, particularly where service capabilities or limits can change.

The domain notes explain the design choices and trade-offs. Notes 15 and 16 are revision aids for spotting the requirement or constraint that changes the answer. Note 17 brings the tier, SKU and capacity comparisons together, rather than repeating the same tables throughout the repository.

These notes focus on architecture choices and trade-offs, including configuration requirements, prerequisites, service tiers, limits and operational responsibilities. They are not step-by-step deployment instructions.

## Sources and keeping the notes current

The [Microsoft AZ-305 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-305) defines the exam scope. Microsoft Learn service documentation is the reference for current Azure behaviour and capabilities; links are included alongside relevant topics.

Azure changes frequently. Before relying on a specific feature or limit, check its current regional availability, SKU requirements, preview status and retirement date in Microsoft Learn.

## Use of AI tools

AI tools helped me organise and review parts of these notes. I have checked and edited the material, but you should still verify important details against the current Microsoft documentation.

## Sharing and reuse

You are welcome to read these notes for personal study and share a link to this repository. The content is my own study material. Please contact me before reproducing, modifying or redistributing the material elsewhere.

## Disclaimer

These are personal study notes. They are not affiliated with or endorsed by Microsoft or any practice exam provider. They do not contain real exam questions, exam dumps or confidential exam content.

Microsoft Azure services and product names are trademarks of Microsoft Corporation.
