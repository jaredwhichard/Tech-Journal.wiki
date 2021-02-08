# Summary
In [[ Project 1: Base Networking ]] we established most of the base networking addressing for our redundant network. In this guide we will add the redundancy using VRRP (Virtual Router Redundancy Protocol) and create a simple webserver with MFA (Multi Factor Authentication) for ssh logins. Some of the previously established networking configurations require the VRRP Virtual Gateway so that's where we will begin.

## VYOS Redundancy
> 📌 Most of the VYOS configurations are exactly the same on both vyos1 & vyos2. This is a great time to include some level of automation, be it a way to copy and paste, or an ansible playlist. Differences in configuration will be noted with a pin, otherwise, assume duplicate configuration.

### Creating the Virtual Gateway

#### WAN Interface
> 📌 The priority value should be higher on the primary gateway.
```
set high-availability vrrp group wangroup11 interface eth0
set high-availability vrrp group wangroup11 priority 100
set high-availability vrrp group wangroup11 virtual-address 10.0.17.81/24
set high-availability vrrp group wangroup11 vrid 161
```
#### LAN Interface
> 📌 The priority value should be higher on the primary gateway.
```
set high-availability vrrp group langroup11 interface eth1
set high-availability vrrp group langroup11 priority 100
set high-availability vrrp group langroup11 virtual-address 10.0.5.1/24
set high-availability vrrp group langroup11 vrid 10
 
```
#### OPT Interface
We are not making use of the OPT network in this project but this is a good time to configure it.
> 📌 The priority value should be higher on the primary gateway.
```
set high-availability vrrp group optgroup11 interface eth2
set high-availability vrrp group optgroup11 priority 100
set high-availability vrrp group optgroup11 virtual-address 10.0.6.1/24
set high-availability vrrp group optgroup11 vrid 20
```

### NAT Rules 

#### Port Forward HTTP traffic from WAN to web01
```
set nat destination rule 10 description "Port Forward: HTTP to web01" 
set nat destination rule 10 destination port 80 
set nat destination rule 10 inbound-interface eth0 
set nat destination rule 10 protocol tcp 
set nat destination rule 10 translation address 10.0.5.100
```

#### Port Forward SSH traffic from WAN to web01
```
set nat destination rule 20 description "Port Forward: SSH to web01"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 10.0.5.100
```

#### NAT from LAN to WAN
```
set nat source rule 10 description "NAT from LAN to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
```

### DNS Forwarding
```
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding listen address 10.0.5.1
set service dns forwarding listen address 10.0.6.1
set service dns forwarding name-server 10.0.17.2
```

### SSH
```
set service ssh port 22
```

***

## Webserver Configuration
The webserver at web01 will be used to test the functionality of the Virtual Gateway from the WAN. It will also be configured using Google Authenticate for a quick form of two-factor authentication. 

### Adjust local firewall settings
* Allow http connections to be made: ` sudo firewall-cmd --add-port=80/tcp --permanent `
* Allow https connections to be made:` sudo firewall-cmd --add-port=443/tcp --permanent `
* Reload the firewall to update the changes: ` sudo firewall-cmd --reload `
* Check the firewall rules to see that the new ones have been added: ` sudo firewall-cmd --list-all `

### Install Apache
* Install apache web server: ` yum -y install httpd `
* Enable apache to start on boot: ` systemctl enable httpd `
* Start apache: ` systemctl start httpd `
* Check its status to ensure it is running: ` systemctl status httpd `
* Add a homepage: ` vi /var/www/html/index.html `
  *  Using a text editor you can make a html website here: ` <h1>Welcome to Jared's SEC-440 Site</h> `

### Multi-factor Authentication

* ` sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm `
* Install Google Authenticator: ` sudo yum install google-authenticator `
* As the privileged user run google authenticator to generate a key: ` google-authenticator `
* You will the be asked a variety of questions:
  * Do you want me to update your "~/.google_authenticator" file? 
    * (y/n) y
  * Do you want to disallow multiple uses of the same authentication token? This restricts you to one login about every 30s, but it increases your chances to notice or even prevent man-in-the-middle attacks 
    * (y/n) y
  * By default, a new token is generated every 30 seconds by the mobile app. In order to compensate for possible time-skew between the client and the server, we allow an extra token before and after the current time. This allows for a time skew of up to 30 seconds between authentication server and client. If you experience problems with poor time synchronization, you can increase the window from its default size of 3 permitted codes (one previous code, the current code, the next code) to 17 permitted codes (the 8 previous codes, the current code, and the 8 next codes). This will permit for a time skew of up to 4 minutes between client and server. Do you want to do so? 
    * (y/n) n
  * If the computer that you are logging into isn't hardened against brute-force login attempts, you can enable rate-limiting for the authentication module. 
By default, this limits attackers to no more than 3 login attempts every 30s. Do you want to enable rate-limiting 
    * (y/n) y
* During this process you will be given a QR code to scan or a code to enter in the Google Authenticator mobile app, do so on your phone.
* Edit the ssh authentication file: ` sudo vi /etc/pam.d/sshd `
  * At the bottom of the file, add: ` auth required pam_google_authenticator.so nullok `
  * This is an option that will allow users without google authentication to login without MFA
* Then edit the SSH config file: ` sudo vi /etc/ssh/sshd_config `
  * Change ` ChallengeResponseAuthentication no ` to ` ChallengeResponseAuthentication yes `
* Restart ssh to enact the changes: ` sudo systemctl restart sshd.service `

***

### Proceed to [[ Project 1: Testing ]]
or
### Back to [[ Project 1 ]]
