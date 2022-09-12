In this lab, we added DHCP to the network we created in [[Lab 2-1: Subnet Design]], also the table in the lab is HEAVILY referenced.

# Notes
### Lab 3-2
First I added a generic server on the Management VLAN, "End Devices" > "Generic Server" (3rd from left) to the left of the East Core switch.   

Then I gave an IP address from my Management VLAN subnet (10.7.10.2 with a mask of 255.255.255.0) and set the default gateway to a IP in my subnet table (10.7.10.1).   

Then on the East-Core-Switch Fast Ethernet port 0/3, I configured it as an access port for VLAN 1.

I then used the following commands to set an IP address from my Management subnet with the commands:
```
enable
conf t
ip routing
interface vlan 100
ip address 10.7.10.1 255.255.255.0
no shutdown
```
See [[Lab 2 1: Subnet Design]] for command breakdown.

Then I used Copper-Crossover cable to connect the DHCP server to the East-Core-Switch on Fast Ethernet port 0/3. After this, I could ping from the DHCP server to any end-device on the network.
### Lab 3-3
First I renamed my DHCP server to "DHCP-01", then I went to the Services tab and enabled DHCP.   

Then I set the following configurations for the following pools:
**NOTE:** serverPool is the default pool and will be the pool for VLAN 1 Management
