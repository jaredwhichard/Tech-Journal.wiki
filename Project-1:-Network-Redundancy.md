# Project 1 - Network Redundancy
Establishing a basic redundant network. The goal of this project is to establish a network with redundant gateway firewalls.


## Assign Appropriate Cabling 
These network configurations are made in vCenter to create the virtual environment. 
| System | Network Adapter 1 | Network Adapter 2 | Network Adapter 3 |
| -- | -- | -- | -- |
| vyos1 |  SEC440-01-WAN | SEC440-01-LAN | SEC440-01-OPT |
| vyos2 |  SEC440-01-WAN | SEC440-01-LAN | SEC440-01-OPT |
| xubuntu-wan | SEC440-01-WAN |  | |
| xubuntu-lan | SEC440-01-LAN |  | |
| web01 | SEC440-01-LAN |  | |
| web02 | SEC440-01-LAN |  | | 
| mgmt01 | SEC440-01-LAN |  | |

## Assign Appropriate Network Configurations

### vyos1

1. Set hostname: vyos1-jared
2. Set interfaces

#### Set Interfaces
* Enter configure mode: ` conf `
* View the current network interface settings: `show interfaces `
* If eth0 is setup with DHCP delete it: ` del interfaces ethernet eth0 address dhcp `
* Set a description: ` set interface ethernet eth0 description SEC440-WAN `
* Set the address, make sure to include subnet mask: ` set interface ethernet eth0 address 10.0.17.21/24 `

| Interface |  IP Address | Description | 
| -- | -- | -- |
| eth0 | 10.0.17.21/24 | SEC440-WAN |
| eth1 | 10.0.5.2/24 | SEC440-LAN |
| eth2 | 10.0.6.2/24 | SEC440-OPT |


### vyos2

1. Set hostname: vyos2-jared
2. Set interfaces

| Interface |  IP Address | Description | 
| -- | -- | -- |
| eth0 | 10.0.17.58/24 | SEC440-WAN |
| eth1 | 10.0.5.3/24 | SEC440-LAN |
| eth2 | 10.0.6.3/24 | SEC440-OPT |




### Create and Save "Snapshots" of Firewall Configurations
VYOS allows you to save the active configuration of your firewall. This Can be extremely helpful if you make a mistake that "breaks" your firewall. <br> 💡  I recommend saving the firewall between **each project**. 
* Enter configure mode: ` conf `
* Save the configuration and name the save: ` save PostProject1 `
* The configuration will then be saved to _/config/PostProject1_
* We can then revert to that config using: ` load /config/PostProject1 `
* If things seem to be working as intended, commit the changes: ` commit `
* Save the changes: ` save `