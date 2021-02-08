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


## Assign Appropriate Network Configurations

### vyos1

1. Set hostname: vyos1-jared
2. Set interfaces
3. Set the default gateway and DNS server to the class gateway: 10.0.17.2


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

#### Set the default gateway and DNS server.
* Open the config terminal: ` conf `
* Configure the default gateway, in this case vyos1 & vyos2 use the class WAN address as the gateway: ` set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 `
* set the DNS server to the same address: ` set system name-server 10.0.17.2 `
* Commit to the changes: ` commit `
* And save: ` save ` 


### vyos2

1. Set hostname: vyos2-jared
2. Set interfaces
3. Set the DNS server to the class gateway: 10.0.17.2
4. Set the default gateway and DNS server to the class gateway: 10.0.17.2

| Interface |  IP Address | Description | 
| -- | -- | -- |
| eth0 | 10.0.17.58/24 | SEC440-WAN |
| eth1 | 10.0.5.3/24 | SEC440-LAN |
| eth2 | 10.0.6.3/24 | SEC440-OPT |

### xubuntu-wan

1. Set connection
2. Set the hostname

Change the settings for wired connection 1, IPv4 Settings

| IP Address | Netmask | Gateway | DNS Server |
| -- | -- | -- | -- |
| 10.0.17.41 | 24 | 10.0.17.2 | 10.0.17.2 |
* Open a terminal and change the hostname with sudo: ` sudo hostname xubuntu-wan-jared `

### xubuntu-lan

1. Set connection
2. Set the hostname

Change the settings for wired connection 1, IPv4 Settings
| IP Address | Netmask | Gateway | DNS Server |
| -- | -- | -- | -- |
| 10.0.5.6 | 24 | 10.0.5.1 | 10.0.5.1 |


* Open a terminal and change the hostname with sudo: ` sudo hostname xubuntu-lan-jared `

### web01
1. assign the network settings
2. set hostname: web01-jared
3. Add a named, sudo user

| IP Address | Gateway | DNS Server |
| -- | -- | -- | 
| 10.0.5.100/24 | 10.0.5.1 | 10.0.5.1 |

### VYOS Redundancy

#### NAT Rules 
These rules were added to both the primary and secondary vyos firewall
* ` set nat destination rule 10 description "Port Forward: HTTP to web01" `
* ` set nat destination rule 10 destination port 80 `
* ` set nat destination rule 10 inbound-interface eth0 `
* ` set nat destination rule 10 protocol tcp `
* ` set nat destination rule 10 translation address 10.0.5.100 `

### web01
Disallow root logins as a security measure
* ` vi /etc/ssh/sshd_config `
Adjust local firewall settings
* ` sudo firewall-cmd --add-port=80/tcp --permanent `
* ` sudo firewall-cmd --add-port=443/tcp --permanent `
* ` sudo firewall-cmd --reload `
* ` sudo firewall-cmd --list-all `
install apache web server
* ` yum -y install httpd `
* ` systemctl enable httpd `
* ` systemctl start httpd `
* ` systemctl status httpd `
* ` vi /var/www/html/index.html `
  *  ` <h1>Welcome to Jared's SEC-440 Site</h> `




