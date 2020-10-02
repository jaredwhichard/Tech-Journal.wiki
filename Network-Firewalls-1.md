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