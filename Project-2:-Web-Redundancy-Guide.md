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
  
