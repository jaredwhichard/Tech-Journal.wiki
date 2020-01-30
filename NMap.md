### Description
Nmap is a free and open-source tool for network and port scanning. It's primary function is to probe a network to test for available hosts and the status of their ports, but the scans can be tailored to suit your individual need.
***
### Installation
* Preloaded on Kali
* https://nmap.org/download.html

### Resources 
* https://hackertarget.com/nmap-cheatsheet-a-quick-reference-guide/
* https://www.shellhacks.com/20-nmap-examples/

### How to use
* -iL parameter
  * Scans targets from a text file, specific host addresses are put into a txt file and they will be used as the target of the scan
  * nmap -sT -T5 -iL OpenIPs.txt
  * OpenIPs.txt is a list of space or break separated addresses: 192.168.4.241 192.168.4.242 192.168.4.243 192.168.4.244 
* T1-T5 Scan Frequency
  * The speed of the scan can be affected with this variable. T1 represents the slowest possibility and is very unlikely to be noticed. T5 is the fastest and might cause the scan to encounter some issues because of the speed of request, this is used if you don't mind being noticed.
* Vs, details the options detects what services are running on which ports.
* O Attempts to detect the operating system, this is not always accurate but Nmap has a very large database of possible OS's.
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