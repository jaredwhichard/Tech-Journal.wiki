## Assign Appropriate Cabling 
Assign the proper network adapters in vCenter to create the virtual environment for this project.  

| System | Network Adapter | Interface | IP Address |
| -- | -- | -- | -- |
| [vyos1](#vyos1)             | SEC440-01-WAN | eth0 |  10.0.17.21 |
|                             | SEC440-01-LAN | eth1 | 10.0.5.2/24 |
|                             | SEC440-01-OPT | eth2 | 10.0.6.2/24 |
| [vyos2](#vyos2)             | SEC440-01-WAN | eth0 |  10.0.17.61 |
|                             | SEC440-01-LAN | eth1 | 10.0.5.3/24 |
|                             | SEC440-01-OPT | eth2 | 10.0.6.3/24 |
| Virtual Gateway             | SEC440-01-WAN | eth0 |  10.0.17.81 |
|                             | SEC440-01-LAN | eth1 | 10.0.5.1/24 |
|                             | SEC440-01-OPT | eth2 | 10.0.6.1/24 |
| [xubuntu-wan](#xubuntu-wan) | SEC440-01-WAN | eth0 | 10.0.17.41 |
| [xubuntu-lan](#xubuntu-lan) | SEC440-01-LAN | eth0 | 10.0.5.6/24 |
| [web01](#web01)             | SEC440-01-LAN | eth0 | 10.0.5.100/24 |  

***
 
## Assign Network Configurations and basic setup

### vyos1

| Interface |  IP Address | Description | 
| -- | -- | -- |
| eth0 | 10.0.17.21/24 | SEC440-WAN |
| eth1 |  10.0.5.2/24  | SEC440-LAN |
| eth2 |  10.0.6.2/24  | SEC440-OPT |

#### Set VYOS Hostname
* Login to vyos terminal with the vyos account
* Enter configure mode: ` conf `
* Set the system host name: ` set system host-name _vyos1-jared_ `
* Commit the changes: ` commit `
* Save the changes: ` save `
* Logout and log back in to view the change ` exit `

#### Set Interfaces
* Enter configure mode: ` conf `
* View the current network interface settings: `show interfaces `
* If eth0 is setup with DHCP delete it: ` del interfaces ethernet eth0 address dhcp `
* Set a description: ` set interface ethernet eth0 description SEC440-WAN `
* Set the address, make sure to include subnet mask: ` set interface ethernet eth0 address 10.0.17.21/24 `

#### Set the default gateway and DNS server.
* Open the config terminal: ` conf `
* Configure the default gateway, in this case vyos1 & vyos2 use the class WAN address as the gateway: ` set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 `
* set the DNS server to the same address: ` set system name-server 10.0.17.2 `
* Commit to the changes: ` commit `
* And save: ` save ` 


***

### vyos2

| Interface |  IP Address | Description | 
| -- | -- | -- |
| eth0 | 10.0.17.58/24 | SEC440-WAN |
| eth1 | 10.0.5.3/24 | SEC440-LAN |
| eth2 | 10.0.6.3/24 | SEC440-OPT |
* Repeat the steps from vyos1 accounting for differing addresses and hostname.

***

### xubuntu-wan

| IP Address | Netmask | Gateway | DNS Server |
| -- | -- | -- | -- |
| 10.0.17.41 | 24 | 10.0.17.2 | 10.0.17.2 |

* To configure the network settings go to:
  * Network
  * Edit Connections...
  * Select Wired Connection 1, then Edit Selected Connection
  * Select IPv4 Settings
  * Assign the appropriate network settings
* Open a terminal and change the hostname with sudo: ` sudo hostname xubuntu-wan-jared `

***

### xubuntu-lan

| IP Address | Netmask | Gateway | DNS Server |
| -- | -- | -- | -- |
| 10.0.5.6 | 24 | 10.0.5.1 | 10.0.5.1, 10.0.5.2, 10.0.5.3 |

* Repeat the steps from xubuntu-wan accounting for differing addresses and hostname.

***

### web01


| IP Address | Gateway | DNS Server |
| -- | -- | -- | 
| 10.0.5.100/24 | 10.0.5.1 | 10.0.5.1 |

* Using nmtui, assign the IP address, gateway, and DNS server: ` nmtui `
* From the nmtui interface the hostname can also be changed
* Closing nmtui, add a named user to reduce the use of the root user: ` sudo adduser jared `
* Give the new user sudo privileges: ` sudo -aG wheel jared `
* Start securing web01 by restricting ssh sessions from signing in as root: ` vi /etc/ssh/sshd_config `
  * Uncomment ` #PermitRootLogin yes ` and change it to ` PermitRootLogin no `
  * Save and write the file  
In the next section, Apache will be installed on web01 and it will be configured as a simple webserver.  

***

### Proceed to [[ Project 1: Network Redundancy Guide ]]
or
### Back to [[Project 1  ]]
