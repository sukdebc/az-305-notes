# Application Deployment and Configuration

Infrastructure as Code • ARM Templates • Bicep • Deployment Stacks • App Configuration • Key Vault • CI/CD • Deployment Slots

Separate application code, infrastructure, environment configuration and secrets. Automate repeatable deployments through a pipeline, validate changes before production, and make rollback practical.

This note covers configuration management and automated deployment. Application integration services are in [Note 11 – Application Architecture Design](11-application-architecture-design.md); identity and secret protection are covered in [Note 02 – Identity and Access Design](02-identity-and-access-design.md).

---

## Separate configuration from code

Configuration should not be compiled into the application or duplicated across source files and deployment scripts. Keep environment-specific values outside the application package so the same build can be promoted through development, test and production.

### Azure App Configuration

Use **Azure App Configuration** to centrally manage non-secret application settings and feature flags. It is useful when multiple app instances, microservices or environments need consistent configuration without rebuilding or redeploying the application for every setting change.

| Capability | Design use |
|---|---|
| Key-values | Store endpoints, feature settings, operational parameters and other non-secret values |
| Labels | Keep variants of the same key for dev, test, staging or production |
| Dynamic refresh | Allow supported application providers to reload changed values without restarting the app |
| Feature flags | Enable, disable or progressively expose application functionality independently of code deployment |
| Key Vault references | Store a reference in App Configuration while keeping the actual secret in Key Vault |

A common design is one App Configuration store per application or logical configuration boundary, with labels to distinguish environments. Separate stores may be more appropriate where environments need stronger isolation, separate access control, independent lifecycle or geographic boundaries. Do not assume labels provide a security boundary: access is controlled at the store/resource level.

Dynamic refresh is not automatic just because the application reads from App Configuration. The application must use a supported provider and configure refresh monitoring. If refresh is not configured, changed values might not be observed until the app restarts or reloads configuration.

Feature flags are useful for releasing code separately from enabling a feature. Deploy the code with the feature disabled, validate it, then enable the flag for selected users or a wider audience. A flag is not a substitute for authorisation: do not rely on a hidden UI feature to protect sensitive operations.

Refresh and safety features:
- **Sentinel key:** the app watches one key. Update your settings, then the sentinel last, and the app reloads everything consistently.
- **Polling refresh** is pull-based. In the .NET provider, the default refresh interval is 30 seconds; the application must call the provider's refresh method for the check to occur. **Push refresh** uses App Configuration change events delivered through Event Grid to notify the application, which must then trigger a refresh. An Event Grid subscription alone does not update the application's in-memory configuration.
- **Feature filters:** percentage, time window and targeting (named users or groups) control who sees a flag.
- **Snapshots** freeze a named set of key-values so a release reads one immutable configuration.
- **Geo-replication replicas**, private endpoints and soft delete depend on the tier; see [17 – Azure App Configuration](17-service-tier-comparisons.md#azure-app-configuration).
- Use the App Configuration Data Reader role with a managed identity and disable access keys.

See [Azure App Configuration overview](https://learn.microsoft.com/azure/azure-app-configuration/overview), [key-values and labels](https://learn.microsoft.com/azure/azure-app-configuration/concept-key-value) and [dynamic configuration refresh](https://learn.microsoft.com/azure/azure-app-configuration/reference-dotnet-provider).

### App Configuration vs Key Vault

| Requirement | Use | Reason |
|---|---|---|
| Feature settings, endpoints, operational values | Azure App Configuration | Centralised non-secret configuration and feature flags |
| Passwords, connection strings containing credentials, API keys, certificates and cryptographic keys | Azure Key Vault | Purpose-built secure storage and controlled access to secrets, keys and certificates |
| One configuration entry needs to point to a secret | App Configuration Key Vault reference | Keeps the secret value in Key Vault while allowing the app to resolve it through configuration |

Do not store secrets as ordinary App Configuration values, pipeline variables in plain text, source-control files or container image layers. Prefer managed identity for the running application to access App Configuration and Key Vault. Apply least-privilege access and rotate credentials where credentials are unavoidable.

## Infrastructure as code

Infrastructure as code (IaC) defines Azure resources in version-controlled files rather than relying on manual portal configuration. It makes environments repeatable, reviewable and easier to recreate.

### ARM templates and Bicep

**Azure Resource Manager (ARM)** is the deployment and management layer for Azure. ARM templates describe the desired resources declaratively in JSON. **Bicep** provides a more concise, strongly typed language for the same Azure resource deployment model; Bicep compiles to ARM JSON.

| Option | Choose when | Trade-off |
|---|---|---|
| Bicep | New Azure-native IaC, reusable modules and readable declarative templates | Azure-focused; usually the clearest default for Azure resource deployments |
| ARM JSON templates | Existing ARM template estate, generated templates or a requirement to work directly with ARM JSON | More verbose and harder to maintain by hand than Bicep |
| Terraform | Existing Terraform platform, multi-cloud or a team standard based on Terraform providers and state | Requires provider/state management and its own lifecycle workflow; not the ARM/Bicep language |

Bicep supports parameters, variables, conditions, loops, modules and deployment scopes. Use modules to reuse resource patterns and keep large deployments maintainable. Parameterise values that differ by environment; avoid copying and editing whole templates for each environment.

Use `what-if` before deployment to preview the resource changes ARM expects to make. It helps identify unexpected creates, modifications or deletes, but it is a preview rather than a guarantee that deployment will succeed or that runtime behaviour is correct.

Design considerations:
- Keep templates and modules in source control and review changes like application code.
- Separate reusable resource definitions from environment-specific parameters.
- Use deployment scopes deliberately: resource group, subscription, management group or tenant.
- Use outputs to pass resource identifiers or endpoints to later deployment stages, not secret values.
- Avoid hard-coded credentials. Use managed identities, Key Vault references or secure pipeline integration.
- Test templates and policy/security requirements before promoting them.
- Consider deployment dependencies and idempotency; a repeat deployment should converge on the declared state rather than create duplicate resources.

See [ARM and Bicep documentation](https://learn.microsoft.com/azure/azure-resource-manager), [Bicep modules](https://learn.microsoft.com/azure/azure-resource-manager/bicep/modules) and [Bicep what-if](https://learn.microsoft.com/azure/azure-resource-manager/bicep/deploy-what-if).

### Deployment modes, scopes and reuse

- **Incremental mode** (default and recommended) adds resources in the template and updates existing ones; resources in the resource group but absent from the template are left in place. Important: this is not a partial property update. When an existing resource is redeployed, properties are reapplied, and omitted properties can be reset to their defaults. Define the full intended resource state.
- **Complete mode** deletes resources in the resource group that are not in the template. It is not recommended and is being gradually deprecated. Use a **Deployment Stack** when you need controlled resource deletion; use `what-if` to preview changes before deployment.
- **Scopes:** resource group for most resources; subscription for resource groups, policy and role assignments and budgets; management group for policy and hierarchy; tenant for management groups.
- **Template specs** store and version ARM templates or Bicep files as Azure resources, with RBAC for sharing approved templates across teams. A **Bicep registry** in Azure Container Registry stores and versions reusable Bicep modules; it is a module-sharing mechanism, not a direct replacement for a Template Spec.
- **Deployment scripts** run CLI or PowerShell during a deployment for steps ARM cannot express.

**Deployment stacks** manage a set of resources as one unit at resource group, subscription or management group scope.
- `actionOnUnmanage` decides what happens to resources no longer managed by the stack: detach them or delete them. Choose deliberately; deletion can remove resources and, where configured, resource groups.
- `denySettings` (`none`, `denyDelete`, `denyWriteAndDelete`) applies deny assignments to managed resources. These can block write/delete operations even for users with Owner access, subject to configured excluded principals and actions.
- **Azure Blueprints (Preview) retires on 31 January 2027**, with phased restrictions that began on 31 July 2026. Microsoft recommends **Deployment Stacks** for grouping resources, lifecycle management and deny-assignment enforcement. Use **Template Specs or Git** for template storage/versioning; they can be used together with a Deployment Stack. An older question answered by “Blueprints with a resource lock” maps most closely to a Deployment Stack with deny settings.

## Automated deployment pipelines

A CI/CD pipeline automates the path from a source change to a tested release. Azure Pipelines and GitHub Actions are common options; the architecture principles are similar.

A practical pipeline separates the following stages:

1. **Source and validation:** trigger from a controlled branch or pull request; run linting, unit tests, dependency and security checks.
2. **Build:** compile/package the application and produce a versioned artifact or immutable container image.
3. **Infrastructure validation:** validate IaC, run Bicep `what-if`, and check policy/security requirements.
4. **Deploy to a lower environment:** provision/update infrastructure and deploy the same application artifact.
5. **Test:** run integration, smoke and acceptance tests; verify health and critical dependencies.
6. **Promote:** deploy or promote the tested artifact to the next environment, with approvals or automated checks where required.
7. **Observe and recover:** monitor errors, latency and business signals; stop rollout or roll back when release health is unacceptable.

Build once and promote the same immutable artifact through environments. Rebuilding separately for production can introduce differences between what was tested and what was released. Environment-specific settings should be injected at deployment/runtime, not compiled into a different binary for each environment.

Container images go to **Azure Container Registry**. ACR Tasks can build images on commit or when a base image updates. Pull with a managed identity holding AcrPull. Tiers are in [17 – Azure Container Registry](17-service-tier-comparisons.md#azure-container-registry): private endpoints and geo-replication need Premium.

### Azure Pipelines and GitHub Actions

| Capability | Azure Pipelines | GitHub Actions |
|---|---|---|
| Automation model | YAML or classic pipelines with stages, jobs, tasks and agents | Workflow files with events, jobs, steps and runners |
| Deployment targets | Environments and resources, with deployment history | Environments, environment protection rules and deployment workflows |
| Production control | Approvals and checks on environments/resources | Environment protection rules and required reviewers, depending on repository/plan configuration |
| Azure authentication | Service connections, preferably workload identity federation where supported | Azure Login with OpenID Connect and a federated identity credential |

Use the platform already integrated with the team's source control, governance and operating model. The exam is more likely to test pipeline capabilities and secure deployment patterns than a preference for one CI/CD product.

For GitHub Actions, prefer OpenID Connect federation over long-lived client secrets where supported. The workflow requests a short-lived token, and Microsoft Entra trusts the configured GitHub identity. Scope the federated credential and Azure role assignment narrowly. Apply equivalent least-privilege controls to Azure DevOps service connections.

Use protected production environments, approvals/checks, branch protection and separation of duties for high-impact releases. An approval gate is a governance control; it does not replace automated tests or health validation.

See [Azure Pipelines stages](https://learn.microsoft.com/azure/devops/pipelines/process/stages), [Azure Pipelines environments and approvals](https://learn.microsoft.com/azure/devops/pipelines/process/environments) and [GitHub Actions OIDC authentication to Azure](https://learn.microsoft.com/azure/developer/github/connect-from-azure-openid-connect).

## Deployment strategies

Choose the release strategy based on acceptable downtime, risk, traffic control, infrastructure cost and rollback requirements.

| Strategy | How it works | Best fit | Main trade-off |
|---|---|---|---|
| Recreate / in-place | Stop or replace the running version, then deploy the new one | Non-critical systems or maintenance windows | Downtime or reduced capacity during deployment; rollback may take time |
| Rolling | Replace instances gradually while others continue serving traffic | VM scale sets, orchestrated containers and distributed services | Both versions may run simultaneously; compatibility and capacity matter |
| Blue-green | Maintain two production-capable environments; deploy to the idle environment, validate, then switch traffic | Need fast traffic switch and rollback | Higher temporary infrastructure cost; data/schema compatibility is essential |
| Canary | Send a small percentage of real traffic to the new version, then increase if healthy | High-risk releases where production behaviour must be observed gradually | Requires traffic routing, meaningful telemetry and careful analysis |
| Feature flags | Deploy code but enable functionality for selected users or cohorts | Separate feature exposure from deployment | Application must handle both enabled and disabled paths; flags need lifecycle/cleanup |

Blue-green and canary describe traffic/release approaches; they are not tied to one Azure service. They can be implemented with App Service slots, Front Door, Application Gateway, a container platform or other traffic-routing components, depending on the application architecture.

A rollback is not always a simple code rollback. Database schema changes, message formats and external side effects must remain compatible with both old and new application versions during the transition. Prefer backward-compatible expand-and-contract database changes: add new schema first, deploy code that supports both, migrate data, then remove old schema in a later release.

## Azure App Service deployment slots

App Service deployment slots provide live staging environments with separate hostnames. Deploy the new application version to a non-production slot, warm it up, run validation and then swap it with production.

- Deployment slots are available on **Standard** (5 slots), **Premium** (20) and **Isolated** (20) plans.
- A swap warms the source slot and redirects traffic to the target, enabling a low-downtime deployment pattern.
- The previous production app remains in the other slot after a swap, allowing a quick reverse swap if the release is unhealthy.
- Some settings are **slot-specific** (sticky) and remain with the slot rather than swapping. This is important for environment-specific connection strings, endpoints and other settings.
- Auto swap can promote a slot after warm-up where pre-swap validation is not needed. Check platform support: Microsoft's documentation notes auto swap is not supported for Linux web apps and Web App for Containers.
- Slots share the App Service plan's compute capacity. A slot is not an independent capacity or regional resilience boundary.

What a swap moves:

| Swapped with the content | Stays with the slot |
|---|---|
| App settings and connection strings not marked as slot settings | Settings marked **deployment slot setting** |
| General settings such as framework version and WebSockets | Custom domain names, TLS bindings and private certificates |
| Handler mappings, public certificates, WebJobs content | Scale settings, Always On, IP restrictions, CORS |
| Hybrid Connections and service endpoints | VNet integration, managed identities, diagnostic settings, publishing endpoints |

- **Swap with preview** applies the target's settings to the source and pauses so you can test before completing.
- **Traffic routing** sends a percentage of production traffic to a slot for a canary test.
- Mark connection strings as slot settings when staging must keep pointing at a staging database.

Use slots when the workload is hosted on App Service and needs controlled promotion with a warm-up and straightforward rollback. Do not confuse slots with multi-region failover or a full blue-green architecture across independent infrastructure.

See [App Service staging slots](https://learn.microsoft.com/azure/app-service/deploy-staging-slots) and [deployment best practices](https://learn.microsoft.com/azure/app-service/deploy-best-practices).

## Configuration and deployment decision table

| Scenario clue | Design choice | Reasoning |
|---|---|---|
| Multiple services need centrally managed non-secret settings | Azure App Configuration | Shared configuration without embedding values in code |
| Same key has different values by environment | App Configuration labels or separate stores | Labels provide variants; separate stores provide stronger isolation boundaries |
| Application needs credentials or certificates | Key Vault | Secret/key/certificate lifecycle and access control |
| New Azure-native repeatable infrastructure deployment | Bicep + ARM | Declarative Azure IaC with reusable modules |
| Existing multi-cloud IaC standard | Terraform | Consistent tooling across providers and environments |
| Need to inspect expected resource changes before applying | Bicep/ARM `what-if` | Preview without applying the deployment |
| Need gated promotion to production | Pipeline environments and approvals/checks | Controlled release with traceable deployment history |
| Need to test a web app release before switching production traffic | App Service deployment slots | Warm staging slot, validate, then swap |
| Need gradual exposure to a subset of users | Canary release or feature flags | Limit blast radius and observe production behaviour |
| Need fast rollback to previous app version | Blue-green or App Service slot swap | Keep previous version available; ensure data compatibility |

## Common exam traps

- **App Configuration is not Key Vault.** Store ordinary settings and feature flags in App Configuration; store secrets, keys and certificates in Key Vault.
- **A Key Vault reference is not the secret itself.** App Configuration stores a reference; the application still needs permission and a valid identity to retrieve the secret.
- **Labels are not isolation.** They distinguish configuration variants but do not replace resource-level access control.
- **Dynamic configuration requires client support and refresh configuration.** Updating a key does not guarantee every running application immediately reloads it.
- **Bicep and ARM use the same Azure deployment engine.** Bicep compiles to ARM JSON; it is not a separate resource provider.
- **What-if is a preview, not a deployment or runtime test.** It predicts resource changes but cannot prove the application will work.
- **Build once, promote the artifact.** Do not rebuild a different production package if the objective is to release exactly what passed testing.
- **Approval is not validation.** Keep automated tests, security checks and post-deployment health monitoring in the pipeline.
- **Deployment slots have tier requirements and share plan capacity.** They are not available on every App Service tier and do not provide multi-region HA.
- **Rollback needs data compatibility.** Reverting application code may not reverse database or external side effects.

## Microsoft Learn

- [Azure App Configuration overview](https://learn.microsoft.com/azure/azure-app-configuration/overview)
- [App Configuration key-values and labels](https://learn.microsoft.com/azure/azure-app-configuration/concept-key-value)
- [App Configuration dynamic refresh](https://learn.microsoft.com/azure/azure-app-configuration/reference-dotnet-provider)
- [Azure Key Vault overview](https://learn.microsoft.com/azure/key-vault/general/overview)
- [Azure Resource Manager and Bicep](https://learn.microsoft.com/azure/azure-resource-manager)
- [Bicep modules](https://learn.microsoft.com/azure/azure-resource-manager/bicep/modules)
- [Bicep what-if](https://learn.microsoft.com/azure/azure-resource-manager/bicep/deploy-what-if)
- [Azure Pipelines stages](https://learn.microsoft.com/azure/devops/pipelines/process/stages)
- [Azure Pipelines environments](https://learn.microsoft.com/azure/devops/pipelines/process/environments)
- [GitHub Actions OIDC authentication to Azure](https://learn.microsoft.com/azure/developer/github/connect-from-azure-openid-connect)
- [App Service deployment slots](https://learn.microsoft.com/azure/app-service/deploy-staging-slots)
