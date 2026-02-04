Learning objectives

Describe Azure regions, region pairs, and sovereign regions

Describe Availability Zones

Describe Azure datacenters

Describe Azure resources and Resource Groups

Describe subscriptions

Describe management groups

Describe the hierarchy of resource groups, subscriptions, and management groups



Use Azure CLI interactive mode - az interactive
Use BASH in the CLI - bash
Use PowerShell in the CLI - az version


Describe Azure physical infrastructure

1.Physical infrastructure
2.Regions
- There are also some global Azure services that don't require you to select a particular region, such as Microsoft Entra ID, Azure Traffic Manager, and Azure DNS.
3.Availability Zones

Availability zones are primarily for VMs, managed disks, load balancers, and SQL databases. Azure services that support availability zones fall into three categories:

- Zonal services: You pin the resource to a specific zone (for example, VMs, managed disks, IP addresses).
- Zone-redundant services: The platform replicates automatically across zones
- Non-regional services: Services are always available from Azure geographies and are resilient to zone-wide outages as well as region-wide outages.

![Availability Zone](Availability-zone.png)

4. Region pairs (Multi-Region)
![Region Pairs](Region-Pairs.png)

5.Sovereign Regions
In addition to regular regions, Azure also has sovereign regions. Sovereign regions are instances of Azure that are isolated from the main instance of Azure. You may need to use a sovereign region for compliance or legal purposes.

Azure sovereign regions include:

- US DoD Central, US Gov Virginia, US Gov Iowa and more: These regions are physical and logical network-isolated instances of Azure for U.S. government agencies and partners. 

- China East, China North, and more: These regions are available through a unique partnership between Microsoft and 21Vianet, whereby Microsoft doesn't directly maintain the datacenters.

5.Azure subscriptions

![alt text](Azure_Subscriptions.png)


There are two types of subscription boundaries that you can use:

- Billing Boundary
- Access control boundary

Azure management groups [ same like AWS OU - organizing multiple acocunts in one ou]
 - All subscriptions within a management group automatically inherit the conditions applied to the management group, the same way that resource groups inherit settings from subscriptions and resources inherit from resource groups.
 
 ![alt text](Azure-management-groups.png)



 #############################


 1. How many resource groups can a resource be in at the same time?

- One [ correct ]
- Two
- Three

2. What happens to the resources within a resource group when an action or setting at the Resource Group level is applied?

- Current resources inherit the setting, but future resources don't.
- Future resources inherit the setting, but current ones don't.
- The setting is applied to current and future resources. [correct]

3. What Azure feature replicates resources across regions that are at least 300 miles away from each other?

- Region pairs [ correct ]
- Availability Zones
- Sovereign regions

![Quiz](describe-core-architectural-components-of-azure.png)