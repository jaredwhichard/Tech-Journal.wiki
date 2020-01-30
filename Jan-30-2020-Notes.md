### Class: [[NET 330: Network Design SP20]]
### Week: 3
### Day: Thursday
## Class Activities / Labs
1.
# Topic: Network Scanning
### [[Tools]] Used

***

# Notes
## Wireshark
Wireshark filter for DHCP: bootp
## DHCP
DHCP should Provide a dynamic IP Address, Subnet Mask, DNS Server, and Gateway.
### A Helpful acronym to remember the DHCP initialization process is DORA
  * Discover: To request DHCP the host Sends a Broadcast(255.255.255.255), DHCP Discover
  * Offer: The Broadcast has been sent to everything on layer 2, the DHCP server responds with an Offer of an IP Address. If the DHCP server is outside the local layer 2, a Relay Agent is used, in some cases the Default Gateway acts as this Relay Agent
  * Request: Security to make it more challenging for Addresses to be spoofed. Helps in the case of DHCP redundence. If there are multiple DHCP servers, they would each send their own offer, the Request is sent from the Host to the offer that they request.
  * Acknowledge: Lets the DHCP server know that it's Offer has been accepted.
### Lease: Addresses aren't permanent, they have a time called a lease time. Lease times are set by the administrator. This makes sure that there is less wasted addresses. Leases attempt to renew when they expire. 
Examples of lease times:
 * Long Lease: If a host is hardwired that host isn't likely to go offline
 * Short Lease: A network with a large amount of turnover, the Addresses my run out if to many hosts connect and with people coming and going, some of those Addresses are only in use for short periods of time.