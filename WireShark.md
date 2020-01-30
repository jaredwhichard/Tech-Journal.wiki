### Description
WireShark is an open source packet tracer that allows you to analyze the network traffic and individual packets. WireShark is the most popular packet analyzer and the scope is seemingly limitless, the difficulty is parsing the data that it captures. WireShark captures can record hundreds of thousands of packets per minute and the best way to find the data that you need is by using filters. 
***
### Installation
* Windows Install https://www.wireshark.org/#download

### Resources 
* [WireShark Wiki](https://wiki.wireshark.org/)
* https://www.hackingarticles.in/understanding-nmap-scan-wireshark/

### Filter Examples
* Tcp.port == 80 
  * Filters for port 80, AKA http
* bootp
  * Fliters DHCP Packets on port 66 and 67. bootp is a legacy service that used those ports.

