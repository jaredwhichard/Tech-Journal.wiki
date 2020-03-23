[[Tools]]
### Description 
Packet Tracer is a virtualization tool that simulates a network and the devices.
***
### Installation
* In order to download and use this tool you need to have a Cisco Net Academy Account and enroll in a course. https://www.netacad.com/courses/intro-packet-tracer/

### Resources 
* For BGP set-up [Cisco Document](https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus6000/sw/unicast/6_x/cisco_n6k_layer3_ucast_cfg_rel_602_N2_1/l3_bgp.html)

## How to use
### Router/ Switch Setup
  * Turn on Routing on multi-Layer switches
    * (config)ip routing
 
### Navigating Cisco modes (Switches and Routers)
  * On terminal in Cisco Devices there are different modes 
that grant levels of permission to make changes.
  * User EXEC Mode
    * CLI: `default`
    * Command line will display the prefix: Router>
  * Privileged EXEC Mode
    * CLI (from EXEC): `Enabled`
    * Command line will display the prefix: Router#
  * Global Config Mode
    * CLI (from Privileged EXEC): `configure` or `config t` 
    * Command line will display the prefix: Router(config)#
  * Interface Config Mode
    * CLI (from Global Config): `interface`
    * Command line will display the prefix: Router(config-if)#
### VLANs
  * Select the Switch, CLI tab, and ensure that you are in Global Config Mode
  * "vlan-id" is the name of the VLAN 
  * Assign VLANs to ports
    * CLI (from Default): `config`
    * CLI (from Config Mode): `(config)#interface vlan [vlan-id]`
    * Set a IP address CLI: `(config-if)#ip address [ip address] [subnet mask]`
  * Configure interfaces in "ranges"
    * CLI (from EXEC): `enable`
    * CLI (from Default): `conf t`
    * CLI (from Config): `interface range FastEthernet 0/[port-port e.g. 1-6]`
    * CLI (from Config range): `(config-if-range)switchport access vlan [vlan-id]`
    * exit 
### OSPF
  * Open Shortest Path First is a routing protocol that allows devices to communicate between internal networks.
  * IGP (Internal Gateway Protocol), functions within an organization, carries information about infrastructure prefixes.
  * OSPF is it’s own Layer 4 protocol along with TCP and UDP, in packets it is labeled as type 89. Might mess up an advanced firewall, point of failure and of attack. Uses AREA to determine which routers listen/talk to each other, usually 
based on geographical location
  * Wildcard Mask, This value is basically the inverse of the subnet mask, e.g. wildcard mask for subnet mask 255.255.255.0 is 0.0.0.255
    * To calculate this, subtract the subnet mask from 255.255.255.255
    * Frequently Used Wildcard Masks: <br/>Subnet /27 255.255.255.224 Wildcard 0.0.0.31 <br/>Subnet /28 255.255.255.240 Wildcard 0.0.0.15 <br/>Subnet /29 255.255.255.248 Wildcard 0.0.0.7 <br/>Subnet /30 255.255.255.252 Wildcard 0.0.0.3 
  * Configuring OSPF
    * Start by creating an OSPF Interface
      * CLI (from Config Mode): `(config)#router ospf [instance number, e.g. 1]`
      * CLI (from router Config): `#(config-router) network [network_address] [wildcard_mask] area 0` 
      * All of the adjoining networks are added to this list, there fore the previous step is repeated.
  * Configure OSPF with VLANs
    * CLI (from Config Mode): ip routing
### BGP
  * Border Gateway Protocol (BGP) uses Autonomous System Numbers (ASN) as its identifier, this is a unique identifier for all BGP connected organizations. 
  * Set the Default Route to the ISP
    * CLI (from Config Mode): `ip route 0.0.0.0 0.0.0.0 [ISP address e.g. 192.168.2.1]`
  * Send default route to other routers in the area
    * `(config)#router ospf 1`
    * `(config-router)#default-information originate`
  * Using BGP begin advertising the OSPF routes
    * `(config)#router bgp [Atonomous System Number]`
      * Not-so-pro Tip: If you assign the wrong ASN the BGP process & settings need to be deleted, this is very simple.
      * CLI (from Config Mode): no router bgp [ASN you made by mistake]
    * `(config-router)#redistribute ospf 1`
    * `(config-router)#neighbor 192.168.2.1 remote-as 1010`
    * `(config-router)#network 192.168.2.0 mask 255.255.255.252` # for internal network 192.168.2.0/30
  * Note that these steps must be repeated on each router, establishing a BGP routing table that notes neighboring routers

### Command Line Input Examples
* 

## Use Cases
1. Lab 8-2
  * Vermont ISP
    * (config)#router bgp 1010
    * (config-router)#network 192.168.1.0 mask 255.255.255.252
    * (config-router)#neighbor 192.168.1.2 remote-as 2054
    * (config-router)#neighbor 192.168.2.2 remote-as 3033
  * Pacific ISP
    * (config)#router bgp 2054
    * (config-router)#network 192.168.3.0 mask 255.255.255.252
    * (config-router)#network 192.168.4.0 mask 255.255.255.252
    * (config-router)#neighbor 192.168.1.1 remote-as 1010
    * (config-router)#neighbor 192.168.3.2 remote-as 34908
    * (config-router)#neighbor 192.168.4.2 remote-as 5132
  * Customer Co.
    * (config)#router bgp 5132
    * (config-router)#network 10.200.24.1 mask 255.255.255.0
    * (config-router)#neighbor 192.168.4.1 remote-as 2054
  * Partner Co.
    * (config)#router bgp 34908
    * (config-router)#network 10.15.6.0 mask 255.255.255.0
    * (config-router)#neighbor 192.168.3.1 remote-as 2054
