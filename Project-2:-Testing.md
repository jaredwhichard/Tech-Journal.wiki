[Video Demo of Test Commands]()
***

| Test  | Location | Description/Objective | Command  |
| -| - | - | - |
| 1 | xubuntu-wan | Curl VRRP's WAN interface it should return web01 | ` curl http://10.0.17.81 ` |
| 2 | xubuntu-wan | Curl VRRP's WAN interface again it should return web02 | ` curl http://10.0.17.81 ` |
| 3 | xubuntu-lan ssh -> vyos01 | Check to see which router is the primary, vyos01 should indicate that it's state is master | ` show interfaces ` & ` show VRRP ` |
| 4 | xubuntu-lan ssh -> vyos02 | Check to see which router is the backup, vyos02 should indicate that it's state is backup | ` show interfaces ` & ` show VRRP ` | 
| 5 | vcenter | to ensure that VRRP is still working, simulate a failure of the primary router | power down vyos01 |
| 6 | xubuntu-wan | Repeat the curl to VRRP's WAN interface it should return web01 | ` curl http://10.0.17.81 ` |
| 7 | xubuntu-lan ssh -> vyos02 | With vyos01 down, check that vyos02 is the master | ` show interfaces ` & ` show VRRP ` |
| 8 | vcenter | Simulate a failure of the a webserver | power down web01 | 
| 9 | xubuntu-wan | Repeat the curl to VRRP's WAN interface it should return web02 | ` curl http://10.0.17.81 ` |
| 10 | xubuntu-lan ssh -> ha01 | check that VRRP is working on the high availability proxy ha01 | ` ip addr ` |
| 11 | xubuntu-lan ssh -> ha02 | check that VRRP is working on the high availability proxy ha02 | ` ip addr ` |
| 12 | vcenter | Simulate a failure of the a ha01 | power down ha01 | 
| 13 | xubuntu-lan ssh -> ha02 | With ha01 down, check that ha02 is the primary | ` ip addr ` |
| 14 | xubuntu-wan | Repeat the curl to VRRP's WAN interface it should return web02 | ` curl http://10.0.17.81 ` |
|  |  |  |

### Back to [[ SEC 440: System Security SP21 ]]