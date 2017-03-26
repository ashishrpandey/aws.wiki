- [Various ways to connect a VPN to remote network](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/vpn-connections.html)
- [White paper on VPC connectivity option](http://media.amazonwebservices.com/AWS_Amazon_VPC_Connectivity_Options.pdf)
- [Comparison of NAT instances and NAT gateways](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/vpc-nat-comparison.html)
- [Comparison of Security Groups and Network ACLs](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Security.html)
## components of a VPC 
 ### 1. NAT
You can use a NAT device to enable instances in a private subnet to connect to the Internet (for example, for software updates) or other AWS services, but prevent the Internet from initiating connections with the instances. A NAT device forwards traffic from the instances in the private subnet to the Internet or other AWS services, and then sends the response back to the instances. When traffic goes to the Internet, the source IPv4 address is replaced with the NAT device’s address and similarly, when the response traffic goes to those instances, the NAT device translates the address back to those instances’ private IPv4 addresses.There are 2 NAT devices:
1. NAT instance 
2. NAT Gateways

### 2. Network Interfaces:
Elastic Network Interfaces

An elastic network interface (referred to as a network interface in this documentation) is a virtual network interface that you can attach to an instance in a VPC. Network interfaces are available only for instances running in a VPC.

A network interface can include the following attributes:

- A primary private IPv4 address
- One or more secondary private IPv4 addresses
- One Elastic IP address (IPv4) per private IPv4 address
- One public IPv4 address
- One or more IPv6 addresses
- One or more security groups
- A MAC address
- A source/destination check flag
- A description

You can create a network interface, attach it to an instance, detach it from an instance, and attach it to another instance. The attributes of a network interface follow it as it's attached or detached from an instance and reattached to another instance. When you move a network interface from one instance to another, network traffic is redirected to the new instance.

Every instance in a VPC has a default network interface, called the primary network interface (eth0). You cannot detach a primary network interface from an instance. You can create and attach additional network interfaces. The maximum number of network interfaces that you can use varies by instance type. For more information, see IP Addresses Per Network Interface Per Instance Type.

### 4. Route Tables
### 5. Internet Gateways
### 6. Egress-Only Internet Gateways

### 8. DHCP Options Sets
### 9. DNS
### 10. VPC Peering
### 11. Elastic IP Addresses
### 12. VPC Endpoints
### 13. ClassicLink