[[Tools]]
### Description 
Packet Tracer is a virtualization tool that simulates a network and the devices.
***
### Installation
* In order to download and use this tool you need to have a Cisco Net Academy Account and enroll in a course. https://www.netacad.com/courses/intro-packet-tracer/

### Resources 
*

## How to use
### Router/ Switch Setup
  * Turn on Routing on multi-Layer switches
    * (config)ip routing
  * Configure VLAN addresses
    * Select the Switch, CLI tab, and ensure that you are in Global Config Mode
    * Create a new VLAN where "vlan-id" is the name of the VLAN and "vlan range" is the address associated with the VLAN, followed by the subnet range of that vlan VARRIES.
    * CLI:
      * enable
      * conf t
      * interface vlan "vlan-id"
      * ip address "vlan range" 255.255.255.0
      * exit #Rinse and repeat
### Navigating Cisco modes (Switches and Routers)
  * On terminal in Cisco Devices there are different modes 
that grant levels of permission to make changes.
  * User EXEC Mode
    * CLI: default
    * Command line will display the prefix: Router>
  * Privileged EXEC Mode
    * CLI (from EXEC): "Enabled"
    * Command line will display the prefix: Router#
  * Global Config Mode
    * CLI (from Privileged EXEC): "configure"
    * Command line will display the prefix: Router(config)#
  * Interface Config Mode
    * CLI (from Global Config): "interface"
    * Command line will display the prefix: Router(config-if)#
  * Configure a VLAN
    * CLI (from Default): config
    * CLI (from Config Mode) (config)#interface vlan 1
    * Set a IP address CLI: (config-if)#ip address [ip address] [subnet mask]


* Creating VLANS on switch
  
  

* Setting access and trunk ports on switch
* Configure interfaces in "ranges"

### Command Line Input Examples
* 

## Use Cases
1. 