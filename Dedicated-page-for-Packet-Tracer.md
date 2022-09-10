This page includes useful references for packet tracer:   
**CIOS command modes**  
User exec mode (basic): router>   
Privileged mode (advanced, use command "enable"): router#  
Global config (conf t, router as a whole): router(config)#   
Enter the interface command (with a specific interface, such as interface ethernet 0) from   
global configuration mode: router (config-if)#   

***
I could have also used the following commands to configure the VLANs without GUI. For example VLAN 110:
```
enable
conf t
vlan 110
name Student
```
```
(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)
```

For example of above, I could use the following commands, in order, to change the VLAN 100 range:
```
enable 
conf t
interface range FastEthernet 0/4-12
switchport access vlan 100
```

Example breakdown (from top to bottom):
1. Go into privilege mode on router (Advanced user, should change router name from "router>" to "router#")
2. Go to global config for the router (Configure router as a whole, should change router name from "router#" to "router(config)#")
3. Define a range of ports to configure at once (Should change router name)
4. Define the VLAN for the range of ports

I got a multi-layer switch to act as a router. To do this, I used the following commands **(THE LAST TWO MUST BE REPEATED PER VLAN)**:   
```
enable
conf t
ip routing
interface vlan 100
ip address 10.25.100.1 255.255.255.0
```

Example breakdown (from top to bottom):
1. Go into privilege mode on router (Advanced user, should change router name from "router>" to "router#")
2. Go to global config for the router (Configure router as a whole, should change router name from "router#" to "router(config)#")
3. I turn on routing
4. I go into the VLAN interface (Should add "(config-if)")
5. Set the IP and netmask for the VLAN (100) on the switch