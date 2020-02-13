### Class: [[NET 330: Network Design SP20]]
### Week: 5
### Day: Thursday
## Class Activities / Labs
1. Lab 5-1 NAT Configuration - Static NAT 
2. Lab 5-2 NAT Configuration - PAT 
3. Lab 5-3 NAT LAB 3- Champlain Example Lab 
# Topic: Network Scanning
### [[Tools]] Used
[[Packet Tracer]]
***

## Notes

### Set a route for router 1 to find the switch  

```
Router>enable  
Router#configure terminal  
Router(config)#hostname R1  
R1(config)#interface fastethernet 0/0  
R1(config-if)#ip address 10.0.0.1 255.0.0.0  
R1(config-if)#no shutdown  
R1(config-if)#exit  
R1(config)#interface serial 0/0/0  
R1(config-if)#ip address 20.0.0.2 255.0.0.0  
R1(config-if)#no shutdown  
R1(config-if)#exit
```  
### Configure the reverse, from lab 1 there are some clock and bandwidth settings to configure due to the type or router to router serial connection
```
Router>enable  
Router#configure terminal  
Router(config)#hostname R0  
R0(config)#interface fastethernet 0/0  
R0(config-if)#ip address 30.0.0.1 255.0.0.0  
R0(config-if)#no shutdown  
R0(config-if)#exit  
R0(config)#interface serial 0/0/0  
R0(config-if)#ip address 20.0.0.1 255.0.0.0  
R0(config-if)#clock rate 64000  
R0(config-if)#bandwidth 64  
R0(config-if)#no shutdown  
R0(config-if)#exit
```
### Configure Routing
`R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1`
and router 2
`R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2`
### Configure a statin NAT on router 1, establish inside and outside
```
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```
#### Then make the static rule
`R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1`
