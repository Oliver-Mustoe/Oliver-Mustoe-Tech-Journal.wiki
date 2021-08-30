This section will detail the steps I took to configure the PfSense firewall.
# Notes
## Pre-setup
First I made sure that the PfSense firewall had the correct settings in its "VM Hardware" section. Specifically that Network adapter 1 was selected as "DNE255-WAN" and Network adapter 2 was selected as "DNES-255-LAN-oliver.mustoe". With this configured correctly it should look like this:  

![pre-setup-picture1](https://user-images.githubusercontent.com/71083461/131391143-3f86a77c-b4e6-479b-8f54-60c7fa92dd20.PNG)  

## Setup
### Step 1: Interfaces
As a precautionary step I first double checked that the interfaces were assigned in the same order as they appear in the VMWare configuration, WAN with the first interface and LAN in the second.

In "VM Hardware" I looked in the dropdown section for the Network adapters and found the MAC address assigned to the ports. After recording these I went into the Firewall's console and Entered the option 1 to assign the interfaces.
* em0 assigns to Network adapter 1's MAC address
* em1 assigns to Network adapter 2's MAC address

**Do not configure the VLANs, and if prompted for optional interface select "ENTER"**
### Step 2: Set interface IP
After checking that the interfaces were assigned in the same order as they appear in the VMWare configuration I set the interface IP Address selecting the option 2.  
**In the instructions it says to config the WAN interface, ignore this as it is already set**  
I then selected option 2, the LAN interface - em1, and followed the following steps:  
Select no for DHCP 
1. Input the LAN IP address as 10.0.5.2 
2. Use a 24 bit subnet mask 
3. Leave the upstream gateway blank 
4. Leave IPv6 config blank 
5. Do not enable LAN DHCP server 
6. Do not revert to HTTP  


**After these two steps you should complete the Windows setup here: [[Windows 10 workstation setup]]**