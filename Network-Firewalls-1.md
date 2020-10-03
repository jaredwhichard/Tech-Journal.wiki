# Network Firewalls 1

### Prerequisites
Test network connectivity
> On rw01:  ` ping 172.16.50.3 ` <br>
> On web01: ` ping 172.16.150.50 ` then ` ping 172.16.200.10 ` <br>
> On log01: `ping 172.16.150.50 ` then `ping 172.16.50.3 ` <br>

### Configure fw01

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
* Create logs by trying to connect to web01 from RW01: ` wget http://172.16.50.3/ `
* Then check the logs on fw01: ` tail /var/log/messages `

### DMZ and LAN Traffic
* Test your logs from web01 after log traffic is allowed through on log01: ` sudo ls /var/log/remote-syslog/web01-jared `
* The command syntax is a pain, on log01: ` sudo find var/log/remote-syslog/web01-jared/ -iname "*testfw*" -exec cat {} \; `


### LAN to DMZ

* Add an established connection rule from DMZ-to-LAN: ` set firewall name DMZ-to-LAN rule 1 action accept `
* Create firewall rule 1 for established connections: ` set firewall name DMZ-to-LAN rule 1 state established enable `

Add a rule to allow http from the LAN
![LAN to DMZRule](https://user-images.githubusercontent.com/47866693/94978996-4f0e5900-04ee-11eb-81a0-8f0151c42ae0.PNG)

### LAN-to-WAN

* Log traffic from LAN to WAN: ` set firewall name LAN-to-WAN enable-default-log `
* Drop all traffic by default: ` set firewall name LAN-to-WAN default-action drop `
* Create a LAN to WAN firewall: ` set zone-policy zone WAN from LAN firewall name LAN-to-WAN `
* Create an established connection rule from LAN-to-WAN: ` set firewall name LAN-to-WAN rule 1 action accept `
* Create firewall rule 1 for established connections: ` set firewall name LAN-to-WAN rule 1 state established enable `

### Create LAN and MGMT zones on fw-mgmt
* On FW-MGMT, check your interfaces: ` show interfaces `
* ` set firewall name MGMT-to-LAN default-action drop `
* ` set firewall name MGMT-to-LAN enable-default-log `
* ` set firewall name LAN-to-MGMT default-action drop `
* ` set firewall name LAN-to-MGMT enable-default-log `

* Create associated Firewalls
* ` set zone-policy zone LAN interface eth0 `
* ` set zone-policy zone MGMT interface eth1 `
* ` set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN `
* ` set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT `

* Create Unique Rules
* ` set firewall name LAN-to-MGMT rule 10 action accept `
* ` set firewall name LAN-to-MGMT rule 10 destination port 514 `
* ` set firewall name LAN-to-MGMT rule 10 protocol udp `
* ` set firewall name LAN-to-MGMT rule 20 action accept `
* ` set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10 `
* ` set firewall name LAN-to-MGMT rule 20 protocol icmp `
* ` set firewall name MGMT-to-LAN rule 1 action accept `
* ` set firewall name MGMT-to-LAN rule 1 state established enable `
MGMT-to-LAN firewall that:
Allows MGMT to initiate any connection
