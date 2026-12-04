1. Overview

This models a small office network supporting "Sales", "IT", and "Marketing" users across two access switches. A multilayer switch provides departmental gateways and inter-vlan routing . customer edge router that connects to the isp that applies PAT, and provides DHCP and NTP services. the access switches are linked via EthChannels and each has a direct route to the mls providing redundancy controlled by spanning tree protocol.

The goal was to practice configuration, fault isolation and verification of switching, routing and IP services in preparation for the CCNA.


2. Devices Roles

Multilayer switch - SVI default gateways, inter-vlan routing.
ceRouter - DHCP server for department Vlans, NTP source, PAT configuration.
ISP -router - test network, simulated next hop
switch 1,2 - LACP peer, devices access ports
	
Initially planned to have a dedicated server for dhcp however opted to use the 	customer edge router to practice dhcp relay. the customer edge router is also used as the ntp server.

3. VLAN and IPv4 

vlan 10 sales - ip address 192.168.10.0/27 default gateway 192.168.10.1/27
vlan 20 IT - ip address 192.168.20.0/28 default gateway 192.168.20.1/28
vlan 30 sales - ip address 192.168.30.0/28 default gateway 192.168.10.1/28
vlan 99 management - ip address 192.168.99.0/24 default gateway 192.168.99.1/24

Customer edge lan facing int ip address 10.0.12.0/30 10.0.12.2. ISP facing int ip 203.0.113.0/30 203.0.113.1
multilayer switch CE facing int ip 10.0.12.0/30 10.0.12.1

vlan 99 is set on mls

4. switching 
vlan 10,20,30,99 are configured on trunks, and "Port-channel1" to allow for redundancy and ssh
port-fast and bpduguard enable are enabled on edge points

5. routing and ip services 
MLS host departmental SVI and has a routed interface toward the CE router. the topology has ospf configured between mls, ce, and isp. Pat is configured.

The DHCP server is on the CE router. Separate DHCP pools were configured in respect of vlans subnets and excluding default gatway ip address and leaving room for other static ip addresses to be configured if needed. The mls relay dhcp request through ip helper addrss oon each departmental SVI to reach the ce reachable 10.0.12.2 address.

ssh devices password is "pass"  
username is "Michael" password is "passccna"
ssh's vlan will be management and will fall under vlan 99 mls svi 192.168.99.1
switch1 ip add 192.168.99.20
switch 2 ip address 192.168.99.21
