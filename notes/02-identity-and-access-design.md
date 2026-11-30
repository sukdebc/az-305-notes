# Identity and Access Design

Microsoft Entra ID • Authentication • Authorisation • Managed Identities • Service Principals • Conditional Access • Azure RBAC • External Identities

Identity is the primary security boundary for Azure workloads. Design access around **who or what is requesting access, which resource they need, and what they are allowed to do**.

---

## Authentication and authorisation

- **Authentication (AuthN):** verifies an identity.
- **Authorisation (AuthZ):** decides what an authenticated identity can access or do.
- **Conditional Access:** evaluates context such as user, risk, device, location and application before granting access or requiring stronger authentication.

Use modern standards such as OAuth 2.0 and OpenID Connect for application authentication. Avoid designing custom authentication protocols.

[Well-Architected identity and access management](https://learn.microsoft.com/azure/well-architected/security/identity-access)

## Choose the right identity

| Requirement | Preferred design | Reason |
|---|---|---|
| Employees access Azure and Microsoft 365 | Microsoft Entra ID users and groups | Central identity, SSO and policy enforcement |
| External customers sign in to an application | Microsoft Entra External ID | Customer identity scenarios; don't manage customer passwords in the application |
| Azure resource accesses another Azure service | Managed identity | No application-managed credential to store or rotate |
| Application outside Azure needs an identity | Service principal / app registration | Represents the application in the Entra tenant |
| Partner organisation needs access to resources | Entra B2B collaboration, with appropriate governance | External users can use their own identities |
| Workload needs a domain join, LDAP or Kerberos | Active Directory Domain Services (AD DS), where required | Entra ID is not a drop-in replacement for traditional domain services |

An **app registration** defines an application's identity configuration. Its corresponding **service principal** is the application identity instance in a tenant, where permissions and access are assigned.

Prefer a managed identity for an Azure-hosted workload whenever the target service supports Entra authentication. Use a service principal when the workload cannot use a managed identity, such as an application running outside Azure. Prefer certificate credentials over client secrets where a service principal credential is required; protect and rotate credentials.

[Microsoft Entra identity fundamentals](https://learn.microsoft.com/entra/architecture/secure-fundamentals)

## External identities

| Requirement | Use | Key point |
|---|---|---|
| Partner staff need access to your apps or resources | **B2B collaboration** (guest users in your workforce tenant) | Guests sign in with their home identity. Govern with access packages and reviews. |
| Trust a partner tenant's MFA or device compliance, or block a tenant | **Cross-tenant access settings** | Separate inbound and outbound settings per partner tenant. Without inbound trust, guests must do MFA in your tenant. |
| Shared Teams channels without guest accounts | **B2B direct connect** | Needs mutual cross-tenant configuration. |
| Several tenants in one organisation need users kept in step | **Cross-tenant synchronisation** | Provisions B2B users automatically between tenants you own. |
| Customers sign up and sign in to a public app | **Microsoft Entra External ID in an external tenant** | Separate tenant for consumer identities, self-service sign-up flows, social identity providers, custom branding. |

Azure AD B2C has been closed to new customers since 1 May 2025. Older questions that answer "Azure AD B2C" map to External ID in an external tenant today.

## Managed identities

Managed identities are service principals managed by Azure. The platform handles credential creation, storage and rotation; the application obtains tokens through the platform identity endpoint.

| Type | Lifecycle | Use when |
|---|---|---|
| System-assigned | Created with one Azure resource; deleted when that resource is deleted | Identity belongs to one resource and should share its lifecycle |
| User-assigned | Created as a separate Azure resource; can be attached to multiple supported resources | Identity must survive resource replacement or be shared by several workloads |

**Decision clues**
- One workload, one lifecycle → system-assigned.
- Multiple resources need the same identity, or identity must persist when a resource is recreated → user-assigned.
- Managed identity authenticates; it does not automatically grant permission. Assign the identity an appropriate role on the target service, such as Storage Blob Data Reader.

Do not confuse Azure RBAC permissions granted *to* a managed identity with the identity itself.

[Managed identities for Azure resources](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)

## Workload identity federation

Use **workload identity federation** when code running outside Azure needs to obtain Microsoft Entra tokens without storing a client secret or certificate.

Typical scenarios:
- GitHub Actions or Azure DevOps pipeline authenticating to Azure.
- An AKS pod accessing Key Vault or another Entra-protected resource.
- A workload running in AWS, Google Cloud or on-premises that needs Azure access.

The external identity provider issues a token. Microsoft Entra validates its claims against a **federated identity credential** configured on an app registration or user-assigned managed identity, then issues an access token for the target resource.

```text
External workload
   |
   | OIDC token (issuer + subject + audience)
   v
Microsoft Entra ID
   |
   | Validate federated identity credential
   v
Entra access token
   |
   v
Azure resource / Microsoft API
```

**Configuration sequence:**
1. Create or select an app registration or user-assigned managed identity.
2. Add a federated identity credential with the trusted issuer, subject and audience.
3. Configure the workload to request an OIDC token from its identity provider.
4. Exchange that token with Microsoft Entra using the supported SDK or login action.
5. Assign the resulting identity only the required Azure RBAC or application permissions.

The issuer, subject and audience must match the token claims. A mismatch prevents token exchange. Treat the subject as a trust boundary: scope it to the intended repository/branch/environment or Kubernetes service account, not a broad wildcard.

Typical claim patterns:
- **AKS:** issuer is the cluster's OIDC issuer URL; subject is `system:serviceaccount:<namespace>:<service-account>`; audience is commonly `api://AzureADTokenExchange`.
- **GitHub Actions:** issuer is `https://token.actions.githubusercontent.com`; subject identifies the repository and branch/tag/environment; audience is commonly `api://AzureADTokenExchange`.

These values are configured on the federated identity credential and must match the token the workload actually presents. A branch/environment change can therefore break authentication if the subject isn't updated.

| Option | Best fit |
|---|---|
| Managed identity | Workload runs on an Azure service that supports managed identity |
| Workload identity federation | Workload runs in GitHub Actions, Kubernetes or another external identity platform and can present a trusted OIDC token |
| Service principal with secret/certificate | Legacy integration or a platform that cannot use federation; requires credential lifecycle management |

Federation removes the need to store long-lived credentials, but it does not grant resource permissions by itself. You still need to assign RBAC roles or application permissions to the federated identity.

Limits and prerequisites worth knowing:
- Federated credentials attach to an app registration or a **user-assigned** managed identity. A system-assigned identity cannot have one.
- Maximum 20 federated credentials per identity. One credential per repository/branch/environment or service account adds up quickly.
- AKS needs the OIDC issuer and workload identity enabled on the cluster. Pod-managed identity is deprecated; workload identity replaces it.

Learn more: [Workload identity federation](https://learn.microsoft.com/entra/workload-id/workload-identity-federation) · [Workload identity for AKS](https://learn.microsoft.com/azure/aks/workload-identity-overview).

## Authorisation: choose the correct permission model

### Azure RBAC

Azure RBAC controls access to Azure resources through role assignments. A role assignment combines:

- **Security principal:** user, group, service principal or managed identity.
- **Role definition:** permitted actions.
- **Scope:** management group, subscription, resource group or resource.

Apply least privilege and use the narrowest practical scope. Assign roles to Entra groups rather than individual users where possible; manage group membership separately from resource permissions.

Common built-in roles:

| Role | What it allows |
|---|---|
| Owner | Manage resources and assign access |
| Contributor | Manage resources, but cannot assign Azure RBAC roles |
| Reader | View resources; cannot make changes |
| User Access Administrator | Manage access to Azure resources |

A broad role at subscription scope flows down to resources beneath it. A narrower resource-level assignment limits the blast radius.

### Custom roles, deny assignments, conditions and administrative units

- **Custom role:** `Actions`, `NotActions`, `DataActions`, `NotDataActions` and `AssignableScopes`. Create one only when no built-in role fits. `NotActions` subtracts from the allowed set; it is not a deny, and another role can still grant the action.
- **Deny assignment:** blocks an action even if a role allows it. You cannot create one directly. Azure creates them, for example through a deployment stack's deny settings or a managed application.
- **Role assignment conditions (ABAC):** narrow a data role by attribute, for example "Storage Blob Data Reader only for blobs with index tag `project=alpha`" or only one container. Conditions can also limit which roles a delegated administrator may assign.
- **Role Based Access Control Administrator:** manages role assignments without the rest of what Owner or User Access Administrator can do. Combine with a condition to delegate safely.
- **Administrative unit:** scopes a Microsoft Entra role (not Azure RBAC) to a subset of users, groups or devices, for example a regional helpdesk that can reset passwords only for its own region.
- **Limits:** 5,000 role assignments per subscription and 500 per management group. The subscription limit includes assignments at subscription, resource-group and resource scopes; eligible and future assignments don't count. Assign to groups to stay under the limit. [Azure RBAC limits](https://learn.microsoft.com/azure/role-based-access-control/troubleshoot-limits).

### Don't mix up the role systems

| Permission system | Controls |
|---|---|
| Microsoft Entra roles | Directory tasks, such as managing users, groups and tenant settings |
| Azure RBAC | Management of Azure resources and, for supported services, data-plane access |
| Application roles / app permissions | What a user or application can do within an application or call through an API |
| Resource-specific data roles | Access to data within a service, such as Storage Blob Data Contributor |

**Exam trap:** Azure **Contributor** is not the same as **Owner**. Contributor cannot grant Azure RBAC access. Also, management-plane access does not automatically mean data-plane access. For example, a role that can manage a storage account isn't necessarily allowed to read blob contents.

[Azure RBAC overview](https://learn.microsoft.com/azure/role-based-access-control/overview)

## Conditional Access and privileged access

Use Conditional Access to make access decisions using signals such as:

- User or group and target application/resource.
- Sign-in risk or user risk.
- Device compliance or platform.
- Network location and sign-in context.

Typical design: require MFA for privileged access, block legacy authentication where possible, and require compliant or trusted devices for sensitive resources. Test policies with report-only mode and controlled rollout to avoid locking out administrators.

For privileged administration:
- Use separate, tightly controlled administrative accounts.
- Use least privilege and time-bound elevation where appropriate.
- Apply Privileged Identity Management (PIM) for eligible just-in-time role activation when licensing and role support permit.
- Maintain emergency access accounts and monitor their use.

### Conditional Access policy anatomy

| Part | Options |
|---|---|
| **Assignments** | Users, groups or workload identities; target resources (apps or user actions); network location |
| **Conditions** | Sign-in risk, user risk, device platform, client app, device filter, named locations |
| **Grant controls** | Block; or grant with MFA, authentication strength, compliant device, hybrid-joined device, approved app, password change, terms of use |
| **Session controls** | Sign-in frequency, persistent browser, app-enforced restrictions, Conditional Access App Control |

- Block wins over grant when several policies apply. All matching policies must be satisfied.
- Named locations are IP ranges or countries; mark corporate ranges as trusted to use them in exclusions.
- Authentication strength expresses "phishing-resistant MFA only" (FIDO2, Windows Hello, certificate).
- Exclude the emergency access accounts from every policy.

### Microsoft Entra ID Protection

ID Protection calculates **user risk** (the account is probably compromised, for example leaked credentials) and **sign-in risk** (this sign-in is suspicious, for example an anonymous IP). Act on them through Conditional Access:

- High user risk → require a secure password change. For synced users that needs password writeback.
- Medium or high sign-in risk → require MFA.

Leaked-credential detection for hybrid users needs password hash synchronisation, even if sign-in uses pass-through authentication or federation.

### PIM settings

- **Eligible** assignment: the user activates the role when needed. **Active** assignment: the role is always on. Both can be time-bound.
- Activation can require MFA, a justification, a ticket number and approval, with a maximum duration per role.
- PIM covers Microsoft Entra roles, Azure resource roles and group membership or ownership (PIM for Groups). Use PIM for Groups to make several roles activate together.
- Pair with access reviews so eligibility itself expires.

### Licensing gates

| Capability | Minimum licence |
|---|---|
| Security defaults, B2B guests, basic SSO | Free |
| Conditional Access, dynamic groups, Application Proxy, self-service password reset with writeback | Entra ID P1 |
| ID Protection risk policies, PIM, access reviews, basic entitlement management | Entra ID P2 |
| Lifecycle workflows and advanced entitlement and review features | Entra ID Governance |
| Entra Private Access | Entra Suite or the standalone Private Access licence |

"Require MFA only for risky sign-ins" is P2, not P1, because the risk signal comes from ID Protection.

Conditional Access is an Entra ID capability; it is not a replacement for Azure RBAC. It influences whether access is allowed, while RBAC determines the Azure permissions granted.

[Conditional Access overview](https://learn.microsoft.com/entra/identity/conditional-access/overview) · [Privileged Identity Management](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-configure)

## Hybrid identity and on-premises authorisation

Choose the hybrid model based on the existing identity estate and application requirements.

- **Microsoft Entra Connect Sync** synchronises identities from on-premises Active Directory Domain Services to Microsoft Entra ID. It can support password hash synchronisation, pass-through authentication and federation scenarios.
- **Microsoft Entra Cloud Sync** uses lightweight agents with the configuration held in Entra. The comparison with Connect Sync is below.
- **Federation** delegates authentication to an external identity provider. Use it only when there is a clear requirement; it adds infrastructure and operational dependencies.
- **AD DS** remains relevant for workloads requiring domain join, Group Policy, LDAP, Kerberos or NTLM. Entra ID provides cloud identity and access management but does not provide all traditional AD DS protocols and domain services.

For Azure resources, use Entra ID and Azure RBAC. For on-premises Windows resources, authorisation may still rely on AD DS security groups and ACLs. A hybrid design often needs both permission systems; synchronising identities does not automatically translate on-premises permissions into Azure RBAC roles.

[Choose the right authentication method for your hybrid identity solution](https://learn.microsoft.com/entra/identity/hybrid/connect/choose-ad-authn)

### Connect Sync or Cloud Sync?

| | Connect Sync | Cloud Sync |
|---|---|---|
| Runs as | A sync server you host, with its own database | Lightweight provisioning agents; configuration lives in Entra |
| High availability | One active server plus a **staging-mode** server you switch to manually | Install several agents; failover is automatic |
| Disconnected multi-forest (no trust or network path between forests) | No | Yes |
| Pass-through authentication | Yes | No (password hash sync only) |
| Device objects, hybrid Entra join, device writeback | Yes | No |
| Custom sync rules, attribute-based filtering | Yes | Limited (scoping filters, attribute mapping) |
| Very large groups | Yes | Up to 50,000 members |

Default to Cloud Sync for new, simple or merger scenarios. Choose Connect Sync when you need pass-through authentication, device sync or custom rules.

### Sign-in method details

| Method | Where the password is validated | On-premises dependency | Notes |
|---|---|---|---|
| **Password hash sync (PHS)** | Entra ID | None at sign-in | Simplest and most resilient. Needed for leaked-credential detection and for Entra Domain Services. |
| **Pass-through authentication (PTA)** | On-premises domain controllers, through agents | Agents must be reachable | Enforces on-premises account state and logon hours immediately. Install at least three agents. Enable PHS as a fallback. |
| **Federation (AD FS or third party)** | The federation service | Farm and proxies | Only for requirements the other two cannot meet, such as smartcard sign-in or an on-premises MFA server. |

- **Seamless SSO** works with PHS or PTA for domain-joined devices on the corporate network. Entra-joined and hybrid-joined devices do not need it; they use a primary refresh token.
- **Password writeback** sends cloud password resets back to AD DS. It needs P1 and is the prerequisite for self-service password reset for synced users.

### Microsoft Entra Domain Services constraints

- One managed domain per Entra tenant, deployed into one VNet subnet. Other regions are added as **replica sets** (not available on the Standard SKU).
- Synchronisation is one way, from Entra ID into the managed domain. Nothing writes back.
- Needs password hashes in NTLM/Kerberos form. Synced users need password hash sync; cloud-only users must change their password once after the domain is enabled.
- You get no Domain Admin or Enterprise Admin rights and cannot extend the schema. You can create custom OUs and Group Policy objects.
- Supports domain join, LDAP, secure LDAP, Kerberos and NTLM. Forest trusts to on-premises AD DS need the Enterprise SKU or higher.

Use it for lift-and-shift workloads in Azure that need a domain but should not depend on a VPN to on-premises domain controllers. If the workload needs full AD DS control, run domain controllers on Azure VMs instead.

### Authorising access to on-premises and private resources

Identity synchronisation and resource authorisation are separate concerns. Select the access pattern from the resource and protocol:

| Requirement | Suitable approach | What it provides |
|---|---|---|
| Windows file shares, domain-joined servers or legacy apps using Windows ACLs | AD DS security groups and ACLs | Traditional resource-level authorisation using domain identities |
| Publish an on-premises web application to external users with Entra sign-in | Microsoft Entra Application Proxy | Reverse-proxy publishing with pre-authentication and Conditional Access integration; connector makes outbound connections, so no inbound firewall opening is normally required |
| Give remote users granular access to private apps/resources over TCP or UDP without a traditional VPN | Microsoft Entra Private Access | Zero Trust Network Access with per-app access and Conditional Access; part of Global Secure Access |
| Azure-hosted legacy workload needs domain join, LDAP, Kerberos/NTLM or Group Policy | Microsoft Entra Domain Services | Microsoft-managed domain services integrated with the Entra tenant; not a replacement for every on-premises AD DS use case |

**Decision points:** Application Proxy is primarily for publishing web applications. Private Access extends access to private network resources and supported TCP/UDP applications. Domain Services provides managed domain protocols for compatible workloads; it does not turn Entra ID itself into a domain controller for on-premises resources.

For a hybrid sign-in design, choose password hash synchronisation (PHS) for the simplest resilient cloud authentication model where acceptable; pass-through authentication (PTA) when password validation must occur against on-premises AD DS; federation only when a specific requirement needs an external federation service or advanced authentication integration. Consider cloud authentication availability during an on-premises outage, agent dependency and operational complexity.

Learn more: [Application Proxy](https://learn.microsoft.com/entra/identity/app-proxy/overview-what-is-app-proxy), [Entra Private Access](https://learn.microsoft.com/entra/global-secure-access/overview-what-is-global-secure-access), [Entra Domain Services](https://learn.microsoft.com/entra/identity/domain-services/overview), [Hybrid authentication methods](https://learn.microsoft.com/entra/identity/hybrid/connect/choose-ad-authn).

**Application Proxy implementation clues:**
- Install one or more connectors on Windows Server machines with line-of-sight to the internal application. Connectors initiate outbound connections to the Entra Application Proxy service; no inbound connection from the internet to the connector is required.
- Put multiple connectors in a connector group for availability and map the published app to the correct group/network segment.
- Use Entra pre-authentication when Entra sign-in and Conditional Access must be enforced before traffic reaches the app.
- For an internal app using Integrated Windows Authentication, configure **Kerberos constrained delegation (KCD)** where seamless SSO to the backend is required. The connector service account must be configured for delegation to the app's SPN.
- Publishing an app and enabling SSO are separate configuration tasks. The Enterprise Application object controls the user-facing sign-in and assignment experience.

Learn more: [Application Proxy connectors](https://learn.microsoft.com/entra/identity/app-proxy/application-proxy-connectors) · [KCD single sign-on](https://learn.microsoft.com/entra/identity/app-proxy/application-proxy-configure-single-sign-on-with-kcd).

## Secrets, certificates and keys

Use the right store for the object:

| Object | Purpose | Azure service |
|---|---|---|
| Secret | Passwords, tokens, connection strings and API keys | Azure Key Vault secret |
| Certificate | X.509 identity and TLS certificate lifecycle | Azure Key Vault certificate |
| Cryptographic key | Encryption, signing and key operations | Azure Key Vault key; Managed HSM for dedicated HSM-backed key workloads |

Key Vault is not a general configuration database or a store for customer content. Use Azure App Configuration or an appropriate data store for application configuration and business data.

### Key Vault or Managed HSM?

- **Azure Key Vault:** general-purpose management of secrets, certificates and keys. Standard uses software-protected keys; Premium supports HSM-protected keys.
- **Azure Key Vault Managed HSM:** dedicated, single-customer HSM service for workloads requiring stronger control and dedicated HSM capacity. It stores keys, not secrets or certificates.
- **Azure Cloud HSM:** consider when an application running on VMs needs direct HSM access through interfaces such as PKCS#11. It is an IaaS-style HSM and does not integrate with Azure PaaS/SaaS services in the same way as Managed HSM.

### Key Vault permission model: RBAC vs access policies

Azure Key Vault has separate control-plane and data-plane permissions. Control-plane access manages the vault resource; data-plane access operates on keys, secrets and certificates.

- **Azure RBAC** is the recommended model for new designs. It provides centralised role assignment, scope inheritance, separation of permission administration and data access, and PIM integration.
- **Access policies** are the legacy data-plane model. A principal with sufficient vault write permissions (for example, Contributor in relevant configurations) can potentially modify access policies and grant itself data access. This weakens separation of duties.
- Changing a vault from access policies to RBAC invalidates the existing access-policy grants. Create equivalent role assignments first and plan the cutover to avoid application outages.
- Typical data-plane roles include Key Vault Secrets User (read secret values), Key Vault Secrets Officer (manage secrets) and Key Vault Administrator (full data-plane operations). These do not automatically grant control-plane management or role-assignment permissions.

**Recovery protection:** soft delete is enabled on every vault and cannot be turned off; deleted vaults and objects are retained for 7–90 days (90 by default) and can be recovered. **Purge protection** is optional but, once enabled, cannot be disabled: nobody (including Microsoft) can permanently purge the vault or its objects until the retention period ends. Choose purge protection when a scenario requires protection against malicious or accidental permanent deletion of keys, for example customer-managed keys for encryption at rest. See [Key Vault soft delete](https://learn.microsoft.com/azure/key-vault/general/soft-delete-overview).

See [Key Vault RBAC vs access policies](https://learn.microsoft.com/azure/key-vault/general/rbac-access-policy) and [Key Vault RBAC guide](https://learn.microsoft.com/azure/key-vault/general/rbac-guide).

### Key Vault networking, rotation and certificates

- **Network:** restrict the vault firewall to selected VNets and IPs, or disable public access and use a private endpoint (`privatelink.vaultcore.azure.net`). "Allow trusted Microsoft services" lets services such as Storage, SQL and Backup reach a firewalled vault for customer-managed keys.
- **Customer-managed keys:** the vault must have soft delete and purge protection. The service identity needs wrap, unwrap and get on the key (Key Vault Crypto Service Encryption User). If the key or the identity's access is removed, the data becomes unreadable.
- **Key rotation:** set a rotation policy on the key. Services that reference the key without a version pick up the new version.
- **Secret rotation:** Key Vault raises a near-expiry event through Event Grid; a Function or Logic App rotates the credential and writes the new version. Key Vault does not rotate arbitrary secrets on its own.
- **Certificates:** auto-renewal works for self-signed certificates and for integrated certificate authorities (DigiCert, GlobalSign). Certificates from any other CA are renewed manually; configure the email-contacts lifetime action instead.
- **App Service and Functions:** use Key Vault references in app settings with the app's managed identity, rather than copying the secret.
- **Throttling:** a vault has per-region transaction limits. Cache secrets in the application and split heavy workloads across vaults.
- **Boundary:** one vault per application, per environment, per region is the recommended default.

### Design rules

- Prefer managed identities over storing credentials in application configuration.
- Separate vaults by application, environment and region where isolation and blast-radius reduction justify it. Use tenant-level separation where the SaaS isolation requirements demand it.
- Grant access through Entra ID and least-privilege roles; restrict network access where appropriate.
- Enable logging and monitor secret/key access. Plan rotation and recovery before production use.
- Use customer-managed keys only when control, compliance or business requirements justify the operational responsibility.

[Secure your Key Vault](https://learn.microsoft.com/azure/key-vault/general/secure-your-key-vault) · [Keys, secrets and certificates](https://learn.microsoft.com/azure/key-vault/general/about-keys-secrets-certificates) · [Choose a key management solution](https://learn.microsoft.com/azure/security/fundamentals/key-management-choose)

## Design checks

- Have all human and workload identities been identified?
- Can an Azure workload use managed identity instead of a stored credential?
- Are authentication and authorisation decisions kept separate?
- Are Azure RBAC, Entra roles and application permissions being used for the correct purpose?
- Are permissions assigned to groups and scoped as narrowly as practical?
- Does the hybrid design preserve required AD DS capabilities without assuming Entra ID replaces them?
- Are secrets, certificates and keys stored in the correct service, with rotation, audit and recovery planned?

Related: [03 – Governance and Compliance Design](03-governance-and-compliance-design.md) · [04 – Logging and Monitoring Design](04-logging-and-monitoring-design.md)
