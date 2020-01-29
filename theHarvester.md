### Description
Early Stage Recon tool designed to gather emails, subdomains, hosts, employee names, open ports and banners from different public sources.
Possible Situational Usefulness: Searching for the employees of the target and their title on LinkedIn 
***
### Installation
* Comes packed with Kali

### Resources 
* https://www.darknet.org.uk/2012/01/theharvester-gather-e-mail-accounts-subdomains-hosts-employee-names-information-gathering-tool/

### Command Line Input Examples
Syntax: theHarvester -d [domain name] -l [limit the number of results] -b [data source bing, google, linkedin, twitter]
* theharvester -d unity.edu -l 500 -b google
  * Good amount of data
* theharvester -d unity.edu -l 500 -b threatcrowd
  * Highly efficient and lots of results
* theharvester -d unity.edu -l 100 -b dogpile
  * Not efficient, drop the limit significantly. Came up with very little data.
* theharvester -d unity.edu -l 500 -b google-certificates
  * Came up with very little data.
