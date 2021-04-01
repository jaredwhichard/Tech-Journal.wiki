# Wireguard & NoWire
During this lab I will be implementing a Wireguard VPN tunnel with the [NoWire](https://github.com/thedunston/nowire) module created by Professor Dunston. 


## EC2 Peer in AWS

* Launch a new instance in the AWS console 
* Select Ubuntu Server 20.04 with the free tier
* Create a new security group named ` WireGuard-Securitygroup `
* And Launch the instance
* Add Inbound rules to the Security Group
* Connect to the instance via SSH: ` ssh -i "e2ckey.pem" ubuntu@ec2-3-89-254-2.compute-1.amazonaws.com 
* Add a new user to the system: `sudo adduser jared `
* Make this user a sudo user: ` sudo usermod -aG sudo jared `
* Then switch to this new user: ` su - jared `
* Elevate to root: ` sudo -i `
* Set the hostname: ` sudo hostnamectl set-hostname VPN01-jared `
* Relog
* Follow the NoWire quickstart guide: 
```
apt update
apt install apache2 php php-ssh2 php-sqlite3 sqlite3 php-mbstring php-imagick jq bc qrencode
git clone https://github.com/thedunston/nowire.git
cd nowire/
HEADLESS_INSTALL=y sudo ./wireguard-server.sh --install
sudo bash nowire-setup.bash
visudo
     (add the line below and change 'hostname' to your webserver's hostname)
www-data hostname = NOPASSWD: /bin/bash /var/peers/wireguard-nowire/tmp/wg-add.bash
     (exit visudo)
wg-quick up wg0
sudo systemctl enable wg-quick@wg0
```
View the VPN with: ` sudo ./wireguard-server.sh `

** On the client: apt update
* apt install apache2 php php-ssh2 php-sqlite3 sqlite3 php-mbstring php-imagick jq bc qrencode
* git clone https://github.com/thedunston/nowire.git
* cd nowire/
* sudo bash client-nowire.sh -h
* sudo bash client-nowire.sh -i


***


### Back to [[ SEC 440: System Security SP21 ]]