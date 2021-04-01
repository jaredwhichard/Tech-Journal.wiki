# Wireguard & NoWire
During this lab I will be implementing a Wireguard VPN tunnel with the [NoWire](https://github.com/thedunston/nowire) module created by Professor Dunston. 


## EC2 Peer in AWS

* Launch a new instance in the AWS console 
* Select Ubuntu Server 20.04 with the free tier
* Create a new security group named ` WireGuard-Securitygroup `
* And Launch the instance
* Add Inbound rules to the Security Group

## Start Configuring the VPN Server

* Connect to the instance via SSH: ` ssh -i "e2ckey.pem" ubuntu@ec2-3-89-254-2.compute-1.amazonaws.com 
* Add a new user to the system: `sudo adduser jared `
  * Configure a password and optionally input further information.
* Make this user a sudo user: ` sudo usermod -aG sudo jared `
* Set the hostname: ` sudo hostnamectl set-hostname VPN01-jared `
* Exit out of this session and connect with the new user account` ssh -i "e2ckey.pem" jared@ec2-18-207-112-27.compute-1.amazonaws.com `
* Elevate to root: ` sudo -i `

## Create a Self-Signed certificate for Apache


### Install Apache
* Update the available packages:  ` sudo apt update `
* Install apache2: ` sudo apt install apache2 `
* Install php: ` sudo apt install php libapache2-mod-php `
* Trigger index.php instead of index.html: ` sudo vi /etc/apache2/mods-enabled/dir.conf `
  * Move index.php to the second file after DirectoryIndex, the config shold be edited to look like the one below:
```
<IfModule mod_dir.c>
    DirectoryIndex index.php index.html index.cgi index.pl index.xhtml index.htm
</IfModule>
```

* Restart apache to enable the changes: ` sudo systemctl restart apache2 `
* Check the status: ` sudo systemctl status apache2 `
  * Press ` Q ` to exit the status reading



* Create a key and certificate pair: ` sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt `
  * You will be prompted to enter some details to be included in the certificate, I entered the following and left the remianing blank:
    * Country Name (2 letter code) [AU]: ` US `
    * State or Province Name (full name) [Some-State]: ` Vermomt `
    * Locality Name (eg, city) []: ` Burlington `
    * Common Name (e.g. server FQDN or YOUR name) []: _server_IP_address__
* ` sudo vi- /etc/apache2/conf-available/ssl-params.conf `
   * The config I used comes from DigitalOcean and should be pasted into the file:
```
SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
SSLProtocol All -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
SSLHonorCipherOrder On
# Disable preloading HSTS for now.  You can use the commented out header line that includes
# the "preload" directive if you understand the implications.
# Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
Header always set X-Frame-Options DENY
Header always set X-Content-Type-Options nosniff
# Requires Apache >= 2.4
SSLCompression off
SSLUseStapling on
SSLStaplingCache "shmcb:logs/stapling-cache(150000)"
# Requires Apache >= 2.4.11
SSLSessionTickets Off
```

* The default Apache SSL Virtual Host file needs to be changed, before doing so it is best practice to male a backup of the original: ` sudo cp /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-available/default-ssl.conf.bak `

* Open the default Apache SSL Virtual Host file and edit it to look like the following:
```
<IfModule mod_ssl.c>
        <VirtualHost _default_:443>
                ServerAdmin your_email@example.com
                ServerName server_domain_or_IP

                DocumentRoot /var/www/html

                ErrorLog ${APACHE_LOG_DIR}/error.log
                CustomLog ${APACHE_LOG_DIR}/access.log combined

                SSLEngine on

                SSLCertificateFile      /etc/ssl/certs/apache-selfsigned.crt
                SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key

                <FilesMatch "\.(cgi|shtml|phtml|php)$">
                                SSLOptions +StdEnvVars
                </FilesMatch>
                <Directory /usr/lib/cgi-bin>
                                SSLOptions +StdEnvVars
                </Directory>

        </VirtualHost>
</IfModule>
```

* ` sudo apache2ctl configtest `
* ` sudo systemctl restart apache2 `


## Initialize Wireguard using NoWire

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