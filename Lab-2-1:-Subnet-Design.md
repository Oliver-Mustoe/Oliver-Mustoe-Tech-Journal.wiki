In this lab, we designed a network for a school in packet tracer.

# Notes
### Design Addressing
First I was given the IP allocation of 10.7.0.0/16 and filled out a addressing table seen below.   
(**NOTE:** Columns Network, Netmask, Router Address were filled out by me. The rest was given. Also, "Router Address" = "Default Gateway")   
| VLAN | VLAN_NAME   | Hosts Needed | Network       | Netmask         | Router Address |
|------|-------------|--------------|---------------|-----------------|----------------|
| 130  | StuLab1     | 35           | 10.7.12.64/26 | 255.255.255.192 | 10.7.12.65     |
| 140  | StuLab2     | 35           | 10.7.12.0/26  | 255.255.255.192 | 10.7.12.1      |
| 100  | FacStaff    | 200          | 10.7.11.0/24  | 255.255.255.0   | 10.7.11.1      |
| 1    | Management  | 250          | 10.7.10.0/24  | 255.255.255.0   | 10.7.10.1      |
| 110  | Student     | 450          | 10.7.8.0/23   | 255.255.254.0   | 10.7.8.1       |
| 210  | FSWireless  | 650          | 10.7.4.0/22   | 255.255.252.0   | 10.7.4.1       |
| 200  | StuWireless | 900          | 10.7.0.0/22   | 255.255.252.0   | 10.7.0.1       |

### Building the network
After getting the professor to check my work, I opened the assigned packet tracer file.   
Below is a image of that file in the beginning:   
![image](https://user-images.githubusercontent.com/71083461/188510999-4884099b-3b07-4110-8faa-3f12a221aadb.png)   

For each Edge Switch, I added the following to the VLAN database (config > VLAN database) and added the following:
* 100 - FacStaff
* 110 - Student

And to the East-02 switch ONLY I added the following in it's VLAN database:
* 130 - StuLab1

And to the West-02 switch ONLY I added the following in it's VLAN database:
* 140 - StuLab2

(**NOTE:** I could have also used the following commands to configure the VLANs without GUI. For example VLAN 110:
```
enable
conf t
vlan 110
name Student
```
)

Then I set set the appropriate VLANS for the appropriate ports according to below:
* All switches = VLAN 100 (ports 4-12) and VLAN 110 (ports 13-20)
* East-Edge-02 = VLAN 130 (ports 21-24)
* West-Edge-02 = VLAN 140 (ports 21-24)

I did this through using the following commands:
```
(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)
```

For example I could use the following commands, in order, to change the VLAN 100 range:
```
enable 
conf t
interface range FastEthernet 0/4-12
switchport access vlan 100
```
Steps in English:
1. Go into privilege mode on router (advanced user, should change router name from "router>" to "router#")
2. Go to global config for the router (Configure router as a whole, should change router name from "router#" to "router(config)#")
3. Define a range of ports to configure at once (Should change router name)
4. Define the VLAN for the range of ports

I then did the following to each End User Device:
* Assign FacStaff PC's IP's from VLAN 100
* Assign Student PC's IP's from VLAN 110
* Assign Lab PC's appropriate IP's

(**NOTE:** Make sure netmask and gateway are correct, use table above for IPs from right VLANs, router address is default gateway)

I then used copper cable to attach end devices to their apprioprate switches (MAKE SURE TO USE THE RIGHT PORT!!!)   

Then I pinged devices on the same VLAN and the same switch, works, and pinged different VLANs and/or different switch, did not work.   

