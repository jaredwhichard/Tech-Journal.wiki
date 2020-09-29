# Troubleshooting Guide from Enterprise Security & Controls

1. Check you "Cables", in a vCenter environment ensure that interfaces have been assigned to the appropriate network, in VMware check the network adapter settings.

2. Check you interfaces for correct IP address, Default Gateway, DNS Server, and cidr notation. This is done differently on all operating systems.
   * On centos `nmtui` opens a gui to change network settings. `ifconfig` will show the adapter settings. MAKE SURE that the appropriate cidr notation follows the IP address.
   * On VYOS `show interfaces` shows the network assignments for the interfaces. `show system gateway-address` Shows the default gateway. `show system name-server`

3. If traffic isn't able to traverse the network properly still there's likely a firewall issue. 
   * Use a network diagram like the one on the homepage of this tech journal to visualize which zones the traffic will be traversing.
   * Check the logs in the firewalls for blocked traffic, these can be dense to read through, but will likely help identify the issue.
      * On your VYOS firewall, look at your most recent logs with: ` tail /var/log/messages `
      * You can also search for specific events: ` tail /var/log/messages | grep 172.16.50.3 `

