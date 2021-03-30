# Wireguard & NoWire
During this lab I will be implementing a Wireguard VPN tunnel with the [NoWire](https://github.com/thedunston/nowire) module created by Professor Dunston. 


## EC2 Peer in AWS

* Launch a new instance in the AWS console 
* Select Ubuntu Server 20.04 with the free tier
* Create a new security group named ` WireGuard-Securitygroup `
* And Launch the instance
* Add Inbound rules to the Security Group
* Connect to the instance via SSH: ` ssh -i "e2ckey.pem" ubuntu@ec2-3-89-254-2.compute-1.amazonaws.com `
* Add a new user to the system: ` adduser jared `
* Make this user a sudo user: ` usermod -aG sudo jared `
* Then switch to this new user: ` su - jared `


***


### Back to [[ SEC 440: System Security SP21 ]]