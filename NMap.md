### Description
Nmap is a free and open-source tool for network and port scanning. It's primary function is to probe a network to test for available hosts and the status of their ports, but the scans can be tailored to suit your individual need.
***
### Installation
* 

### Resources 
*

### Command Line Input Examples
* nmap 192.168.4.243/24
  * Default scan
* nmap -p 1-65535 -T4 -A -v 192.168.4.243/24
  * VERBOSE, this will take some time. Gave way too much data for the example.
* nmap -sT -T5 -F -Pn 192.168.4.240/28
* nmap -sT -T5 -F -Pn -iL OpenIPs.txt
* nmap -sT -T5 -F -Pn -iL OpenIPs.txt
## Use Cases
1. [[Jan-22-2020 Notes]]