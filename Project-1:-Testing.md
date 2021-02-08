

[Video Demo of Test Commands](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=48a3d597-b337-42de-bc66-acc90092650c)
***

| Test  | Location | Description/Objective | Command  |
| -| - | - | - |
| 1 | ubuntu(wan) | Curl vyos1's WAN interface (eth0), it should return web01 | ` curl http://10.0.17.21 ` |
| 2 | ubuntu(wan) | Curl vyos2's WAN interface (eth0), it should return web01 | ` curl http://10.0.17.61 ` | 
| 3 | ubuntu(wan) | Curl VRRP's WAN interface it should return web01 | ` curl http://10.0.17.81 ` |
| 4 | ubuntu(wan) | Examine the arp table to test the functionality of VRRP, should show vyos1 | ` arp -a  `| 
| 5 | ubuntu(wan) | Create an ssh conection to web01 using MFA | ` ssh jared@10.0.17.81 ` | 
| 6 | xubuntu(lan)| Test dns & internet then use ARP to show VRRP | ` arp -a ` |
| 7 | vCenter | Primary gateway failure check (uncheck interface on vyos01) | Disconnect interface, rerun tests 1-4 |
| 8 | xubuntu(lan) | Use tracepath to show each step along route to champlain.edu | ` tracepath -m 3 champlain.edu ` |
### Back to [[ SEC 440: System Security SP21 ]]