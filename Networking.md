# Vnet - Virtual Network

* Vnet : a private virtual network space, defined by ipv4 or ipv6 address ranges .
* a Vnet can span multiple subnets within a given region. But creating it you have to give a subnet. 
* Only in one region and for one subscription. One subscription can have multiple Vnet
* Within a vnet , it is very easy to move networking devices between subnets, but not outside the Vnet
* Subnets : spaces within VNets which adds further isolation
* IPv4 supports subnets from /2 to /29, where as IPv6 supports /64 subnets
* each virtual network that you connect to another virtual network or on-premises network must have a unique address space. irrespective of they are in same resource group
* DNS comes with a vnet, but custom DNS can also be configured (per VNet or NIC). 
* Azure VNets supports all L3 and L4 protocols like TCP/UDP/ICMP traffic. But does not support Multicast,DHCP,broadcast , GRE (Generic Routing Encapsulation) blocked  . 
* Vlans which are L2 are not supported. Because all Azure network VNet are software defined networking 
* By default - all subnets between vnets are connected, all calls outside across internet is added 
* If VNets need to communicate still need to peer both virtual networks even if they are in the same resource group.
* Virtual networks deployed in a single resource group must have unique names.

## Ip Addressing

### Private IP Addressing

* Each subnet is assigned a CIDR block of addresses, etc 172.16.0.0/24, _**always 5 addresses are reserved**_
* * 1st is the network address i.e if CIDR is 172.16.0.0/24, the first address is 172.16.0.0 is network address, used to identify the network 
* * 2nd address is default gateway, i.e 172.16.0.1- default gateway is the gateway used to route network calls out of this vnet  
* * 3rd address is default DNS, 172.16.0.2
* * 4th address is reserve , 172.16.0.3
* * 5th is the broadcast address, 172.16.0.255, used to broadcast messages to all Ips of the subnet

When configuring subnets as mentioned above, a range from the vnet range is assigned to each subnet. 
* The resources within a subnet has their own private ips, though how each resource is assigned a subnet depends on the resource
* * A VM will have an associated NIC (Network Interface Card) which is assigned an IP
* * A load Balancer can have an PI assigned
* * Address Allocation can be static or dynamic but cannot be assigned/reserved in advance 

<img width="408" height="558" alt="image" src="https://github.com/user-attachments/assets/63a51ca7-36da-4cac-b013-37118bff0e4f" />


### Public IP Addressing

* A resource called Public IP has to be created for all inbound calls. 
  * Basic - All inbound connectivity is allowed, being deprecated in 2025. 
  * Standard - Only configured inbound connectivity is allowed, which protocols, which ports, etc
* We can only give static ip address to Public IP, and that has to be from the pool that Azure provides
* If needed can be assigned from a _Public IP Prefix_  or Custom IP address Prefix (BYOIP)
* For outbound calls VNET by default provides outbound internet calls
* Public Load Balancer - SNAT - _**Source Network Address Translation**_ can be configured for all outbound calls which translates the private ip and maps all outbound calls with the Public IP resource. This is the default option that Azure does for any outbound call anyway. When VMs in a subnet initiate outbound connections, Azure uses ephemeral public IPs from the datacenter pool and SNAT ports to map private IPs to public endpoints.
  * Port Exhaustion: Each VM is allocated a limited number of SNAT ports. High-volume outbound connections can quickly exhaust available ports, leading to dropped connections.
  * Best for small workloads or low outbound connection volumes.
  * No control over public IP: You cannot specify or reserve the public IP address used for outbound traffic.
* NAT Gateway - it is resource within the subnet and calls goes via the Gateway to the Public IP Resource.  NAT Gateway provides predictable, high-performance outbound internet access.
  * Supports thousands of concurrent connections per public IP, with automatic port management. Great for high-volume workloads
  * assign static public IPs, which is useful for whitelisting or compliance.

## NSG - Network Security Groups

* NSGs allow us to provide checks in place to secure the existing routes that are present in Azure
* NSGs can be applied at subnet level or at the resource level, like for VM at the NIC level. For all deny rules, The NSG at subnet takes pref for inbound traffic, similarly NSG at VM level takes pref during outbound. 
* it contains a set of inbound and outbound rules, which traffic to allow or deny
* The rules provide a lot of granularity, like source, destination, action, seq No (lower the sequence higher the precedence)
* few of the rules are default as soon as they are created, like deny all inbound with very high seq so that it can be overridden if needed
* as soon as deny is reached, due to lower precedence or at subnet (inbound) or VM/NIC, that it it does not check any other rule
* NSGs are stateful, if allow for outbound traffic , the response is also allowed

All rules on NSG similar between AWS and Azure
 
<img width="1820" height="795" alt="image" src="https://github.com/user-attachments/assets/aba825bf-d08e-4a09-a1c0-019e58e1aa29" />

* **Service Tags** can be used to create rules both inbound and outbounds when we do not know or there are many ip addresses for Azure managed services like SqlMi or Storage Services. Labels like SQL.UsEast can be used as outbound destination and Microsoft uses to manage the rules by pointing to Ips
* **Application Security Groups** are very similar to Service Tags but instead of labels for microsoft provided services, these labels are for applications tagged with a label, like AZWebServers where these labels are given to all VMs or VMSS, or our services


## VPN Gateway

* A VPN Gateway is a virtual network Gateway used to send encrypted traffic between VNet and on premises. 
* A vnet can have only one VPN Gateway. There can be multiple connections to the VPN Gateway but all connections share the bandwidth allocated to the gateway. 
* Multiple config for the gateway available
* * **P2S VPN - Point to Site** - connects a specific on prem device to a Virtual Network , these are encrypted. Only used for when few clients. How to configure see below [P2S Use Case](https://github.com/tatharoy/AzureCertifications/wiki/Networking#use-cases)
* * **S2S VPN - Site 2 site** - connects a network to Virtual Network. On premise to Azure network over IPSec, which is encrypted, both sides have gateways. not preferred since it is static and goes over public internet, uses the _IpSec/IKE VPN tunnel_
* * VNet to Vnet or VNet Peering – low latency, high bandwidth connection between resources across various virtual Networks.
* * Express route : another form of networking, which is private connection, uses express gateways. More secure. This is not a vpn connections but secured network not using the public internet
 
* Subnets span across all AZ, unlike AWS where subnet belongs to one AZ
* There is DMZ kind of subnet which has public Ips. **DMZ is Demilitarized Zone**.A DMZ is a network segment that acts as a buffer zone between an organization's internal network and external networks, such as the internet. It is designed to enhance security by isolating public-facing services from sensitive internal systems.  

## Access/ Connections

* By default Azure provides VMs, within a Vnet can access the internet. This is achieved via SNAT  (Source Network Address Translation). It modifies the source Ip of the outbound traffic, this can be achieved by public VM ip (not recommended), Azure load balancers, ALB  or Azure NAT Gateway
* ALB uses SNAT to translate the private IP of VMs to public
* Azure NAT Gateway - a more scalable and reliable solution for load balancers. it should be used for large scale deployments with high outbound traffic, this is better than the default SNAT provided by ALB
* SNAT ports : each VM is allocated a set of SNAT ports which are used to translate private IP of VM to public 

### Load Balancers

* Traffic Manager – DNS Based traffic load balancer , distributes traffic across global azure regions. It is used for service endpoints based on traffic routing method and health of endpoints . The traffic manager does not know the body of request just forwards
* Azure Front Door – also operates at global level , works at layer 7 . users http body or hedear to route .lets you define , manage, monitor global routing of webtraffic for best performance and high availability
* Azure Application Gateway : web traffic load balancer to manage traffic at layer 7, distributes traffic on incoming request like http headers, cookies etc . The difference between front door is this is regional and not global . had 4 tiers Standard, Standard V2, WAF (Web application firewall to protect against SQL injection etc) and WAF V2. App gateway can provide Load balancing for azure, non azure , on prem services
* Azure Load Balancer: load balancer at region level but uses layer 4. it can be public or private 

<img width="1297" alt="Screenshot 2025-03-29 at 9 59 29 PM" src="https://github.com/user-attachments/assets/00e6bdaf-c20f-4d4b-a375-ed87abaad9d3" />

## Connecting multiple Vnets or On Premise
 
* Peering involved connecting multiple vnets
* Peering is better than other options of connecting vnets via expressroute  , that has the problem of latency because even though the vnets may be in same region, same AZ, expressroute hub may be in another location and the traffic has to flow through the expressroute hub
* Another option may be site to site vpn , but even then since vpn does encryption via IPSEC that is expensive on throughput 
* one can enable peering between multiple vnets, but those are not transitive i.e if vnet1 is peered to vnet2, and vnet2 to vnet3, vnet1 is not auto connected vnet3
* vnets peering can cross across regions and subscriptions . Vnet peering cannot work for overlapping ipaddress

In network, only public Ips are charged not Vnets, NSG  or route tables
for on premise connections , we can have
 

* * Express Route Private Peering - connects an on premise to a virtual network via peering (location) via express route gateway. Not encrypted, but it's a private network anyway. It leverages a local circuit (also known as meet me location)which is very close to the on premise data center which then connects to Azure backbone network. 
* * there are many data providers which can help connect your local datacenter to the closet meet me location. 
* * standard express route: one can only connect to regions in your geographical proximity
* * premium ExpressRoute: premium one can connect to other regions too, i.e global regions 
* * local: only to local region   

| Feature                    | Standard ExpressRoute              | Premium ExpressRoute              | Local ExpressRoute                |
|----------------------------|------------------------------------|-----------------------------------|-----------------------------------|
| **Geographical Reach**      | Regional (same country)           | Global (multiple countries)       | Local (within the same metro area)|
| **Circuit Locations**       | Limited to specific regions       | Available in all supported regions| Local connections within the same region|
| **Cross-Premises Connectivity**| Yes                           | Yes                               | No                                |
| **Support for Virtual Network** | Yes                         | Yes                               | Yes                               |
| **Global Reach**            | No                                | Yes                               | No                                |
| **Data Residency**          | Restricted to region              | Global data residency options     | Restricted to the local region    |
| **Peering Locations**       | Single region peering location    | Multiple regions peering locations| Local region peering location     |
| **Redundancy and SLA**      | 99.9% SLA for availability        | 99.9% SLA for availability        | 99.9% SLA for availability        |
| **Data Transfer Charges**   | Higher cost                       | Higher cost                       | Lower cost for local traffic      |
| **Connection Type**         | Layer 2 VPN                        | Layer 2 VPN and Layer 3 VPN       | Layer 2 VPN only                  |
| **Supported Use Cases**     | Suitable for regional connections  | Suitable for global enterprises  | Suitable for local connections within a metro area|
| **Bandwidth Options**       | 50 Mbps to 10 Gbps                | 50 Mbps to 10 Gbps                | 50 Mbps to 10 Gbps                |
| **Peering Types Supported** | Private, Public, Microsoft        | Private, Public, Microsoft        | Private                           |
| **Ingress Pricing**         | Typically free (varies by region) | Typically free (varies by region) | Typically free (varies by region) |
| **Egress Pricing**          | Higher cost (varies by region)    | Higher cost (varies by region)    | Lower cost (varies by region)     |
| **Data Transfer Rates**     | Typically charged per GB for egress| Typically charged per GB for egress| Typically charged per GB for egress|
| **Pricing for Egress Traffic**| Approximately $0.02 to $0.10 per GB (varies by region) | Approximately $0.02 to $0.10 per GB (varies by region) | Approximately $0.01 to $0.05 per GB (varies by region) |

 
 
 
## Network Security  
 
* To control the flow of traffic between and internal of vnet, we can use 

* NSG – network security group . all based on layer 4, understand tcp protocols. NSG can be applied only at the subnet or Network Interface level but not both. NSG cannot be applied at Vnet level
* Application security group :   enable you to configure network security as a natural extension of an application’s structure, allowing you to group virtual machines and define network security policies based on those groups. You can reuse your security policy at scale without manual maintenance of explicit IP addresses. The platform handles the complexity of explicit IP addresses and multiple rule sets, allowing you to focus on your business logic.  The rules that specify an application security group as the source or destination are only applied to the network interfaces that are members of the application security group. If the network interface is not a member of an application security group, the rule is not applied to the network interface, even though the network security group is associated with the subnet.      

<img width="910" alt="Screenshot 2025-03-29 at 10 24 01 PM" src="https://github.com/user-attachments/assets/b8112d1e-9b10-4861-9183-99680c000b66" />

## Azure Firewall 

 Azure Firewall is a cloud-native and intelligent network firewall security service that provides threat protection for your cloud workloads running in Azure. It is a fully stateful firewall as a service with built-in high availability and unrestricted cloud scalability. Azure Firewall is centrally managed and enforced, providing a consistent and robust security posture across your Azure Virtual Network (VNet) resources. Application layer 7 security , based on fully qualified domain names. You can define routes based on firewall. You can centrally create, enforce, and log application and network connectivity policies across subscriptions and virtual networks. Azure Firewall uses a static public IP address for your virtual network resources allowing outside firewalls to identify traffic originating from your virtual network. The service is fully integrated with Azure Monitor for logging and analytics.

<img width="640" alt="image" src="https://github.com/user-attachments/assets/22231718-f757-4f4c-b0c0-08cb635e1fdb" />


* The Azure Firewall service complements network security group functionality. Together, they provide better “defense-in-depth” network security. Network security groups provide distributed network layer traffic filtering to limit traffic to resources within virtual networks in each subscription. Azure Firewall is a fully stateful, centralized network firewall as-a-service, which provides network- and application-level protection across different subscriptions and virtual networks. it does not use IPSec protocol


Comes in 3 SKUs, Basic , Standard, Premium.

| Feature/Aspect                     | Azure Firewall Basic                                | Azure Firewall Standard                             | Azure Firewall Premium                              |
|------------------------------------|-----------------------------------------------------|----------------------------------------------------|----------------------------------------------------|
| **Description**                    | Entry-level firewall for small and medium-sized businesses. | Comprehensive firewall for most enterprise needs.   | Advanced firewall with enhanced security features. |
| **Target Use Case**                | Small to medium-sized businesses with basic security needs. | Enterprises requiring comprehensive network security. | Enterprises needing advanced threat protection and performance. |
| **Network Filtering**              | Yes                                                 | Yes                                                | Yes                                                |
| **Application Filtering**          | Limited                                             | Yes                                                | Yes                                                |
| **Threat Intelligence**            | No                                                  | Yes                                                | Yes                                                |
| **TLS Inspection**                 | No                                                  | No                                                 | Yes                                                |
| **IDPS (Intrusion Detection and Prevention System)** | No                                                  | No                                                 | Yes                                                |
| **URL Filtering**                  | No                                                  | Yes                                                | Yes                                                |
| **Web Categories**                 | No                                                  | Yes                                                | Yes                                                |
| **Centralized Policy Management**  | Limited                                             | Yes                                                | Yes                                                |
| **High Availability**              | Yes                                                 | Yes                                                | Yes                                                |
| **Scalability**                    | Limited                                             | Yes                                                | Yes                                                |
| **Logging and Analytics**          | Basic logging                                       | Detailed logging                                   | Advanced logging and analytics                     |
| **Pricing**                        | Lower cost, suitable for smaller deployments        | Standard pricing for enterprise deployments        | Higher cost, suitable for advanced security needs  |
 

### Differences

* Example 1: Comprehensive Network Security
If your primary requirement is to secure your entire network infrastructure, including non-web traffic, Azure Firewall is the better choice. It provides network-level protection and can handle a variety of protocols and traffic types.
* Example 2: Centralized Policy Management
When you need to apply consistent security policies across multiple VNets and regions, Azure Firewall's centralized policy management capabilities make it more suitable than Application Gateway.
* Example 3: Hybrid Cloud Security
For securing hybrid cloud environments with VPN or ExpressRoute connections, Azure Firewall offers robust network security features that are more appropriate than the application-focused capabilities of Application Gateway.

| Feature/Aspect            | Azure Firewall                                                | Azure Application Gateway (with WAF)                             |
|---------------------------|--------------------------------------------------------------|------------------------------------------------------------------|
| **Description**           | A cloud-native network security service that provides threat protection for your Azure Virtual Network resources. | An application delivery controller (ADC) that provides load balancing, SSL termination, and web application firewall (WAF) capabilities. |
| **Primary Function**      | Provides comprehensive network security, including both inbound and outbound traffic filtering. | Provides application-level security and load balancing for web applications, protecting against common web vulnerabilities. |
| **Layer of Operation**    | Operates at the network layer (Layer 3 and Layer 4).          | Operates at the application layer (Layer 7).                     |
| **Key Features**          | - Fully stateful firewall <br> - Built-in high availability <br> - Unrestricted cloud scalability <br> - Threat intelligence integration <br> - Network and application filtering <br> - Centralized policy management <br> - Logging and analytics | - Layer 7 load balancing <br> - SSL termination <br> - Web Application Firewall (WAF) <br> - URL-based routing <br> - Session affinity <br> - Autoscaling <br> - Custom error pages |
| **Use Cases**             | - Securing a hub-and-spoke network topology <br> - Protecting hybrid cloud environments <br> - Enforcing network segmentation <br> - Comprehensive network security | - Protecting web applications from common threats (e.g., SQL injection, XSS) <br> - Load balancing web traffic <br> - SSL offloading <br> - URL-based routing for web applications <br> - Enhancing web application performance and availability |
| **Integration**           | Integrates with various Azure services, third-party tools, and on-premises systems. | Integrates with Azure services like Azure Front Door, Azure Traffic Manager, and other Azure networking components. |
| **When to Use**           | - When you need comprehensive network security for both inbound and outbound traffic. <br> - When you require centralized policy management across multiple VNets and regions. <br> - When securing hybrid cloud environments with VPN or ExpressRoute connections. | - When you need to protect web applications from common web vulnerabilities. <br> - When you require load balancing and SSL termination for web applications. <br> - When you need advanced routing capabilities based on URL paths. |


* Service Endpoints and private endpoints (Azure Private Link) :  are a way to connect to managed services like storage accounts , which has an advantage of using internal route and not internet, can be configured for route security based on private ip and NSG

* DDoS protection: for huge scale of ddos attack
* * Std : provides all ddos protection for layer 4. It provides logging alerting
* * Basic : for layer 3. This is free and enabled by default . does not support per customer policy mainly for multitenant env. It is auto configured for protection after a threshold of calls is reached

## VM NIC - Virtual Machine Network Interface card

* A NIC is how the VM is connected to the network, the IP is assigned to the NIC and not VM. 
* A VM can have more than one NIC, each NIC must connect to a separate subnet, but cannot be connected to different VNets 
* a NIC is an independent resource in Azure. it has multiple ip configs, both private and public, is linked to VNet and subnet, and a virtual network. currently there can be 265 max public or private ip s linked to a NIC 
* a NIC can be configured for accelerated networking, which offloads the networking processing from cpu to nic. Not every VM type supports it 

## Use Cases

### [Connect individual workstations to an Azure Virtual Network](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-point-to-site-rm-ps)



### [Connect on-premises network to an Azure Virtual Network with a VPN](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways)

### [Connect on-premises network to an Azure Virtual Network with a dedicated WAN link](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-introduction)

### [Connect Azure Virtual Networks to each other](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-vnet-vnet-rm-ps)





