# Governance and Compliance Design

Management Groups • Subscriptions • Azure Policy • RBAC • Resource Locks • Tags • Governance Baselines • Compliance

Azure governance is mainly about applying consistent controls across the resource hierarchy without making every workload team manage those controls independently.

---

## Start with the governance boundary

| Scope | Use it for | Design point |
|---|---|---|
| Microsoft Entra tenant | Identity boundary and directory | A management group hierarchy belongs to one tenant. |
| Management group | Governance across multiple subscriptions | Policies and Azure role assignments can inherit down the hierarchy. |
| Subscription | Workload, billing, quota and administrative boundary | Separate subscriptions when isolation, billing or limits justify it. |
| Resource group | Lifecycle and operational grouping | Resources in a group should generally share a lifecycle. |
| Resource | Individual service configuration | Use the narrowest scope that meets the requirement. |

### Management groups

Use management groups when the same governance rules must apply to multiple subscriptions.

- A tenant has one management group hierarchy and one root management group.
- A subscription has one parent management group at a time.
- Assign Azure Policy initiatives and Azure RBAC roles at the appropriate management group to establish inherited controls.
- Organise groups around governance needs (for example, platform, production and sandbox), not every application or team.
- Keep root management group assignments to essential tenant-wide controls. A policy or role assignment there affects the whole hierarchy.

**Exam signal:** “Apply the same allowed regions or security baseline to every subscription” → management group plus Azure Policy.

Microsoft documents a maximum of six management-group levels below the root (subscription level excluded) and up to 10,000 management groups in a directory. Avoid unnecessarily deep hierarchies.

Details that questions use:
- All subscriptions in a tenant sit under the root management group. A Global Administrator must **elevate access** to get User Access Administrator at root scope before managing it.
- New subscriptions land in the root management group unless a different default is configured.
- Moving a subscription to another management group needs write permission on the subscription and on both management groups. Inherited policy and role assignments change immediately.
- Moving a subscription to another **tenant** drops its role assignments, managed identities' access and Key Vault access policies; they must be recreated.
- A subscription holds up to 980 resource groups.

[Management groups](https://learn.microsoft.com/azure/governance/management-groups/overview)

### Subscription and resource-group boundaries

Choose separate subscriptions when you need a meaningful boundary for:

- Billing and cost accountability.
- Administrative delegation and policy differences.
- Quotas, service limits or regional deployment constraints.
- Environment or workload isolation (for example, production versus non-production).

A resource group is not a hard security or billing boundary. It is primarily a management and lifecycle scope. Deleting a resource group deletes the resources it contains, so avoid grouping resources with unrelated lifecycles.

## Azure Policy: enforce the resource rules

Azure Policy evaluates resource configurations against business rules. It can audit existing resources and control or remediate deployments, depending on the policy effect.

| Requirement | Typical policy effect | Behaviour |
|---|---|---|
| Detect non-compliant resources | `Audit` | Records non-compliance; does not block deployment. |
| Prevent a prohibited configuration | `Deny` | Rejects a create or update that violates the rule. |
| Add or replace a property | `Modify` | Changes supported resource properties during create/update or remediation. |
| Deploy a related configuration | `DeployIfNotExists` | Deploys a related resource/configuration when the condition is met; remediation may be needed for existing resources. |
| Audit a related configuration | `AuditIfNotExists` | Reports whether a related resource/configuration exists. |
| Disable evaluation | `Disabled` | Policy does not evaluate resources. |

An **initiative** (policy set) groups policy definitions to represent a broader objective, such as a security baseline or regulatory standard. Assign the initiative at a suitable scope and parameterise it for the environment.

Important design points:

- Policy assignments inherit to child scopes. Exclusions should be deliberate and documented.
- A policy definition describes the rule; an assignment applies it to a scope. An initiative groups definitions; an initiative assignment applies the set.
- Compliance is evaluated over time, not synchronously with every change. The triggers are listed below.
- `Deny` prevents a non-compliant request; it does not automatically repair existing resources.
- `Modify` and `DeployIfNotExists` may require a managed identity and appropriate role permissions for remediation.
- Use `Audit` first when introducing a policy to understand impact before moving to enforcement.
- Policy exemptions are preferable to broad exclusions when a specific workload has an approved exception; record the reason and expiry where applicable.

More on effects and evaluation:

| Effect | Use |
|---|---|
| `Append` | Add fields to a request, for example an IP rule. `Modify` is preferred for tags. |
| `DenyAction` | Block a specific action, currently delete, on matching resources. Stronger than a lock for "nobody may delete this type". |
| `Manual` | Record compliance by attestation where nothing can be evaluated automatically. |

- **Order:** `Disabled` is checked first, then `Append` and `Modify`, then `Deny`, then `Audit`. After the resource provider succeeds, `AuditIfNotExists` and `DeployIfNotExists` run.
- **When evaluation happens:** on create or update of a resource, when a policy is assigned or changed (allow up to about 30 minutes), in the standard compliance scan roughly every 24 hours, and on demand.
- **Existing resources:** a new `Deny` only marks them non-compliant. `Modify` and `DeployIfNotExists` fix them only when you run a **remediation task**.
- **Identity:** a `Modify` or `DeployIfNotExists` assignment needs a managed identity (system- or user-assigned) with the roles listed in the definition. The portal grants them; with code you assign them yourself.
- **Exclusion versus exemption:** an excluded scope is not evaluated at all. An exemption keeps evaluation but waives the result, with a category (waiver or mitigated) and an optional expiry.
- **Machine configuration:** audits or enforces settings inside the guest OS on Azure VMs and Arc-enabled servers. Needs the machine configuration extension and a system-assigned identity on Azure VMs.

**Policy versus RBAC**

- Azure RBAC answers: *Who can perform an operation at this scope?*
- Azure Policy answers: *What resource configuration is allowed or required?*

A user may have permission to create a resource through RBAC, but Azure Policy can still deny the deployment because its configuration is not compliant. Neither replaces the other.

[Azure Policy overview](https://learn.microsoft.com/azure/governance/policy/overview) · [Policy effects](https://learn.microsoft.com/azure/governance/policy/concepts/effect-basics)

## Tags and resource organisation

Tags are name/value metadata applied to resources, resource groups and subscriptions. Common uses:

- Cost allocation: `CostCentre`, `Application`, `BusinessUnit`.
- Ownership: `Owner`, `Service`, `SupportTeam`.
- Operations: `Environment`, `Criticality`, `DataClassification`.
- Lifecycle: `ExpiryDate`, `ManagedBy`.

Tags help reporting and automation; they do not provide access control or create a security boundary.

**Tags do not automatically flow from a resource group to its resources.** Applying a tag to a resource group does not automatically copy it to its resources. Use Azure Policy (for example, `Modify`) to inherit or enforce tags, and remediate existing resources where required.

Limits: 50 tag name/value pairs per resource, resource group or subscription. Not every resource type supports tags. Cost Management has a separate **tag inheritance** setting that applies subscription and resource-group tags to usage records for cost reporting, without changing the resources.

Use a controlled taxonomy: standard names, allowed values where useful, ownership and a process for exceptions. Avoid putting secrets, personal data or other sensitive information in tags.

[Use tags to organise Azure resources](https://learn.microsoft.com/azure/azure-resource-manager/management/tag-resources)

## Cost allocation and budgets

Use **tags** to attribute resource costs to projects, applications, teams or cost centres. Use **Cost Management cost analysis** to group and report spend by those tags, subscriptions or resource groups.

Use **budgets** to set a spending threshold and trigger notifications/actions through configured alert integrations. A budget is a monitoring and alerting control; it does **not** stop resource deployment or automatically cap spending.

| Requirement | Use |
|---|---|
| Attribute spend across resources and subscriptions to a project | Standardised tags such as `Project`, `CostCentre` or `Application` |
| Notify owners when forecast/actual spend approaches a threshold | Cost Management budget with alert recipients/action group |
| Enforce a deployment or configuration rule | Azure Policy, not a budget |
| Separate billing/quotas/ownership boundary | Subscription, not just a tag |

For low administration, enforce required tags and allowed values with Azure Policy and remediate existing resources. A resource-group tag does not automatically flow to child resources without a policy or other automation.

Learn more: [Cost Management budgets](https://learn.microsoft.com/azure/cost-management-billing/costs/tutorial-acm-create-budgets) · [Cost analysis](https://learn.microsoft.com/azure/cost-management-billing/costs/quick-acm-cost-analysis).

## Resource locks

Locks protect against accidental deletion or modification; they do not replace RBAC or backups.

| Lock | Effect |
|---|---|
| `CanNotDelete` | Authorised users can read and modify the resource, but cannot delete it while the lock applies. |
| `ReadOnly` | Authorised users can read, but cannot modify or delete the resource. |

Locks applied at a subscription or resource-group scope are inherited by resources below that scope. A sufficiently privileged user with permission to manage locks can remove a lock, so locks are not a security boundary. Some operations that look like reads are writes underneath, so `ReadOnly` blocks more than expected.

Lock behaviour that surprises people:
- Locks act on the control plane only. A `CanNotDelete` lock on a storage account does not stop anyone deleting blobs.
- `ReadOnly` on a storage account blocks listing the account keys, because that is a POST operation.
- `ReadOnly` on a VM blocks start and stop. On an App Service plan it blocks scaling.
- `CanNotDelete` on a resource group can make Azure Backup and Site Recovery fail when they try to clean up restore points.
- Only Owner and User Access Administrator (or a custom role with the locks permission) can create or remove locks.

[Lock Azure resources](https://learn.microsoft.com/azure/azure-resource-manager/management/lock-resources)

## Compliance and identity governance

Translate a compliance requirement into technical controls, evidence and an operating process. No single Azure service proves that an organisation is compliant; compliance depends on scope, configuration, operational controls and evidence.

- **Azure Policy** – assess and enforce resource configuration against organisational standards.
- **Microsoft Defender for Cloud** – security posture management, recommendations and regulatory compliance views. Use it to identify security gaps; a compliance dashboard is not a certification.
- **Microsoft Purview** – data governance, discovery, classification and information protection capabilities across supported data estates. Use it when the requirement concerns understanding and governing data, not enforcing Azure resource deployment settings.
- **Microsoft Entra ID Governance** – govern identity lifecycle and access, including access reviews and entitlement management.
- **Privileged Identity Management (PIM)** – time-bound, eligible privileged access with activation controls and auditability. See [02 – Identity and Access Design](02-identity-and-access-design.md) for role and identity mechanics.

**Defender for Cloud in one view:**
- **Foundational CSPM (free):** secure score, recommendations and the Microsoft cloud security benchmark, across Azure, AWS, GCP and Arc-connected machines.
- **Defender CSPM (paid):** attack-path analysis, agentless scanning, governance rules and additional regulatory standards.
- **Workload protection plans (paid, per resource type):** Servers, Containers, Storage, Databases, App Service, Key Vault, Resource Manager, APIs.
- **Just-in-time VM access:** opens management ports on request for a limited time and source IP. Needs Defender for Servers Plan 2.
- Secure score rises as recommendations are remediated; it is a posture measure, not a compliance certificate.

For privileged access, prefer least privilege, eligible rather than permanently active assignments where appropriate, approval/MFA requirements for activation, and periodic access reviews. Access reviews help confirm that users still need access; they do not replace correct role design.

[Defender for Cloud regulatory compliance](https://learn.microsoft.com/azure/defender-for-cloud/regulatory-compliance-dashboard) · [Microsoft Entra ID Governance](https://learn.microsoft.com/entra/id-governance/identity-governance-overview)

## Microsoft Entra Entitlement Management

Use **Entitlement Management** when users need time-limited, governed access to a collection of resources, especially for projects, contractors and external partner organisations.

Core objects:

- **Catalog:** container for resources and access packages. Catalog ownership can be delegated.
- **Resource:** a group, Team, enterprise application or SharePoint site.
- **Access package:** bundles the resource roles a user needs for a task or project.
- **Assignment policy:** controls who can request or receive the package, approval stages, assignment duration and access reviews.
- **Connected organisation:** an external Entra tenant whose users can be allowed to request access.

Typical flow:

```text
Catalog
  └── Access package
        ├── Resources + roles
        └── Assignment policy
              ├── Who can request
              ├── Approval requirements
              ├── Expiration
              └── Access review
```

Use an access package when several resources must be granted together, access needs approval or expiry, or external users need a controlled request process. Use an **access review** when the requirement is to periodically attest whether existing access is still needed. Use **PIM** for just-in-time privileged role activation, not as a replacement for access packages.

A package assignment can expire automatically. A review can be configured to remove access when the reviewer rejects it or does not respond, subject to the review's settings and licensing.

Learn more: [Entitlement Management overview](https://learn.microsoft.com/entra/id-governance/entitlement-management-overview) · [Access packages](https://learn.microsoft.com/entra/id-governance/entitlement-management-access-package-create).

## Azure Lighthouse: delegated cross-tenant management

Azure Lighthouse lets a service provider or central IT team manage delegated Azure resources in another Microsoft Entra tenant from its own tenant.

Use it when:
- A managed service provider needs to operate resources across many customer tenants.
- An enterprise has separate Entra tenants but wants central Azure operations.
- Monitoring, policy, security and resource management need to be performed across delegated subscriptions.

The customer onboards a subscription or resource group by deploying a delegation definition (commonly through an ARM template or a Marketplace managed service offer). The delegation grants specified users or groups in the managing tenant Azure RBAC roles in the customer scope.

Important distinctions:
- The resources remain in the customer tenant and subscription; Lighthouse does not move or merge tenants.
- The provider uses its own identities. It does not need the customer's user credentials or to sign in as a customer user.
- Delegated access is limited to the roles and scopes granted during onboarding. Use Azure built-in roles; Owner and roles containing `DataActions` aren't supported. User Access Administrator is supported only for the limited purpose of assigning approved roles to managed identities.
- Lighthouse delegates Azure Resource Manager management operations. It does not automatically grant direct data-plane access to services such as Blob Storage or Key Vault secrets.
- Eligible authorizations can use Microsoft Entra PIM for just-in-time elevation of delegated roles. The user needs a permanent Reader-level authorization to access the portal experience; service principals can't activate eligible roles.
- Azure Lighthouse is for delegated Azure resource management. It is not the same as Microsoft 365 Lighthouse, B2B collaboration or cross-tenant synchronisation.

Onboarding facts:
- Whoever deploys the delegation in the customer tenant needs Owner on the subscription and must be a member account, not a guest.
- Delegation is per subscription or resource group. There is no management-group delegation; use Azure Policy to onboard subscriptions at scale.
- Only built-in roles can be delegated. Custom roles and classic administrator roles are not supported.
- Eligible (just-in-time) authorisations use Privileged Identity Management (PIM). The **managing tenant** needs a valid Microsoft Entra ID Governance or Entra ID P2 licence for the users who receive eligible/time-bound assignments. [Create eligible authorisations](https://learn.microsoft.com/azure/lighthouse/how-to/create-eligible-authorizations) · [PIM licensing](https://learn.microsoft.com/entra/fundamentals/licensing).
- Lighthouse itself is free.

Learn more: [Azure Lighthouse overview](https://learn.microsoft.com/azure/lighthouse/overview) · [Cross-tenant management](https://learn.microsoft.com/azure/lighthouse/concepts/cross-tenant-management-experience).

## Azure Resource Graph: inventory and query at scale

Azure Resource Graph (ARG) is for querying Azure Resource Manager resource metadata across subscriptions and management groups using a KQL-based query language.

Use it for:
- Finding resources with a particular SKU, location, tag or configuration.
- Auditing resource inventory across many subscriptions.
- Finding resources that are missing required properties or have drifted from a standard.
- Building repeatable inventory and governance queries.

ARG is not Azure Monitor Logs. Resource Graph queries resource configuration and metadata; Log Analytics queries collected telemetry and events. ARG requires at least read access to the resources being queried, and results are limited to the subscriptions visible to the signed-in identity. Its index is eventually consistent, so a recent resource change might take a short time to appear.

Example:

```kusto
Resources
| where type =~ 'microsoft.compute/virtualmachines'
| project name, resourceGroup, location, subscriptionId,
          vmSize = properties.hardwareProfile.vmSize
| order by location asc
```

Use Azure Policy to **enforce or audit** configuration. Use Resource Graph to **query and report** what is deployed. Use Azure Monitor Logs to **investigate telemetry and events**.

Learn more: [Azure Resource Graph overview](https://learn.microsoft.com/azure/governance/resource-graph/overview) · [Resource Graph query language](https://learn.microsoft.com/azure/governance/resource-graph/concepts/query-language).

## Azure Arc: manage hybrid and multicloud resources

Azure Arc projects resources that run outside Azure into Azure Resource Manager so they can be inventoried, governed and managed with Azure services. It does not move anything; use Azure Migrate for that.

| Arc resource | What you get |
|---|---|
| **Arc-enabled servers** (Windows/Linux, on-premises or other clouds) | Tags, RBAC, Azure Policy and machine configuration, Azure Monitor Agent, Defender for Servers, Update Manager, a managed identity, VM extensions |
| **Arc-enabled Kubernetes** | Azure Policy, GitOps (Flux), Container insights, Defender for Containers, cluster extensions, and a host for App Service, Functions, Logic Apps and Container Apps |
| **SQL Server enabled by Azure Arc** | Inventory, best-practices and migration assessment, Defender for SQL, pay-as-you-go licensing, Extended Security Updates |
| **Arc-enabled data services** | SQL Managed Instance running on your own Kubernetes |

Details that decide answers:
- The Connected Machine agent makes **outbound** HTTPS (443) connections only. No inbound ports. A proxy, Private Link scope or Arc gateway can constrain the path.
- The control plane (inventory, tags, RBAC, resource graph) is free. Services you attach are billed: Defender plans, Azure Monitor ingestion, machine configuration and Update Manager on Arc servers.
- Arc-enabled data services now support **directly connected** mode only. Indirectly connected mode was retired in September 2025. Direct mode uses outbound HTTPS (443) from your environment to Azure and enables Azure Resource Manager, portal, Entra ID and Azure RBAC management. Do not confuse this with the connectivity options for Arc-enabled servers.
- An Arc-enabled server has a system-assigned managed identity, so on-premises code can reach Key Vault or Storage without stored credentials.

Onboarding: register the resource providers, generate the onboarding script (a service principal for at-scale onboarding), run it on the machine or cluster, then apply tags, policy and extensions.

Learn more: [Azure Arc overview](https://learn.microsoft.com/azure/azure-arc/overview) · [Arc-enabled servers](https://learn.microsoft.com/azure/azure-arc/servers/overview) · [Arc-enabled Kubernetes](https://learn.microsoft.com/azure/azure-arc/kubernetes/overview).

## Azure Update Manager

Update Manager assesses and patches Windows and Linux machines: Azure VMs and Arc-enabled servers. It uses the Azure VM agent or the Connected Machine agent. It does not need the Azure Monitor Agent, a Log Analytics workspace or an Automation account.

Patch orchestration options on an Azure VM:

| Option | Behaviour | Who controls timing |
|---|---|---|
| **Azure Managed – Safe Deployment** (`AutomaticByPlatform`) | Azure installs Critical and Security patches automatically, availability-first, using health signals | Azure. Not a schedule you define. |
| **Customer Managed Schedules** | Update Manager patches during a maintenance configuration you attach | You: recurrence, window, classifications, reboot setting |
| **Windows Automatic Updates** (`AutomaticByOS`) | The Windows Update client follows OS or Group Policy settings | The OS |
| **Manual** | Nothing automatic | You, by another process |

Scheduled patching sequence:
1. Enable periodic assessment (refreshes every 24 hours).
2. Set patch orchestration to **Customer Managed Schedules** on Azure VMs. Without it the schedule does not patch the VM. Arc-enabled servers do not need this setting.
3. Create a maintenance configuration with **Guest** scope: recurrence, start time, time zone, window.
4. Attach machines directly or through a dynamic scope (subscription, resource group, tags, location, OS).
5. Choose classifications or include/exclude specific KBs or packages, and the reboot behaviour.
6. Review results and reboot status in the update history.

Arc-enabled servers support assessment, on-demand updates and scheduled patching. They do not support Azure Managed – Safe Deployment. Update Manager on Arc servers is charged per server.

**Hotpatching** installs eligible security updates without a reboot in most months; a periodic baseline month still requires a reboot. For Arc-enabled Windows Server 2025 Standard and Datacenter, Hotpatch is available at no additional cost from 19 May 2026. It requires the supported OS build, Azure Arc connectivity and Virtualization-based Security (VBS). [Hotpatch on Arc-enabled machines](https://learn.microsoft.com/azure/update-manager/manage-hot-patching-arc-machines).
- Windows Server Datacenter: Azure Edition VMs include it.
- Arc-connected Windows Server 2025 Standard and Datacenter are eligible at no additional Hotpatch charge from 19 May 2026. VBS must be enabled; use a supported build and edition.

Update Manager replaced the retired Azure Automation Update Management solution.

Learn more: [Azure Update Manager](https://learn.microsoft.com/azure/update-manager/overview) · [Update options and orchestration](https://learn.microsoft.com/azure/update-manager/updates-maintenance-schedules) · [Hotpatch on Arc-enabled servers](https://learn.microsoft.com/windows-server/get-started/enable-hotpatch-azure-arc-enabled-servers).

## Common design decisions

| Requirement | Design direction |
|---|---|
| Apply a baseline across many subscriptions | Management group + Azure Policy initiative. |
| Separate production billing and administration from development | Separate subscriptions; use management groups for shared governance. |
| Stop deployment into unapproved regions | Azure Policy with `Deny` at an appropriate scope. |
| Find resources missing an owner tag | Azure Policy with `Audit`; use `Modify`/remediation if automatic correction is required. |
| Prevent accidental deletion of a critical resource | `CanNotDelete` lock at the narrowest suitable scope, plus backup. |
| Review whether administrators still need access | Entra access reviews; use PIM for just-in-time privileged access. |
| Demonstrate alignment to a security benchmark | Defender for Cloud recommendations and regulatory compliance views, supported by policy and operational evidence. |

## Exam traps

- **Management group is not a subscription.** It groups subscriptions for inherited governance; it is not the normal workload deployment or billing container.
- **Policy is not permission.** RBAC grants actions; Policy evaluates resource state and deployment requests.
- **Audit does not block.** Use `Deny` when a non-compliant deployment must fail.
- **Deny does not remediate existing resources.** Use remediation-capable effects or a separate remediation process.
- **Tags do not inherit by default.** Use Policy to copy or enforce them.
- **Tags are not security controls.** Do not use them to protect resources or data.
- **Locks do not replace RBAC or backup.** They protect against accidental operations, and authorised lock administrators can remove them.
- **A compliance score is not proof of certification.** It is an assessment signal that needs interpretation and supporting evidence.

## Related notes

- [02 – Identity and Access Design](02-identity-and-access-design.md) – Entra roles, Azure RBAC, PIM and access control.
- [04 – Logging and Monitoring Design](04-logging-and-monitoring-design.md) – activity logs, diagnostic settings and central monitoring.
- [15 – Decision Trees](15-decision-trees.md) – quick governance and service-selection decisions.
