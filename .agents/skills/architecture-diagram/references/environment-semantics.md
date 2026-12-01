# Deployment environment semantics

Show only the administrative, physical, network, or hosted service boundaries that answer the view's question. Use separate labels or views when those boundaries cross. Check current behavior and feature-specific placement with authoritative documentation when they affect the diagram. Use the following sections only when the corresponding environment or platform is part of the design.

## Azure

- Distinguish Microsoft Entra tenant, management group, subscription, and resource group from region and VNet/subnet placement. A resource group expresses management scope. It can contain resources in several regions and conveys no network perimeter.
- Keep managed PaaS services in their documented service scope. If the design includes a private endpoint, place the endpoint in its confirmed subnet and show the target service separately. Include DNS, identity, or public access settings only when established by the design.

[Azure management scopes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview) · [Azure private access to PaaS](https://learn.microsoft.com/en-us/azure/networking/design-guide/private-platform-as-a-service)

## AWS

- Distinguish organization, organizational unit, and account from Region, Availability Zone (AZ), VPC, and subnet. A VPC spans a Region and can use multiple AZs. A subnet occupies one AZ. Label the scope of global, regional, or zonal resources when it matters.
- Place S3 buckets outside VPC and subnet boundaries. Show a confirmed S3 gateway endpoint and its route-table association in the VPC scope when the network view needs that relationship. Treat interface endpoints according to their actual subnet placement. Show gateways, routes, security groups, and cross-account access at the level the design supports.

[AWS subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) · [Amazon S3 gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

## On-premises and hybrid

- Distinguish sites and data centers, physical and virtual runtime, organizational ownership, and network and trust zones. Use labels for VLANs and IP subnets that reflect their separate roles. A firewall, routed hop, VPN, or dedicated circuit expresses a different relationship.
- Show each confirmed circuit or tunnel termination. Label its direction and distinguish link reachability from workload traffic. Show encryption, routing, or failover only with evidence.

## Microsoft Fabric

- In Fabric, group items by confirmed workspace. Show workspace capacity assignment as a relationship or label when known. Treat items such as pipelines, notebooks, and lakehouses as Fabric items. Show OneLake as the shared storage layer where relevant. Include paths, shortcuts, copies, or access routes only when confirmed. Keep Azure resource and network scopes separate from Fabric workspace scope.

[Microsoft Fabric overview](https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview) · [Fabric workspaces](https://learn.microsoft.com/en-us/fabric/fundamentals/workspaces) · [OneLake overview](https://learn.microsoft.com/en-us/fabric/onelake/onelake-overview)
