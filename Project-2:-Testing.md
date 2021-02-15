[Video Demo of Test Commands]()
***

| Test  | Location | Description/Objective | Command  |
| -| - | - | - |
| 1 | ubuntu(wan) | Curl VRRP's WAN interface it should return web01 | ` curl http://10.0.17.81 ` |
| 2 | ubuntu(wan) | After bringing down the primary router, repeat test #1 | ` curl http://10.0.17.81 ` | 
| 3 | ubuntu(wan) | After bringing down the primary web server, repeat test #1 | ` curl http://10.0.17.81 ` |
| 4 | ubuntu(wan) | After bringing down the primary proxy server, repeat test #1 | ` curl http://10.0.17.81 ` | 

### Back to [[ SEC 440: System Security SP21 ]]