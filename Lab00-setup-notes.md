This section details how I created a simple network with a Firewall, an Active Directory on Windows Server Core, a Windows 10 workstation, and installing management tools on a Windows 2019 Server as a foundation for future SYS-265 labs.

# Notes
## FW01
First edited the VM hardware settings for fw01 and set the following settings:
* Network Adapter 1 set to SYS-265-01-WAN
* Network Adapter 2 set to SYS-265-01-LAN-oliver.mustoe  
(**NOTE:** If there is not a Network adapter 2, click on the upper right ADD NEW DEVICES > click Network Adapter > then press OK > then edit the settings again like above for the second adapter)  

After this I booted up fw01 and edited the interfaces, option 1, to match the following:
* WAN interface assigned to em0
* LAN interface assigned to em1
(**NOTE:** Do not configure VLANs, and if prompted for optional interface select "ENTER")  

Then I selected option 2 and set the following settings:  
**WAN interface - em0**
* Press 'N' for no DHCP
* Set the interface's IPV4 address to 10.0.7.113
* Set the interface's IPV4 subnet bit count to a 24 bit count
* IPv4 upstream gateway address of 10.0.17.2
* Press 'N' for no DHCP6
* When prompted for a new WAN IPv6 address press 'ENTER' on the keyboard to skip
* Press 'N' for no HTTP as the webConfigurator protocol  

**LAN interface - em1**
* Press 'N' for no DHCP
* Set the interface's IPV4 address to 10.0.7.2
* Set the interface's IPV4 subnet bit count to a 24 bit count
* Press 'ENTER' on the upstream gateway prompt
* Press 'ENTER' Leave IPv6 config blank
* Press 'N' to not enable LAN DHCP server
* Press 'N' for no HTTP as the webConfigurator protocol 