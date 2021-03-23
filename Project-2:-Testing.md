[Video Demo of Test Commands]()
***
All test preformed from xubuntu-wan, ssh sessions utilized.
| Test  | Location | Description/Objective | Command  |
| -| - | - | - |
| 1 | ubuntu(wan) | Curl VRRP's WAN interface it should return web01 | ` curl http://10.0.17.81 ` |
| 2 | ubuntu(wan) | Curl VRRP's WAN interface again it should return web02 | ` curl http://10.0.17.81 ` |
| 3 | ssh -> vyos01 | Check to see which router is the primary, vyos01 should indicate that it's state is master | ` show interfaces ` & ` show VRRP ` |
| 4 | ssh -> vyos02 | Check to see which router is the backup, vyos02 should indicate that it's state is backup | ` show interfaces ` & ` show VRRP ` | 
| 5 | vcenter |  | power down vyos01 |
| 6 | ubuntu(wan) | Repeat the curl to VRRP's WAN interface it should return web01 | ` curl http://10.0.17.81 ` |
| 7 | ssh -> vyos02 | With vyos01 down, check that vyos02 is the master | ` show interfaces ` & ` show VRRP ` | 
| 7 | ssh -> vyos02 | With vyos01 down, check that vyos02 is the master | ` show interfaces ` & ` show VRRP ` | 

|  |  |  |

### Back to [[ SEC 440: System Security SP21 ]]