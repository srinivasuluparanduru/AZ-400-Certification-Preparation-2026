Virtual machine scale sets 
 - Virtual machine scale sets let you create and manage a group of identical, load-balanced VMs.

Virtual machine availability sets
 - Virtual machine availability sets are another tool to help you build a more resilient, highly available environment.

Azure Virtual Networking
 - Isolation and segmentation
 - Internet communications
 - Communicate between Azure resources
 - Communicate with on-premises resources
     - Point-to-site virtual private network connections are from a computer outside your organization back into your corporate network
     - Site-to-site virtual private networks link your on-premises VPN device or gateway to the Azure VPN gateway in a virtual network. 
     - Azure ExpressRoute provides a dedicated private connectivity to Azure that doesn't travel over the internet.
 - Route network traffic
     - Azure routes traffic between subnets on any connected virtual networks, on-premises networks, and the internet
 - Filter network traffic
     - Network security groups are Azure resources that can contain multiple inbound and outbound security rules. 
     - Network virtual appliances are specialized VMs that can be compared to a hardened network appliance. 
 - Connect virtual networks
     - You can link virtual networks together by using virtual network peering. Peering allows two virtual networks to connect directly to each other.

Labs:

Exercise - Create an Azure Virtual Machine and Configure network access

- https://learn.microsoft.com/en-gb/training/modules/describe-azure-compute-networking-services/9-exercise-configure-network-access

- https://microsoftlearning.github.io/AZ-900-Microsoft-Azure-Fundamentals/Instructions/Labs/03-exercise-create-azure-virtual-machine.html


- VPN gateways
A VPN gateway is a type of virtual network gateway. Azure VPN Gateway instances are deployed in a dedicated subnet of the virtual network and enable the following connectivity:

Connect on-premises datacenters to virtual networks through a site-to-site connection.
Connect individual devices to virtual networks through a point-to-site connection.
Connect virtual networks to other virtual networks through a network-to-network connection.


- When setting up a VPN gateway, you must specify the type of VPN - either policy-based or route-based.
- Policy-based VPN gateways specify statically the IP address of packets that should be encrypted through each tunnel. 
- In Route-based gateways, IPSec tunnels are modeled as a network interface or virtual tunnel interface


- High-availability scenarios
  - Active/standby
  - Active/active
  - ExpressRoute failover
  - Zone-redundant gateways : In regions that support availability zones, VPN gateways and ExpressRoute gateways can be deployed in a zone-redundant configuration.

Describe Azure ExpressRoute
Azure ExpressRoute lets you extend your on-premises networks into the Microsoft cloud over a private connection, with the help of a connectivity provider. This connection is called an ExpressRoute Circuit. 
- ExpressRoute connections don't go over the public Internet

<b>Features and benefits of ExpressRoute<b>
There are several benefits to using ExpressRoute as the connection service between Azure and on-premises networks.

- Connectivity to Microsoft cloud services across all regions in the geopolitical region.
- Global connectivity to Microsoft services across all regions with the ExpressRoute Global Reach.
- Dynamic routing between your network and Microsoft via Border Gateway Protocol (BGP).
Built-in redundancy in every peering location for higher reliability.



Describe Azure DNS
##################
Azure DNS is a hosting service for DNS domains that provides name resolution by using Microsoft Azure infrastructure.

Benefits of Azure DNS
########################
Azure DNS uses the scope and scale of Microsoft Azure to provide numerous benefits, including:

Reliability and performance
Security
Ease of Use
Customizable virtual networks
Alias records

Customizable virtual networks with private domains
Azure DNS also supports private DNS domains. This feature allows you to use your own custom domain names in your private virtual networks, rather than being stuck with the Azure-provided names.



![alt text](2-describe-azure-compute-networking-services.png)


Extra Resources:

https://learn.microsoft.com/en-us/training/modules/host-a-web-app-with-azure-app-service/

https://learn.microsoft.com/en-us/training/paths/intro-to-azure-network-foundation-services/

