# Troubleshooting Guide from Enterprise Security & Controls

1. Check you "Cables", in a vCenter environment ensure that interfaces have been assigned to the appropriate network, in VMware check the network adapter settings.

2. Check you interfaces for correct IP address, Default Gateway, DNS Server, and cidr notation. This is done differently on all operating systems.
  * On centos `nmtui` opens a gui to change network settings. `ifconfig` will show the adapter settings. MAKE SURE that the appropriate cidr notation follows the IP address.
  * On VYOS `show interfaces` shows the network assignments for the interfaces. `show system gateway-address` Shows the default gateway. `show system name-server`