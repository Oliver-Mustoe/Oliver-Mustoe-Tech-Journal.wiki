In this Lab we configured a DHCP service on dchp01-firstname
# Prerequisites:
You should have completed "[[SYS255-Entry for: Introduction to Linux]]" and its prerequisites.

# Setup notes
As the setup is quite uniform, it is contained all on 1 page:  

[[DHCP Setup Notes]]

# Items
* BOOTP - Bootstrap Protocol (BOOTP) is a host configuration protocol that DHCP is based on. In this protocol MAC addresses are used to identify clients where they are assigned specific IP addresses. What differentiates it from DHCP is BOOTP does not have dynamic address assignment, meaning each client must be identified in a limited amount of config information in the configuration.

**SOURCES:** https://www.ibm.com/docs/en/i/7.2?topic=services-bootp,  

https://docs.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-top
* Lease -  The lease in DHCP is the amount of time in which a client holds IP address information, when expired the client must obtain renew it.

**SOURCE:** https://www.networkworld.com/article/3299438/dhcp-defined-and-how-it-works.html
* Relay -  The relay is a router/host that listens for broadcasted client messages on the network an proceeds to forward them to a server. This server will then send responses back through the relay, who will then pass them along to the client. This can be used to centralize servers used for DHCP.

**SOURCE:** https://www.networkworld.com/article/3299438/dhcp-defined-and-how-it-works.html