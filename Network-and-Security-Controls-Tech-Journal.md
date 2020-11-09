# Jared's SEC-350 Tech Journal
## Enterprise is Hard, maybe this will help?
Due to the structure of Enterprise Network & Security Controls centering around network configuration, I will approach this tech journal by going over individual systems along with their uses and examples of setup. This will be followed by a "Cheat Sheet" for assessments.
<br> 
💡 `Are you using vCenter??? Did you set your Network Adapters???`

|      Table of Contents      |                                                                                                 |
| --------------------------- | ----------------------------------------------------------------------------------------------- |
| [Ubuntu](#Ubuntu)           |                                                                                                 |
|                             | [Add a New User and Give them Sudo Permissions](#add-a-new-user-and-give-them-sudo-permissions) |
|                             | [Change the Host Name](#change-the-host-name)                                                   |
|                             | [Configure your Network Settings](#configure-your-network-settings) |
| [VYOS](#vyos)               |  |
|                             |  [Create and Save "Snapshots" of Firewall Configurations](#create-and-save-snapshots-of-firewall-configurations)|
|                             |  [Clear the Terminal](#clear-the-terminal) |
|                             |  [Set VYOS Hostname](#set-vyos-hostname)|
|                             |  [Set Interfaces](#set-interfaces)|
|                             |  [Set the default gateway and DNS server](#set-the-default-gateway-and-DNS-server)|
|                             |  [Configure fw01 for NAT Forwarding](#configure-fw01-for-nat-forwarding)|
|                             |  [Configure fw01 for DNS Forwarding](#configure-fw01-for-dns-forwarding)|
|                             |  [Send Logs to a Logging Server](#send-logs-to-a-logging-server)|
|                             |  [Set a Static Route](#set-a-static-route)|
|                             |  [Create a New Firewall Zone](#create-a-new-firewall-zone)|
|                             |  [Create Firewall Rule](#create-firewall-rule)|
|                             |  [Create a NAT Destination and Port Forwarding](#create-a-NAT-destination-and-port-forwarding)|
|                             |  [Allow Network Time Protocol](#allow-network-time-protocol)|
|                             |  |
|                             |  |
| [CentOS](#centos)           |  |
|                             |  [Add a Privileged User](#add-a-privileged-user)|
|                             |  [Set the Timezone](#set-the-timezone)|
|                             |  [Install and Configure httpd for Web Services](##install-and-configure-httpd-for--web-services)|
|                             |  [Configure rsyslog](#configure-rsyslog)|
|                             |  [Configure Logging](#configure-logging)|
|                             |  [Install Tree](#install-tree)|
|                             |  [Disallow Remote Root Login](#disallow-remote-root-login)|
|                             |  [Squid Config](#squid-config)|
|                             |  [Delete the Default Web Page](#delete-the-default-web-page)|
|                             |  [Create Custom index Page](#create-custom-index-page)|
|                             |  |
| [Windows 10](##windows-10)  |  |
|                             |  [Add Users](#add-users)|
|                             |  [Change the Host Name](#change-the-host-name-1)|
|                             |  [Configure the Network Settings](#configure-the-network-settings)|
|                             |  |
| [Cheat Sheet](#cheat-sheet) |  |

# Ubuntu
### In this course we use Ubuntu machines for standard Linux workstations

## "How To" Guides
### Add a New User and Give them Sudo Permissions
* We need to be sudo to preform these actions open the terminal and enter `sudo -i`
* Add a new user `adduser jared`
* Give the user a password enter `passwd jared _badpassword_`
* Make the user a sudo user `usermod -aG sudo jared`

### Change the Host Name
* Check the current hostname `hostctl`
* Change the hostname `sudo hostnamectl set-hostname _rw01-jared_`

### Configure your Network Settings
* Open a gui from the terminal and edit your network settings using `nmtui`
* **Make sure to set address with the subnet mask (typically /24), default gateway, and DNS server addresses properly**.
* Make sure the connection is activated, if changes need to be made, deactivate then activate



# VYOS
### Description 
VYOS is the system that we use for a Firewall. It is based on CentOS but operates separately, with unique commands and configuration methods. 

### Resources 
There aren't a ton of resources for VYOS but the most complete one is the [VYOS User Guide](https://wiki.vyos.net/wiki/User_Guide) Note this document isn't always kept up to date, but it should provide the foundation for most operations. 

## "How To" Guides

### Create and Save "Snapshots" of Firewall Configurations
VYOS allows you to save the active configuration of your firewall. This Can be extremely helpful if you make a mistake that "breaks" your firewall. <br> 💡  I recommend saving your firewall between **each lab**. 
* Enter configure mode: ` conf `
* Save the configuration and name the save: ` save PostLab1 `
* The configuration will then be saved to _/config/PostLab1_
* We can then revert to that config using: ` load /config/PostLab1 `
* If things seem to be working as intended, commit the changes: ` commit `
* Save the changes: ` save `

### Clear the Terminal
This should be a rather simple process, but the VYOS manual solution didn't work for me. This is useful for getting a fresh look at the terminal and especially for taking clean deliverable screenshots.
* Clear the console with: ` clear con `

### Set VYOS Hostname
* Login to vyos terminal with the vyos account
* Enter configure mode: ` conf `
* Set the system host name: ` set system host-name _fw01-jared_ `
* Commit the changes: ` commit `
* Save the changes: ` save `
* Logout and log back in to view the change ` exit `

### Set Interfaces
* Enter configure mode: ` conf `
* View the current network interface settings: `show interfaces `
* If eth0 is setup with DHCP delete it: ` del interfaces ethernet eth0 address dhcp `
* Set a description: ` set interface ethernet etho description SEC350-LAN `
* Set a description: ` set interface ethernet eth1 description SEC350-MGMT `
* Set the address, make sure to include subnet mask: ` set interface ethernet eth0 address 172.16.150.3/24 `
* Set the address, make sure to include subnet mask: ` set interface ethernet eth1 address 172.16.200.2/28 `

### Set the default gateway and DNS server.
* Open the config terminal: ` conf `
* Configure the default gateway, in this case fw01 uses the class WAN address as the gateway: ` set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 `
* set the DNS server to the same address: ` set system name-server 10.0.17.2 `
* Commit to the changes: ` commit `
* And save: ` save ` 

On fw01, the gateway to our network, gateway address and DNS server are set to the class WAN 10.0.17.2, On the Mgmt firewall they are set to the Gateway Firewall. <br> 
Example shown of FWMGMT
* conf
* set system gateway-address 172.16.150.2
* set system name-server 172.16.150.2
* commit
* save

### Configure fw01 for NAT Forwarding
* Open the config terminal: ` conf `
* Create a new NAT source rule and give it a description: ` set nat source rule 10 description _"NAT FROM DMZ to WAN"_ `
* Assign the rule to an out-bound interface: ` set nat source rule 10 outbound-interface eth0 `
* Give the rule a source: ` set nat source rule 10 source address 172.16.50.0/29 `
* Set the translation method ` set nat source rule 10 translation address masquerade `
* Commit the changes: ` commit `
* Save the changes: ` save `

### Configure fw01 for DNS Forwarding
* Open the config terminal: ` conf `
* Set the DNS listening address: ` set service dns forwarding listen-address 172.16.50.2 `
* Allow DNS forwarding: ` set service dns forwarding allow-from 172.16.50.0/29 `
* Commit the changes: ` commit `
* Save the changes: ` save `

### Send Logs to a Logging Server
* Open the config terminal: ` conf `
* Set a destination for logs to be sent to: ` set system syslog host 172.16.200.10 facility authpriv level info `
* Commit the changes: ` commit `
* Save the changes: ` save `

### Set a Static Route
* Useful for getting packets through networks: ` set protocol static route (source IP/cidr) next-hop (dest IP) `

### Create a New Firewall Zone
* Create and link firewall zones to interfaces: ` set zone-policy zone `(Zone Name, e.g. LAN)` interface `(interface name e.g. eth0)` `
* Set simple Firewall rules
  * set firewall name `(Firewall, e.g. MGMT-to-LAN)` default-action drop 
  * set firewall name `(Firewall, e.g. MGMT-to-LAN)` enable-default-log 
  * set firewall name `(Opposite Facing Firewall, e.g. LAN-to-MGMT)` default-action drop 
  * set firewall name `(Opposite Facing Firewall, e.g. LAN-to-MGMT)` enable-default-log 
* Create associated Firewalls
  * set zone-policy zone `(Zone Name, e.g. LAN)` from `(Zone Name, e.g. MGMT)` firewall name `(Firewall Name, e.g. MGMT-to-LAN)`
  * set zone-policy zone `(Zone Name, e.g. MGMT)` from `(Zone Name, e.g. LAN)` firewall name `(Firewall Name, e.g. LAN-to-MGMT)`

### Create Firewall Rule
We are going to create rules for our firewall, in particular we are going to allow users from the WAN to access our web service.
* Set the rule to accept traffic: ` set firewall name WAN-to-DMZ rule 10 action accept `
* Set the rule to allow traffic to the web01 address: ` set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3 `
* Set what port you will allow traffic to travel in on, in this case http: ` set firewall name WAN-to-DMZ rule 10 destination port 80 `
* Allow traffic to travel on TCP: ` set firewall name WAN-to-DMZ rule 10 protocol tcp `
* Finally, set a description of the rule for future identification: ` set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP" ` 
* If we try to connect now it will fail, this is because the opposite facing connection still is blocking all traffic
* On the opposite facing connection we need to create a low numbered rule accepting traffic: ` set firewall name DMZ-to-WAN rule 1 action accept `
* Then allow traffic that has already been established: ` set firewall name DMZ-to-WAN rule 1 state established enable `

### Add State Established rule
In many cases you will want to allow established connections, in cases like this you will want to set the rule as low as possible since VYOS applies rules from the bottom up.
* VYOS reads rules in order from lowest to highest, we want established connections to be allowed first so this will be rule 1: ` set firewall name WAN-to-DMZ rule 1 action accept `
* Create firewall rule 1 for established connections: ` set firewall name WAN-to-DMZ rule 1 state established enable `

### Firewall Troubleshooting
* tail /var/log/messages
* show system
* show firewall 
  * show firewall name DMZ-to-WAN
* show zone

### How to set a Static Route
* Useful for getting packets through networks: ` set protocol static route (source IP/cidr) next-hop (dest IP) `

### Create a NAT Destination and Port Forwarding
Create a Nat destination rule so devices from the WAN can access web01 by browsing to FW01
* Set an interface to listen on: ` set nat destination rule 10 inbound-interface eth0 `
* Set the address to forward traffic to: ` set nat destination rule 10 translation address 172.16.50.3 `
* Set the address to listen to: ` set nat destination rule 10 protocol tcp `
* Set the Port for traffic to listen to: ` set nat destination rule 10 destination port 80 `
* Set a description for the rule: ` set nat destination rule 10 description "Port Forwarding HTTP from WAN to Web01"

### Allow Network Time Protocol
We use NTP to keep of systems running on a uniform time, this requires them to connect to an outside server that keeps the same time, NTP operates on port 123 using the UDP protocol.
* Open the config terminal: ` conf `
* Create a new firewall rule that will allow devices in the DMZ to connect out: ` set firewall name DMZ-to-WAN rule 15 action accept `
* Define the specific device that is allowed to connect: ` set firewall name DMZ-to-WAN rule 15 destination address 172.16.50.5 `
* Assign a particular port number: ` set firewall name DMZ-to-WAN rule 15 destination port 123 `
* And a protocol: ` set firewall name DMZ-to-WAN rule 15 protocol udp `
* Finally, create a description that identifies the rule: ` set firewall name DMZ-to-WAN rule 15 description "Allow web01 to access an NTP server for uniform time services" `
* You will also need to make a rule facing the other way that allows established traffic if one does not already exist: ` set firewall name WAN-to-DMZ rule 1 action accept `
* Then allow traffic that has already been established: ` set firewall name DMZ-to-WAN rule 1 state established enable `
* Commit the changes: ` commit `
* Save the changes: ` save `

### Set a Proxy Rule
* set firewall name LAN-to-DMZ rule 20 action accept
* set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.4
* set firewall name LAN-to-DMZ rule 20 destination port 3128
* set firewall name LAN-to-DMZ rule 20 protocol tcp
* set firewall name LAN-to-DMZ rule 20 description “Connection to the Proxy”

### Change the password for the default vyos account
* As usual, enter config mode: ` configure `
* Set the password, the last field is the password in plaintext: ` set system login user vyos authentication plaintext-password badpassword123 `
Commit
Save

### Make a new User
* ` set system login user jared full-name "Jared Whichard" `
* ` set system login user jared authentication plaintext-password badpassword123 `
* ` set system login user jared level admin `



***
# CentOS
### Description 
Linux utility open 
### Resources 

## "How To" Guides
### Add a Privileged User
It is important to have a named user account with root privileges instead of logging in as root to complete administrative tasks.
* useradd jared (adduser)
* passwd jared
  * This will allow you to enter your password twice, name it something catchy like: password1
* usermod -aG wheel jared

### Set the Timezone 
UTC is a good standard to use across systems because it is Universal and can account for systems, despite differing geographical locations.
* First, check the current timezone: ` date `
* If you are not already on UTC: ` sudo timedatectl set-timezone UTC `
* Now the device should be on UTC: ` date `
* If you have a service like rsyslog running that activly uses system time, make sure to restart it: ` sudo systemctl restart rsyslog `

### Configure and enable NTP
* A service called chron uses the same port as ntp so it needs to be disabled, this stops the service: ` systemctl stop chronyd `
* Then disable the service from starting on boot: ` systemctl disable chronyd `
* And ensure that the service has been stopped successfully: ` sudo systemctl status chronyd `
* Now we will install NTP (Make sure that outbound connections are allowed through your VYOS firewall): ` yum install ntp `
* Allow the port NTP uses through the local firewall: ` firewall-cmd --zone=public --add-port=123/udp --permanent `
* Refresh the firewall: ` firewall-cmd --reload ~
* View the local firewall rules to ensure that 123/UDP is allowed: ~ firewall-cmd --list-all `
* Following the steps above, if you are not already on UTC: ` sudo timedatectl set-timezone UTC `
* Now it is time to start the NTP service: ` systemctl start ntpd `
* Enable the service to start on boot: ` systemctl enable ntpd `
* Finally, check its status: ` systemctl status ntpd `
* In order for this to work in our environment, NTP needs to be allowed through the VYOS firewall, instructions for this particular rule will be found in the VYOS section of the tech journal.


### Install and Configure httpd for  Web Services
* Check if you already have httpd install on your system: ` systemctl status httpd `
* If you don't have it, start by updating the local Apache package: ~ sudo yum update httpd `
* Then install the Apache package: ` sudo yum install httpd `
* Once the package is installed the local firewall needs to be changed in order to allow the service: ` sudo firewall-cmd --permanent --add-service=http `
* Add a rule for https as well: ` sudo firewall-cmd --permanent --add-service=https `
* Reload the local firewall to enact the changes: ` sudo firewall-cmd --reload `
* Check the list of firewall rules: ` sudo firewall-cmd --list-all `
* Start the service: ` sudo systemctl start httpd `
* Check to make sure that it is running smoothly: ` sudo systemctl status httpd `
* Modify the rsyslog config file: ` vim /etc/rsyslog.conf `
* Uncomment the lines $ModLoad imudp, $UDPServerRun 514, $ModLoad imtcp, $InputTCPServerRun 514 

### Configure rsyslog
* Add firewall rules to allow port 514 TCP: ` sudo firewall-cmd --permanent --add-port=514/tcp `
* Add firewall rules to allow port 514 UDP: ` sudo firewall-cmd --permanent --add-port=514/udp `
* Reload the local firewall to enact the changes: ` sudo firewall-cmd --reload `
* Check the list of firewall rules: ` sudo firewall-cmd --list-all `
* Restart the rsyslog service: ` systemctl restart rsyslog `
* Check that the server is listening to port 514: ` sudo netstat -tupan | grep 514 `
* Changes need to be made to logged systems like web01, create a conf file: ` vim /etc/rsyslog.d/sec350.conf ~
* Populate the conf file with: ` user.notice @172.16.50.5 `
* Restart the service on the logged system: `sudo systemctl restart rsyslog `
* Perform a test by openly reading the logs, on the logging server: ` tail -f /var/log/messages `
* Send a message to the logging server from a client device: ` logger -t test TESTfromWEB01toLOG01 `

## Configure Logging
* Modify the rsyslog config file: ` vim /etc/rsyslog.conf `
* Recomment the lines $ModLoad imudp, $UDPServerRun 514, $ModLoad imtcp, $InputTCPServerRun 514 
* Navigate to the /etc/rsyslog file: ` cd /etc/rsyslog.d
* Download a config file from the local dropbox: ` wget -c http://10.0.17.3/sec-350FA20/03-sec350.conf `
* Restart the rsyslog service: ` systemctl restart rsyslog `
* Send a message to the logging server from a client device: ` logger -t SEC350 Testing from Web01 to Log01 with Custom RsysLogconf `
* on the lof server, check that the message arrived: ` ls -1R --color /var/log/remote-syslog/ `
* Read the file that appeared, destination name will vary for each log: ` cat /var/log/remote-syslog/web01-jared/2020.09.17.SEC350.log `
* Increase logging on web01 with authentication messages, add the following line to SEC350.conf with the address of your logger: `vi /etc/rsyslog.d/sec350.conf ` then ` authpriv.*    @172.16.50.5 `
* Restart rsyslog on web01 since a conf change has been made: ` systemctl restart rsyslog `

### Install Tree
* Super simple visualization tool: ` yum install tree -y `

### Disallow remote root login
* vim /etc/ssh/sshd_config
  * Find the following ling #PermitRootLogin yes
* Change the yes to no and remove the comment character at the beginning of the line:
  * permitRootLogin no
* service sshd restart
  * Restart the sshd service.
### Squid Config
* sudo yum install squid
* sudo systemctl start squid
* sudo systemctl enable squid
* firewall-cmd --zone=public --add-service=squid --permanent
* firewall-cmd --reload
Check Functionality with:
* sudo systemctl status squid
* firewall-cmd --list-all

### Delete the Default Web Page
* Open the welcome.conf file in a text editor and comment out all of the lines: ` sudo vi /etc/httpd/conf.d/welcome.conf `

### Create Custom index Page
* Write a page in html: ` vi /var/www/html/index.html `

## Windows 10
### Description 
Typical user workstation
### Resources 
You can find some information on the [Microsoft Support Page](https://support.microsoft.com/en-us/hub/4338813/windows-help?os=windows-10) for Windows 10

## "How To" Guides
### Add Users
* Start > Settings > Accounts, then select Family & other users.
* Select "Add someone else to this PC"
* Enter the new users information, you'll need to create a username, password, and create 3 security questions
* Then continue to create the user.
* To make that user an admin, at the same location as before, select the account that you'd like to change.
* Under account type, select "Administrator" then select Ok to apply the change.
* Now you can sign in with your new Admin account.

### Change the Host Name
* Start > Settings > System > About
* Select "Rename this PC"
* Type in the new device name "wks01-jared" then select Next
* This change will require your device to restart in order to enact that changes.

### Configure the Network Settings
💡 For some environments, make sure to click Yes to allow the PC to be discoverable. This will allow the system to be pinged.
* Start > Control Panel > Network and Internet > Network Sharing Center
* Select the Ethernet connection
* Select Properties
* Select Internet Protocol Version 4 (TCP/IPv4)
* Then assign the address manually
* Select Ok to apply settings
💡 If using vCenter, make sure that your device is on the appropriate network, and that your firewall is configured.

***

## Cheat Sheet

### fw01 - LAN Configuration
In this walkthrough we will be making new NAT source and DNS rules to create the LAN network. ` Completed for the Segmentation 1 Lab ` 
* On FW01 open the config terminal: ` conf `
* Create a new NAT source rule and give it a description: ` set nat source rule 15 description "NAT FROM LAN to WAN" `
* Check to see which interface you've designated to be the the LAN network: ` show interfaces `
* Assign the rule to an out-bound interface: ` set nat source rule 15 outbound-interface eth0 `
* Give the rule a source: ` set nat source rule 15 source address 172.16.150.0/24 `
* Set the translation method ` set nat source rule 15 translation address masquerade `
* Allow DNS forwarding: ` set service dns forwarding allow-from 172.16.150.0/24 `
* Set the address that the LAN will use for DNS: ` set service dns forwarding listen-address 172.150.2 `
* Commit the changes: ` commit `
* Check that the rule looks to be configured correctly: ` show nat source rule `
* Save the changes: ` save `
<br>
* conf
* set service dns forwarding listen-on eth1
* commit
* save

### fw-mgmt
* Login to vyos terminal with the vyos account
* Enter configure mode: ` conf `
* Set the system host name: ` set system host-name fw-mgmt-jared `
* View the current network interface settings: `show interfaces `
* If eth0 is setup with DHCP delete it: ` del interfaces ethernet eth0 address dhcp `
* Set a description: ` set interface ethernet etho description SEC350-LAN `
* Set a description: ` set interface ethernet eth1 description SEC350-MGMT `
* Set the address, make sure to include subnet mask: ` set interface ethernet eth0 address 172.16.150.3/24 `
* Set the address, make sure to include subnet mask: ` set interface ethernet eth1 address 172.16.200.2/28 `
* Configure the default gateway: ` set protocols static route 0.0.0.0/0 next-hop 172.16.150.2 `
* Set the DNS server to the same address: ` set system name-server 172.16.150.2 `
* Commit to the changes: ` commit `
* And save: ` save `

### log01
* On log01 open NMTUI and change the Address to 172.200.10/28, and Gateway and DNS to 172.16.200.2
* The log01 LAN address has been used to config web01 and fw01 and they need to be updated to the need network location
* On web01 change the address to the new address: ` sudo vi /etc/rsyslog.d/sec350.conf `
* On fw01 change the syslog in config mode: ` set system syslog host 172.16.200.10 facility authpriv level info `

### fw-mgmt NAT and DNS configuration
* Create a new NAT source rule and give it a description: ` set nat source rule 10 description “NAT FROM MGMT to LAN” `
* Assign the rule to an out-bound interface: ` set nat source rule 10 outbound-interface eth0 `
* Give the rule a source: ` set nat source rule 10 source address 172.16.200.0/28 `
* Set the translation method: ` set nat source rule 10 translation address masquerade `
* Set the DNS listening address: ` set service dns forwarding listen-address 172.16.200.2 `
* Allow DNS forwarding: ` set service dns forwarding allow-from 172.16.200.0/28 `
* Commit to the changes: ` commit `
* And save: ` save `

### fw01 Static Route
* On fw01 set a route from the mgmt network to LAN: ` set protocol static route 172.16.200.0/28 next-hop 172.16.150.3

### Configure fw01
* Test connectivity
> On rw01 ` ping 172.16.50.3 `
> On web01 ` ping 172.16.150.50 ` then ` ping 172.16.200.10 `
> On log01 `ping 172.16.150.50 ` then `ping 172.16.50.3 `
* All of these need to work, then set zones on fw01 for each interface
* Enter configure mode: ` conf `
* Set WAN zone: ` set zone-policy zone WAN interface eth0 `
* Set DMZ zone: ` set zone-policy zone DMZ interface eth1 `
* Set LAN zone: ` set zone-policy zone LAN interface eth2 `
* Commit to the changes: ` commit `
* And save: ` save `

### WAN and DMZ
* On fw01, enter configure mode: ` conf `
* Create associated Firewalls
  * This firewall will impact traffic that travels from the WAN zone to the DMZ zone: <br> ` set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ `
  * This firewall will impact traffic the opposite way, from the DMZ zone to the WAN zone: <br> ` set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN `
* Set the firewall to drop all packets by default from the WAN to the DMZ: ` set firewall name WAN-to-DMZ default-action drop `
* Set the firewall to log all packets from the WAN to the DMZ:` set firewall name WAN-to-DMZ enable-default-log `
* Set the opposite firewall to drop as well: ` set firewall name DMZ-to-WAN default-action drop `
* Set the opposite firewall to log as well: ` set firewall name DMZ-to-WAN enable-default-log `
* Commit to the changes: ` commit `
* And save: ` save `
* Create logs by trying to connect to web01 from RW01: wget http://172.16.50.3/
* Then check the logs on fw01: ` tail /var/log/messages `


### Configuring fw-MGMT for NAT and DNS Forwarding on fw-MGMT
* configure
* set nat source rule 10 description “NAT FROM MGMT to LAN”
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address 172.16.200.0/28
* set nat source rule 10 translation address masquerade
* commit
* save
To read RSA logins, on FW
` set system syslof host 172.16.50.5 facility auth level info `
and edit the file /etc/ssh/sshd_config changing the log level to VERBOSE

Add a CentOS 7 Privileged user
adduser jared
passwd jared
usermod -aG wheel jared
CentOS 7 Disallow root login
vim /etc/ssh/sshd_config
Find the following ling #PermitRootLogin yes
Change the yes to no and remove the comment character at the beginning of the line:
PermitRootLogin no
Restart the sshd service.
service sshd restart
VYOS Hostname
Conf
Set system host-name fwmgmt-jared
Commit
save
Firewall Set address
Show interfaces
Conf
Set interface ethernet etho description SEC350-LAN
Set interface ethernet eth1 description SEC350-MGMT
Set interface ethernet eth0 address 172.16.150.3/24
Set interface ethernet eth1 address 172.16.200.2/28fire
Firewall troubleshooting
tail /var/log/messages
show system
show firewall 
show firewall name DMZ-to-WAN
show zone
NAT Rules
Zone Policies
Static Route
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall name LAN-to-DMZ rule 20 destination port 3128
set firewall name LAN-to-DMZ rule 20 protocol tcp
set firewall name LAN-to-DMZ rule 20 description “Connection to the Proxy”


State established
Set firewall name WAN-to-DMZ rule 1 state established enable 
Squid Config
Sudo yum install squid
sudo systemctl start squid
sudo systemctl enable squid
firewall-cmd --zone=public --add-service=squid --permanent
firewall-cmd --reload
Check Functionality with
sudo systemctl status squid
firewall-cmd --list-all
