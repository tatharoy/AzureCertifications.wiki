* Vnet : virtual network, defined by ipv4 address ranges, only in one region and for one subscription. One subscription can have multiple Vnet
each virtual network that you connect to another virtual network or on-premises network must have a unique address space. irrespective of they are in same resource group
* Each subnet is assigned a CIDR block of addresses, etc 172.16/24, allways 5 addresses are reserved
* * 1st is the network address i.e is CIDR is 172.16/24, the first address is 172.16.0.0 is network address, used to identify the network 
* * 2nd address is default gateway, i.e 172.16.0.1- default gateway is the gateway used to route network calls out of this vnet  
* * 3rd address is default DNS   , 172.16.0.2
* *  4th address is reserve , 172.16.0.3
* * 5th is the broadcast address, 172.16.0.255, used to braodcast messages to all Ips of the subnet   
* Azure VNets supports all L3 and L4 protocols like TCP/UDP/ICMP traffic. But does not support Multicast, broadcast , GRE (Generic Routing Encapsulation) blocked  . 
* VLans which are L2 are not supported. Because  all Azure network VNet are software defined networking 
* If VNets need to communicate still need to peer both virtual networks even if they are in the same resource group.
* Virtual networks deployed in a single resource group must have unique names.
* A VPN Gateway is a virtual network Gateway used to send encrypted traffic between VNet and on premises , 
* a vnet can have only one VPN Gateway. There can be multiple connections to the VPN Gateway but all connections share the bandwidth allocated to the gateway. 
* Multiple config for the gateway available
* * Site to Site – on premise to Azure network over IPSec  . which is encrypted, both sides have gateways. not preferred since it is static and goes over public internet, uses the IpSec/IKE VPN tunnel
* * Point-to-site – secure connection to Azure network from a client's computer. Only used for when few clients
* * VNet to Vnet or VNet Peering – low latency , high bandwidth connection between resources across various virtaul Networks
* * Express route : another form of vpn, which is private connection , uses express gateways. More secure. This is not a vpn connections but secured network not using the public internet
 
* Subnets span across all AZ, unlike AWS where subnet belongs to one AZ
* There is DMZ kind of subnet which has public Ips  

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

