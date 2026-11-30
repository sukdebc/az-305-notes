# Network Architecture Design

Virtual Networks • Subnets • Peering • VPN Gateway • ExpressRoute • Azure Firewall • Application Gateway • Private Link • DNS

Design the network around required traffic flows: who needs to connect, from where, to which service, over which path, and with what security and performance requirements. Then choose the topology, connectivity, routing and protection services. Avoid adding network appliances or complex topology without a requirement.

---

## 1. Start with the network boundary

### Virtual networks and subnets

- **Virtual Network (VNet):** private network boundary for Azure resources. Plan address spaces before deployment; overlapping ranges make peering and hybrid connectivity difficult.
- **Subnet:** segmentation boundary for workloads, platform services and network controls. Keep dedicated subnets for services that require them (for example, gateways, Azure Firewall and Application Gateway).
- **NSG:** filters inbound and outbound traffic at subnet or network-interface level. Rules use source/destination, port, protocol and priority. Lower priority number is evaluated first; default rules remain unless overridden by a higher-priority custom rule.
- **Application Security Group (ASG):** group VM network interfaces by application role and reference the groups in NSG rules. This avoids maintaining changing VM IP lists.

Subnet facts:
- Azure reserves five addresses in every subnet.
- Subnets that need a fixed name or a minimum size:

| Subnet | Name | Minimum size |
|---|---|---|
| VPN or ExpressRoute gateway | `GatewaySubnet` | /27 recommended |
| Azure Firewall | `AzureFirewallSubnet` | /26 |
| Firewall management (forced tunnelling, Basic SKU) | `AzureFirewallManagementSubnet` | /26 |
| Bastion | `AzureBastionSubnet` | /26 |
| Route Server | `RouteServerSubnet` | /27 |
| Application Gateway v2 | Any name, dedicated | /24 recommended |
| SQL Managed Instance | Any name, delegated | /27 |
| DNS Private Resolver endpoint | Any name, delegated | /28 |
| App Service VNet integration | Any name, delegated | /28 minimum, /26 recommended |

- NSG rule priorities run from 100 to 4096. The default rules allow traffic within the VNet and from the Azure load balancer inbound, allow internet outbound, and deny everything else.
- **Service tags** (`Storage`, `Sql`, `AzureCloud`, `AzureFrontDoor.Backend`, regional variants) stand for Microsoft-maintained address ranges in NSG, firewall and route rules.

Use NSGs for distributed workload-level filtering. Use a central firewall when traffic needs shared inspection, application/FQDN rules, threat intelligence or controlled egress. They complement each other; one is not a universal replacement for the other.

Microsoft Learn: [Virtual network overview](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview), [NSGs and ASGs](https://learn.microsoft.com/azure/networking/design-guide/network-application-security-groups).

## 2. Choose a network topology

| Pattern | How it works | Choose it when | Trade-off |
|---|---|---|---|
| **Single VNet with subnets** | One network segmented into workload subnets. | Workloads share a trust and routing boundary and have limited network complexity. | Less isolation than separate VNets; subnet boundaries and NSGs must be designed carefully. |
| **Hub-and-spoke** | A central hub provides shared services; workload VNets connect as spokes using peering. | Multiple workloads/environments need shared DNS, firewall, VPN/ExpressRoute connectivity or central egress. | Peering is non-transitive. Spoke-to-spoke traffic needs direct peering or routing through an NVA/firewall. |
| **Azure Virtual WAN** | Microsoft-managed virtual hubs connect branches, users and VNets using integrated gateways and routing. | Large-scale branch connectivity, global transit and centrally managed network operations. | Less control over some low-level topology choices; evaluate supported features, routing and costs. |
| **Mesh / direct peering** | VNets connect directly to each other. | A small number of VNets need direct, low-latency communication without central inspection. | Connection count and management complexity grow as networks increase. |

**Hub-and-spoke design points**

- Place shared services such as Azure Firewall, Bastion, DNS infrastructure and VPN/ExpressRoute gateways in the hub where appropriate.
- Use one hub per region when regional workloads and connectivity require it; connect hubs using the selected WAN or peering design.
- VNet peering is low-latency connectivity over the Microsoft backbone, but it is **not transitive**. Peering A to B and B to C does not automatically connect A to C.
- Peering does not automatically force traffic through a firewall. Use user-defined routes (UDRs), gateway transit and appropriate forwarding configuration where inspection or transit is required.
- Avoid overlapping VNet address spaces, including on-premises ranges.

Peering settings that make a hub work:
- **Allow forwarded traffic** on the spoke side, so traffic relayed by the hub's firewall or NVA is accepted.
- **Allow gateway transit** on the hub and **Use remote gateways** on the spoke, so spokes share the hub's VPN or ExpressRoute gateway. A spoke with its own gateway cannot use a remote one.
- Global peering (across regions) supports the same settings.
- Address spaces must not overlap. You can add address space to a peered VNet and then sync the peering.

Virtual WAN facts:
- A virtual hub is a Microsoft-managed VNet; you cannot deploy your own VMs into it. Give it a /24 or larger.
- Standard hubs are fully meshed with each other automatically.
- A **secured virtual hub** is a hub with Azure Firewall (or a partner security provider) managed through Firewall Manager.
- **Routing intent** sends internet-bound traffic, private traffic or both through the hub's firewall or NVA without hand-built route tables.

**Virtual WAN vs customer-managed hub:** choose Virtual WAN when managed global transit and branch connectivity simplify operations. Choose a conventional hub-and-spoke when the organisation needs more direct control over hub components, routing and network appliances.

Microsoft Learn: [Hub-spoke topology](https://learn.microsoft.com/azure/architecture/networking/architecture/hub-spoke), [Azure Virtual WAN](https://learn.microsoft.com/azure/virtual-wan/virtual-wan-about).

## 3. Connect Azure to on-premises and users

| Option | Connection | Use when | Important point |
|---|---|---|---|
| **Site-to-Site VPN Gateway** | IPsec/IKE encrypted tunnel over the public internet between an on-premises VPN device and Azure. | Need secure hybrid connectivity quickly, flexibly or as a backup path. | Internet path performance and latency can vary. Configure compatible VPN devices, address spaces and routing. |
| **Point-to-Site VPN** | Individual client devices connect to an Azure VPN Gateway. | Remote users need access to Azure VNets without a site network connection. | User authentication and client configuration are part of the design. |
| **ExpressRoute** | Private connectivity between on-premises and Microsoft cloud through a connectivity provider. | Need predictable connectivity, private routing and higher reliability than internet-based VPN alone. | ExpressRoute traffic is not encrypted by default. Add IPsec VPN over ExpressRoute if encryption is required. |
| **Virtual WAN** | Managed hub-based connectivity for branches, remote users and VNets. | Many sites or regions need centrally managed connectivity and transit. | Understand hub, gateway, routing-intent and security-provider requirements. |

**Exam signals**

- “Encrypted connection over the internet” → Site-to-Site VPN.
- “Individual remote user/client connection” → Point-to-Site VPN.
- “Private dedicated connectivity, predictable performance” → ExpressRoute.
- “Many branches, global transit and managed hubs” → Virtual WAN.
- “ExpressRoute must also be encrypted” → add an encryption solution; do not assume the private circuit encrypts traffic.

ExpressRoute and VPN can be deployed together for resilience or an encrypted overlay.

Microsoft Learn: [VPN Gateway](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpngateways), [ExpressRoute overview](https://learn.microsoft.com/azure/expressroute/expressroute-introduction), [ExpressRoute encryption](https://learn.microsoft.com/azure/expressroute/expressroute-about-encryption).

### VPN Gateway design details

- **Route-based** gateways are required for point-to-site, active-active, BGP, coexistence with ExpressRoute and multiple tunnels. **Policy-based** is a legacy option on the Basic SKU with a single tunnel.
- **Active-standby** (default) has one active instance; failover takes seconds for planned events and up to a minute or two for unplanned ones. **Active-active** runs two instances with two public IPs and tunnels to both; use it when the brief stresses gateway availability.
- A **local network gateway** represents the on-premises device and its address ranges.
- **BGP** exchanges routes dynamically and is needed for transit between ExpressRoute and VPN and for multi-path designs.
- NAT rules on the gateway handle overlapping on-premises address ranges.

Point-to-site choices:

| Protocol | Clients | Notes |
|---|---|---|
| **OpenVPN** | Windows, macOS, Linux, mobile | TLS on 443; required for Microsoft Entra authentication |
| **IKEv2** | Windows, macOS, Linux | Standards-based IPsec |
| **SSTP** | Windows only | TLS on 443; 128 connections maximum |

| Authentication | Use when |
|---|---|
| **Certificate** | Simple; you manage client certificates |
| **Microsoft Entra ID** | Want user sign-in, MFA and Conditional Access. OpenVPN only. |
| **RADIUS** | Integrate with AD DS through NPS or another RADIUS server |

Gateway SKU limits are in [17 – VPN Gateway SKUs](17-service-tier-comparisons.md#vpn-gateway-skus).

### ExpressRoute features and resilience

ExpressRoute provides private Layer 3 connectivity through a connectivity provider and uses BGP for dynamic route exchange. The circuit has redundant connections to Microsoft edge routers at the peering location, but this does not remove every customer-side or provider-side single point of failure.

- **ExpressRoute Premium add-on:** expands reachability across geopolitical regions and increases route limits; consider it when the design needs global connectivity beyond the local geopolitical region.
- **ExpressRoute Local:** connects to an Azure region near the peering location; data transfer within the applicable local region is included in the port charge, subject to the Local SKU rules.
- **Global Reach:** connects on-premises networks through ExpressRoute circuits, enabling site-to-site connectivity over Microsoft's network.
- **FastPath:** bypasses the virtual network gateway for supported traffic paths to improve data-path performance; check topology, feature and region prerequisites.
- **Resilience:** a circuit has redundant Microsoft-side links at a peering location. For maximum resiliency, use circuits at two distinct peering locations and ensure provider/customer edge diversity. A VPN can be a separate backup path, but route preference and failover must be designed and tested.

More ExpressRoute detail:
- **Connectivity models:** through a provider (cloud exchange colocation, point-to-point Ethernet, any-to-any IP VPN), or **ExpressRoute Direct**, which gives you dedicated 10 or 100 Gbps port pairs on Microsoft's routers.
- **Peerings:** *private peering* reaches VNets through a gateway using private addresses. *Microsoft peering* reaches Microsoft 365 and Azure public endpoints using public addresses and route filters; it needs no gateway. Public peering is retired.
- **Circuit SKUs** (Local, Standard, Premium) and data plans are in [17](17-service-tier-comparisons.md#expressroute-circuit-skus).
- **Resiliency levels:** *Maximum* is two circuits in two different peering locations. *High* (ExpressRoute Metro) is one circuit across two sites in one metro. *Standard* is one circuit at one site, which still has two links.
- **Encryption:** MACsec encrypts the physical links between your edge and Microsoft's, on ExpressRoute Direct only. IPsec is a site-to-site VPN run over the circuit for end-to-end encryption.
- **Coexistence:** ExpressRoute and VPN gateways share the `GatewaySubnet`. With both connected, Azure prefers ExpressRoute for the same prefix, so VPN works as automatic backup.
- **BFD** speeds up link-failure detection on the BGP sessions.

ExpressRoute is private connectivity, not encryption by default. If encryption is mandatory, design an additional supported encryption layer (for example, IPsec over ExpressRoute where appropriate).

[ExpressRoute overview and features](https://learn.microsoft.com/azure/expressroute/expressroute-introduction) · [ExpressRoute FastPath](https://learn.microsoft.com/azure/expressroute/about-fastpath).

## 4. Private access to Azure services

### Private Link / private endpoints vs service endpoints

| Feature | Private Endpoint (Private Link) | Service Endpoint |
|---|---|---|
| Service access | Service is represented by a private IP in your VNet. | VNet identity is extended to the service over its public endpoint. |
| DNS | Usually requires private DNS configuration for the service FQDN. | Normally continues to use the service's public DNS name. |
| Network path | Traffic stays on the Microsoft backbone; no public IP is needed for the private connection. | Traffic uses the Azure backbone, but the service endpoint itself remains public. |
| Scope | Connects to a specific supported resource instance. | Enables a subnet to reach supported service types, subject to service firewall rules. |
| Use | Prefer when private IP connectivity, resource-level access and reduced public exposure are required. | Use when Private Link is unavailable or a service-specific design calls for it. |

A private endpoint does not automatically disable the service's public network access. After validating private connectivity, disable public access or restrict it according to the service's capabilities and policy. Also plan private DNS zone links and name resolution for on-premises and peered networks.

**Private DNS:** Azure Private DNS zones provide name resolution within linked VNets. For hybrid designs, Azure DNS Private Resolver can provide inbound and outbound DNS endpoints so on-premises DNS and Azure private zones can resolve each other's names without managing DNS forwarder VMs.

**Bastion:** provides browser/client-based RDP and SSH access to VMs over their private IPs without exposing VM public IPs or opening inbound management ports to the internet.

**NAT Gateway:** provides scalable outbound internet connectivity for subnet resources and helps manage SNAT port exhaustion. It does not provide inbound connectivity and is not a firewall. Use Azure Firewall when central outbound inspection and policy enforcement are required.

Microsoft Learn: [Private Link and private endpoints](https://learn.microsoft.com/azure/private-link/private-link-overview), [Private DNS](https://learn.microsoft.com/azure/dns/private-dns-overview), [DNS Private Resolver](https://learn.microsoft.com/azure/dns/dns-private-resolver-overview), [Azure Bastion](https://learn.microsoft.com/azure/bastion/bastion-overview), [NAT Gateway](https://learn.microsoft.com/azure/nat-gateway/nat-overview).

More on Private Link:
- A private endpoint targets one **sub-resource**. A storage account needs separate endpoints for blob, file, dfs, queue and table.
- Each service has its own private DNS zone, for example `privatelink.blob.core.windows.net`, `privatelink.database.windows.net`, `privatelink.vaultcore.azure.net`, `privatelink.azurewebsites.net`.
- NSGs and route tables apply to private endpoints only when **network policies** are enabled on the subnet.
- The endpoint can be in a different region or tenant from the resource. Connections are auto-approved if you have rights on the resource, otherwise the owner approves.
- **Private Link service** is the provider side: you publish your own service, behind a Standard Load Balancer, for consumers to reach through private endpoints in their VNets. No peering is needed and address spaces may overlap.
- **Service endpoints** are free and simple but cannot be used from on-premises. A **service endpoint policy** restricts a subnet to named storage accounts, which limits exfiltration.
- A **network security perimeter** groups PaaS resources that sit outside VNets, allows traffic among them and applies inbound and outbound rules to everything else.

### Hybrid DNS and Azure DNS Private Resolver

Private Endpoint connectivity depends on DNS. A route to the private IP is not enough if clients resolve the public service endpoint.

Use **Azure Private DNS zones** for private endpoint name resolution. Link the relevant `privatelink.*` zone to each VNet that needs to resolve the endpoint, or use a central DNS design.

For hybrid resolution, Azure DNS Private Resolver avoids the need to operate DNS forwarder VMs:

| Component | Direction | Purpose |
|---|---|---|
| **Inbound endpoint** | On-premises / external DNS → Azure | Provides a private IP that on-premises DNS can use as a conditional forwarder; Azure DNS resolves linked private zones |
| **Outbound endpoint** | Azure → on-premises / external DNS | Allows Azure workloads to resolve custom domains using forwarding rules |
| **DNS forwarding ruleset** | Applied to linked VNets | Maps domain suffixes to target DNS servers and outbound endpoint |

Typical hybrid setup:
1. Deploy the resolver in a hub VNet.
2. Create inbound and/or outbound endpoints in their own dedicated subnets.
3. Link private DNS zones to the VNets that need to resolve them.
4. For on-premises-to-Azure resolution, configure conditional forwarding on on-premises DNS to the resolver's inbound endpoint IP.
5. For Azure-to-on-premises resolution, create forwarding rules for on-premises domain suffixes and link the ruleset to the required VNets.
6. Test name resolution from on-premises, hub and spoke networks.

A VNet linked to a forwarding ruleset does not need to be peered with the resolver VNet. Avoid forwarding a private-zone query back to the same inbound endpoint through a ruleset linked to that resolver VNet; this can create a DNS loop.

**Exam trap:** private DNS zone links, VNet peering and DNS forwarding are separate concerns. Peering alone does not make a private DNS zone resolvable.

Learn more: [Azure DNS Private Resolver](https://learn.microsoft.com/azure/dns/dns-private-resolver-overview) · [Endpoints and rulesets](https://learn.microsoft.com/azure/dns/private-resolver-endpoints-rulesets).

## 5. Routing and network traffic control

- **System routes:** Azure provides default routes for VNet, peered networks, internet and other destinations.
- **User-defined routes (UDRs):** override or supplement system routes to direct traffic through a virtual appliance, firewall, VPN gateway or other next hop.
- **BGP:** dynamically exchanges routes between supported gateways and network devices. Useful for hybrid networks with changing or numerous prefixes.
- **Azure Route Server:** simplifies dynamic route exchange between network virtual appliances and Azure VPN/ExpressRoute gateways; it is not itself a packet-forwarding appliance.
- **Forced tunnelling:** routes outbound internet-bound traffic through on-premises or a central security appliance for inspection. Check that required Azure platform traffic and service dependencies remain reachable.

When a scenario requires all spoke egress to be inspected, a typical design is a hub firewall plus UDRs in the spokes. Peering alone does not send traffic through the firewall.

For troubleshooting, use Network Watcher tools such as Connection troubleshoot, IP flow verify, effective security rules, next hop and packet capture. Network Watcher helps diagnose connectivity; it does not replace NSGs, firewalls or route design.

Microsoft Learn: [Virtual network traffic routing](https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview), [Azure Route Server](https://learn.microsoft.com/azure/route-server/overview), [Network Watcher](https://learn.microsoft.com/azure/network-watcher/network-watcher-monitoring-overview).

## 6. Select the right load-balancing and traffic-routing service

| Service | Layer / scope | What it does | Choose it when |
|---|---|---|---|
| **Azure Load Balancer** | Layer 4, regional or cross-region (Global tier) | TCP/UDP load balancing for public or internal endpoints; the Global tier distributes traffic across regional public load balancers from a static anycast IP (public frontend only; internal load balancers cannot be added to its backend pool). | Need transport-level distribution, including non-HTTP protocols; Global tier for cross-region L4 distribution. |
| **Application Gateway** | Layer 7, regional | HTTP(S) reverse proxy and load balancer; supports host/path routing, TLS termination and WAF integration. | Need regional web traffic routing, path-based rules, private web front end or WAF. |
| **Azure Front Door** | Layer 7, global edge | Global HTTP(S) entry point with acceleration, routing, caching and WAF integration. | Need global web application delivery, edge routing, fast failover and content acceleration. Premium is required for Private Link connectivity to supported private origins; Standard does not provide this. |
| **Traffic Manager** | DNS-based, global | Returns DNS responses that direct clients to selected endpoints using routing methods and health checks. | Need DNS-level distribution across Azure or external endpoints, including non-HTTP services. |

**Do not confuse the services:**

- Global HTTP(S) application with edge acceleration → Front Door.
- Regional HTTP(S) application with path-based routing → Application Gateway.
- TCP/UDP application or internal service → Load Balancer.
- DNS-based global endpoint selection, including non-web endpoints → Traffic Manager.

Front Door and Application Gateway can be combined: Front Door provides global entry and regional selection; Application Gateway provides regional Layer 7 routing and WAF controls. Use this only when both scopes are needed.

Traffic Manager changes DNS answers, not the packets themselves. Client and resolver DNS caching affect failover time. It is not a reverse proxy and does not provide TLS termination or HTTP content routing.

Microsoft Learn: [Load balancing options](https://learn.microsoft.com/azure/architecture/guide/technology-choices/load-balancing-overview), [Application Gateway](https://learn.microsoft.com/azure/application-gateway/overview), [Azure Front Door](https://learn.microsoft.com/azure/frontdoor/front-door-overview), [Traffic Manager](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-overview).

### Load Balancer, Application Gateway and Front Door details

**Load Balancer**
- Standard is the only current SKU: zone-redundant or zonal frontends, closed to inbound traffic until an NSG allows it, 99.99% SLA. Basic is retired.
- **HA ports** on an internal load balancer balance all ports and protocols at once. Use it in front of network virtual appliances.
- **Floating IP** (direct server return) is needed for SQL availability group listeners.
- **Gateway Load Balancer** inserts third-party appliances transparently into the path of a public load balancer or public IP.
- Outbound rules give explicit SNAT; NAT Gateway is preferred and takes precedence when both exist.

**Application Gateway**
- Building blocks: frontend IP (public, private or both) → **listener** (basic, or multi-site by host name) → **rule** (basic, or path-based) → **backend settings** (port, protocol, affinity, host override) → **backend pool** (VMs, scale sets, IPs, FQDNs, App Service), with health probes.
- Rewrite rules change headers and URLs. Redirect rules send HTTP to HTTPS.
- Autoscaling sets minimum and maximum instance counts. The v2 SKU uses a static VIP and supports zonal or zone-redundant deployment; zone redundancy depends on the selected deployment configuration and region.
- The subnet holds only application gateways. For deployments without Network Isolation, its NSG must allow the `GatewayManager` service tag on TCP ports 65200–65535 and the `AzureLoadBalancer` service tag. Network-isolated deployments have different, reduced NSG requirements.
- WAF policy scope, modes and SKUs are in [17 – Application Gateway](17-service-tier-comparisons.md#application-gateway).
- Application Gateway for Containers is the AKS-native variant.

**Front Door**
- An **origin group** holds origins with a priority (failover order) and a weight (traffic share), plus latency sensitivity and health probes. Failover is fast because Front Door proxies traffic; it does not wait for DNS.
- Lock an origin to Front Door with Private Link (Premium), or by allowing only the `AzureFrontDoor.Backend` service tag and checking the `X-Azure-FDID` header for your profile ID.
- The rules engine rewrites, redirects and overrides caching at the edge.
- Azure CDN classic from Microsoft retires on 30 September 2027; Front Door Standard is its successor.

### Front Door Standard vs Premium and Traffic Manager routing

- **Front Door Standard:** global HTTP(S) delivery, caching, rules engine and custom WAF rules. No managed WAF rule sets and no Private Link origins.
- **Front Door Premium:** adds managed WAF rule sets, bot protection, Private Link to origins and security reports. Choose it when the origin must stay private or managed rules are required at the edge.
- Front Door is global Layer 7 HTTP(S); it is not a general TCP/UDP load balancer. Front Door classic is scheduled for retirement on **31 March 2027**; use Standard or Premium for new designs.

Traffic Manager is DNS-based. Its six routing methods are:

| Method | Use |
|---|---|
| **Priority** | Primary endpoint with ordered failover endpoints |
| **Weighted** | Distribute DNS responses by configured weights, useful for staged rollout or traffic proportioning |
| **Performance** | Return the endpoint expected to provide lowest network latency based on routing measurements |
| **Geographic** | Map users' DNS query geography to specific endpoints for residency/localisation requirements |
| **Multivalue** | Return multiple healthy endpoints (with supported endpoint types) so the client can choose |
| **Subnet** | Map defined source IP address ranges to specific endpoints |

Traffic Manager endpoints are Azure endpoints, external endpoints (any public FQDN or IP) or **nested** profiles, which combine methods, for example performance routing to a region and then weighted routing inside it. Health probes use HTTP, HTTPS or TCP. Failover time is roughly the probe interval and tolerated failures plus the DNS TTL.

Traffic Manager returns DNS answers; clients connect directly to the returned endpoint. DNS caching and client resolver behaviour affect how quickly a change is observed.

[Front Door tiers and security](https://learn.microsoft.com/azure/frontdoor/secure-front-door) · [Private Link in Front Door Premium](https://learn.microsoft.com/azure/frontdoor/private-link) · [Traffic Manager routing methods](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-routing-methods) · [Cross-region Load Balancer](https://learn.microsoft.com/azure/load-balancer/cross-region-overview).

## 7. Network security services

| Service | Primary responsibility | Use it for |
|---|---|---|
| **NSG** | Stateful L3/L4 filtering at subnet or NIC. | Allow/deny traffic by source, destination, port and protocol. |
| **Azure Firewall** | Managed central network security service with L3-L7 filtering capabilities. | Centralised ingress/egress control, network and application rules, threat intelligence and (where configured/supported) IDPS/TLS inspection. |
| **Web Application Firewall (WAF)** | HTTP application-layer protection. | Detect/block common web attacks such as SQL injection and cross-site scripting on supported web entry points. |
| **DDoS Protection** | Mitigation of network-layer (L3/L4) DDoS attacks on public IPs. | Internet-facing workloads; choose IP Protection or Network Protection by scale and support needs. |
| **Azure Bastion** | Secure administrative access to VMs. | RDP/SSH without exposing VM public IPs. |

Use defence in depth: NSGs for subnet/NIC segmentation, Azure Firewall for central traffic inspection, WAF for HTTP exploits and DDoS Protection for network-layer attacks. These services solve different problems.

Avoid exposing RDP (3389) or SSH (22) directly to the internet. Prefer Bastion or controlled VPN access. Apply least-privilege rules and log denied/allowed traffic where operationally useful.

Microsoft Learn: [Azure network security](https://learn.microsoft.com/azure/networking/security/network-security), [Network security best practices](https://learn.microsoft.com/azure/security/fundamentals/network-best-practices).

### Azure Firewall policy and rule processing

- Configure the firewall with a **Firewall Policy**: rule collection groups contain rule collections, which contain rules. A child policy inherits a parent's rules, so a central team owns the base and application teams add to it.
- **Firewall Manager** applies policies across many firewalls, in hub VNets and in Virtual WAN secured hubs.
- **Processing order:** threat intelligence first, then DNAT rules, then network rules, then application rules. If a network rule matches, application rules are not evaluated.
- FQDNs in network rules need **DNS proxy** enabled, with client DNS pointed at the firewall.
- The firewall does not SNAT traffic to private (RFC 1918) destinations by default.
- Force spoke traffic through it with a `0.0.0.0/0` route to the firewall's private IP on each spoke subnet.
- Availability zones are chosen at deployment.

### DDoS Protection tiers

At no extra cost, **DDoS Infrastructure Protection** provides baseline, always-on protection for Azure services using public IP addresses; it requires no customer configuration. **DDoS IP Protection** is a paid per-public-IP tier for deployments that need the enhanced protection features. **DDoS Network Protection** is a paid plan associated with VNets and adds DDoS Rapid Response support, cost protection and a WAF discount. The comparison is in [17 – DDoS Protection](17-service-tier-comparisons.md#ddos-protection).

### Azure Bastion SKU selection

Azure Bastion provides browser-based RDP/SSH to VMs over private IP addresses. It removes the need for VM public IPs and direct inbound management ports.

The four SKUs (Developer, Basic, Standard, Premium) are compared in [17 – Azure Bastion](17-service-tier-comparisons.md#azure-bastion).

For Basic, Standard and public Premium deployments, create a dedicated `AzureBastionSubnet` with a prefix of **/26 or larger** and a Standard static public IP. Premium can use private-only deployment without a public IP. Developer uses shared infrastructure and does not use the dedicated subnet.

**Selection clues:** dev/test and one VM → Developer; basic production access → Basic; native client, IP connect, custom ports or scaling → Standard; session recording or no public IP on Bastion → Premium.

Bastion SKU upgrades are supported, but downgrading isn't.

Learn more: [Bastion SKU comparison](https://learn.microsoft.com/azure/bastion/bastion-sku-comparison) · [Bastion overview](https://learn.microsoft.com/azure/bastion/bastion-overview).

### Azure Firewall SKU selection

Basic, Standard and Premium are compared in [17 – Azure Firewall](17-service-tier-comparisons.md#azure-firewall). The shortcuts: Basic for small sites up to 250 Mbps with alert-only threat intelligence; Standard when you need DNS proxy, FQDNs in network rules, web categories or threat-intelligence deny; Premium for IDPS, TLS inspection or full URL filtering.

### Network Watcher: choose the diagnostic tool

| Tool | What it checks | Use it when |
|---|---|---|
| **IP flow verify** | Evaluates whether a packet with a specified 5-tuple (source/destination IP, source/destination port and protocol) is allowed or denied by NSG rules and AVNM security admin rules; identifies the matching rule | Need to know why a particular flow is allowed or denied |
| **Connection troubleshoot** | Tests end-to-end reachability between supported source and destination resources and reports path issues | Need to troubleshoot a connection between a VM, endpoint, FQDN or another supported target |
| **Connection Monitor** | Continuously tests connectivity and measures reachability, latency and packet loss | Need ongoing monitoring and alerts for hybrid or application network paths |
| **Effective security rules** | Shows the NSG rules actually applied to a VM NIC, including subnet/NIC NSGs | Need to inspect the combined rules affecting a VM |
| **Next hop** | Shows the next hop Azure selects for traffic to a destination IP | Suspect UDR, peering, gateway or routing issue |
| **Packet capture** | Captures actual packets to/from a VM NIC | Need packet-level evidence |
| **VNet flow logs** | Records IP flow metadata for traffic across a virtual network, including allow/deny decisions; evaluates NSG and AVNM security admin rules | Need ongoing traffic visibility, auditing and security investigation |
| **Traffic Analytics** | Aggregates and visualises flow-log data in Log Analytics, including traffic patterns, top talkers, open ports and geographic distribution | Need dashboards and analysis of network traffic patterns |

**Common traps:**
- Traffic Analytics is not the on-demand test for whether a specific packet is allowed or denied. Use **IP flow verify** for that question.
- For new deployments, use **VNet flow logs**. NSG flow logs stopped supporting new creation on 30 June 2025 and retire on 30 September 2027. Migrate existing NSG flow logs to VNet flow logs.
- VNet flow logs cover the whole VNet and evaluate AVNM security admin rules as well as NSG rules. NSG flow logs were scoped to NSGs at subnet/NIC level.

Learn more: [IP flow verify](https://learn.microsoft.com/azure/network-watcher/network-watcher-ip-flow-verify-overview) · [VNet flow logs](https://learn.microsoft.com/azure/network-watcher/vnet-flow-logs-overview) · [NSG flow log retirement](https://learn.microsoft.com/azure/network-watcher/nsg-flow-logs-overview) · [Traffic Analytics](https://learn.microsoft.com/azure/network-watcher/traffic-analytics) · [Connection Monitor](https://learn.microsoft.com/azure/network-watcher/connection-monitor-overview).

## 8. Azure Virtual Network Manager

Azure Virtual Network Manager (AVNM) centrally manages connectivity, security and routing across VNets at subscription or management-group scope.

Core objects:
- **Network groups:** collections of VNets, using static or dynamic membership.
- **Connectivity configurations:** define hub-and-spoke or mesh connectivity across network groups.
- **Security admin configurations:** apply centrally managed Allow, Always Allow or Deny rules to VNets in a network group.
- **Routing configurations:** centrally define common routing settings across VNets and subnets.
- **IPAM:** manage and allocate address spaces to avoid overlapping ranges.

**Security admin rules are evaluated before NSG rules.** The action matters:

| Action | Effect |
|---|---|
| **Deny** | Blocks the traffic; an NSG allow rule cannot override it |
| **Always Allow** | Allows the traffic and bypasses NSG evaluation for that flow |
| **Allow** | Permits traffic at the admin-rule layer, but NSGs can still deny it |

Use security admin rules for central guardrails that application teams must not override; use NSGs for more granular workload/subnet rules. AVNM is not a firewall and does not perform deep packet inspection.

Typical design:
1. Scope the network manager to the required management groups/subscriptions.
2. Create network groups and define membership.
3. Create connectivity, security admin and/or routing configurations.
4. Associate configurations with the intended network groups.
5. Deploy the configurations and validate effective connectivity/security behaviour.

Use VNet peering for a small number of manually managed VNets. Use AVNM when many VNets across subscriptions need consistent, centrally managed connectivity or security policy.

Learn more: [Azure Virtual Network Manager](https://learn.microsoft.com/azure/virtual-network-manager/overview) · [Security admin rules](https://learn.microsoft.com/azure/virtual-network-manager/concept-security-admins) · [AVNM limitations](https://learn.microsoft.com/azure/virtual-network-manager/concept-limitations).

## 9. Network performance and resilience considerations

- **Latency:** place dependent services close together where possible; avoid unnecessary inspection hops and cross-region calls on synchronous paths.
- **Throughput:** validate gateway, firewall, load balancer and appliance capacity. A high-bandwidth ExpressRoute circuit does not guarantee a single flow can use the full circuit capacity.
- **Availability:** consider zone-redundant gateway/firewall options where supported, redundant ExpressRoute circuits and diverse provider paths for critical hybrid connectivity.
- **Address planning:** reserve non-overlapping ranges for Azure regions, spokes, on-premises and future expansion. Leave room for service-required subnets.
- **Outbound connectivity:** new VNets created with current API versions (after 31 March 2026) have private subnets by default, with no implicit internet access. Give workloads an explicit path: NAT Gateway, a load balancer outbound rule, an instance public IP, or a route to a firewall. A NAT Gateway provides 64,512 SNAT ports per public IP, up to 16 IPs, and overrides the other methods on its subnet.
- **DNS:** treat name resolution as a dependency. Private endpoints can be reachable by IP but still fail by service name if private DNS records or forwarding are wrong.
- **Data transfer:** use private connectivity and appropriate region placement for large or latency-sensitive hybrid data flows. Validate actual service limits and network path performance rather than relying only on nominal circuit bandwidth.

## 10. Quick decision table

| Requirement in the scenario | Likely design choice |
|---|---|
| Multiple workload VNets need shared firewall, DNS and hybrid connectivity | Hub-and-spoke |
| Large branch network needs managed global transit | Azure Virtual WAN |
| Private, predictable on-premises connectivity | ExpressRoute |
| Encrypted site connection over internet | Site-to-Site VPN Gateway |
| Remote employee connects from an individual device | Point-to-Site VPN |
| PaaS service must be reachable using a private IP | Private Endpoint / Private Link |
| Subnet needs access to supported PaaS service without private endpoint | Service Endpoint, if the requirement fits |
| Central outbound inspection and FQDN/network rules | Azure Firewall |
| Filter traffic between subnets/VMs by IP, port and protocol | NSG; ASG for role-based grouping |
| Global HTTP(S) entry, acceleration and failover | Azure Front Door |
| Regional HTTP(S) path/host routing and WAF | Application Gateway |
| Regional TCP/UDP load balancing | Azure Load Balancer |
| Global DNS-based endpoint selection | Traffic Manager |
| Private VM administration without public VM IP | Azure Bastion |
| Scalable outbound SNAT for subnet resources | NAT Gateway |

## 11. Common AZ-305 traps

- **VNet peering is non-transitive.** A hub-and-spoke diagram does not automatically provide spoke-to-spoke connectivity or firewall inspection.
- **ExpressRoute is private, not encrypted by default.** Add an encryption layer if the requirement explicitly says encrypted.
- **Private Endpoint and Service Endpoint are not equivalent.** Private Endpoint gives the service a private IP in the VNet; Service Endpoint extends subnet identity to a public service endpoint.
- **Private Endpoint does not automatically disable public access.** Configure the target service's public network access separately.
- **Traffic Manager is DNS-based.** It is not an HTTP proxy, and DNS caching influences failover.
- **Front Door is global and Layer 7; Application Gateway is regional and Layer 7; Load Balancer is Layer 4.**
- **WAF does not replace Azure Firewall or DDoS Protection.** It protects HTTP applications from web exploits, not all network traffic or volumetric attacks.
- **NAT Gateway is outbound only.** It is not a firewall or inbound load balancer.
- **Azure Route Server exchanges routes; it does not forward user traffic.**
- **Bastion removes the need for VM public IPs for RDP/SSH access, but it does not replace network segmentation.**

Related notes: [Identity and Access Design](02-identity-and-access-design.md), [Logging and Monitoring Design](04-logging-and-monitoring-design.md), [High Availability Design](09-high-availability-design.md), [Application Architecture Design](11-application-architecture-design.md).
