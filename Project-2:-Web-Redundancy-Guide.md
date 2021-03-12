## Web02 Configuration
This process is going to be very similar to how I set up the Web01 in Project one. However I will be making an addition to the ` index.html ` page to include the hostname for testing purposes. The following section will therefor be pretty redundant, but never the less, part of my configuration.
### Basic CentOS Configuration
* `adduser jared`
* ` passwd jared `
* ` usermod -aG wheel jared `
* ` vi /etc/ssh/sshd_config `
  * Change the line: `#PermitRootLogin yes ` to `PermitRootLogin no `

### Apply Network Configurations
* ` nmtui `
```
Addresses: 10.0.5.101/24
Gateway: 10.0.5.1
DNS: 10.0.5.1
```
* Before closing NMTUI, set the system hostname: ` web02-jared `
* OK and exit until logged out, then log back in using the new priviledged user account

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
  *  Using a text editor you can make a html website here: 
``` 
<html>
<h1>Welcome to Jared's SEC-440 Site</h1>
<body>
<p> Hostname is: web02-jared  </p>
</body>
</html>

```
* After updateing the index.html restart apache to enact the changes: ` systemctl restart httpd `
  
## Update Firewalls for OPT Network

* DNS Forwarding, allow-from 10.0.17.0 and listen address 10.0.17.81. Both vyos
* NAT OPT to WAN 10.0.6.0/24 on both

## High Availability Proxy Setup
* Set the netplan: ` sudo vi /etc/netplan/00-installer-config.yaml ` 
  * Netplan for ha1
```
# Jareds HAProxy1 Netplan
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
     dhcp4: no
     addresses: [10.0.6.11/24]
     gateway4: 10.0.6.1
     nameservers:
       addresses: [10.0.6.1]
 ```
  * Netplan for ha2
```
# Jareds HAProxy2 Netplan
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
     dhcp4: no
     addresses: [10.0.6.12/24]
     gateway4: 10.0.6.1
     nameservers:
       addresses: [10.0.6.1]
 ```
* apply the netplan: ` netplan apply `
* Update the servers: ` sudo apt-get update ` 

### Configuring High Availability with Keepalived
keepalived uses VRRP (Virtual Router Redundancy Protocol) which I was able to use in establishing VYOS redundancy in [[ Project 1 ]]

* Install keepalived: ` sudo apt-get install keepalived `
* Keepalive config: ` sudo vi /etc/keepalived/keepalived.conf `
  * Keepalived config for ha1
```
root@HAProxy1-jared:~# cat /etc/keepalived/keepalived.conf
vrrp_instance VI_1 {
        state MASTER
        interface ens160
        virtual_router_id 51
        priority 255
        advert_int 1
        authentication {
              auth_type PASS
              auth_pass 1878
        }
        virtual_ipaddress {
              10.0.6.10/24
        }
}
```
  * Keepalived config for ha2
```
champuser@HAProxy2-jared:~$ cat /etc/keepalived/keepalived.conf   
vrrp_instance VI_1 {
        state BACKUP
        interface ens160
        virtual_router_id 51
        priority 254
        advert_int 1
        authentication {
              auth_type PASS
              auth_pass 1878
        }
        virtual_ipaddress {
              10.0.6.10/24
        }
}
```
* Start the keepalived service: ` sudo service keepalived start `
* Check the network address on both systems: ` ip-brief address show `
  * The primary server will show both it's own address and the VIP (Virtual IP)
```
root@HAProxy1-jared:~# ip -brief address show
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens160           UP             10.0.6.11/24 10.0.6.10/24 fe80::250:56ff:feb3:4963/64
```
  * The secondary server will only its own address
```
root@HAProxy2-jared:~# ip -brief address show
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens160           UP             10.0.6.12/24 fe80::250:56ff:feb3:ef1b/64
```

## Useful Sources
* Redhat: [Using Keepalived for managing simple failover in clusters](https://www.redhat.com/sysadmin/ha-cluster-linux)


***

### On to [[ Project 2: Testing ]]

**Or**

### Back to [[ Project 2: Base Networking ]]

**Or**

### Back to [[ Project 2: Web Redundancy ]]

