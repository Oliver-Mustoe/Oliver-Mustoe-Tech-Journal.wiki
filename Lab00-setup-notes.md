This section details how I created a simple network with a Firewall, an Active Directory on Windows Server Core, a Windows 10 workstation, and installing management tools on a Windows 2019 Server as a foundation for future SYS-265 labs.

# Notes
## FW01
First I edited the VM hardware settings for fw01 and set the following settings:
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

To test that this configuration was working, I selected option 8 for Powershell and saw if I could ping google.com with the command "ping google.com".  

## WKs01: Part 1
First I edited the VM hardware settings for fw01 and set the following setting:
* Network adapter 1 set to SYS-265-01-LAN-oliver.mustoe

I then saved these settings and booted up the machine, if it asks for “Connect Now to Save Time Later” > Select No and if you can adjust privacy settings turn everything off, and logged in with the default Windows 10 credentials, found [here](https://docs.google.com/document/d/1h97gchVRnHQyo4mL3GtkHYTuKJqeFtwbqCwcLnZ1Reo/edit).  

The first things I did was set a static IP address for WKS01 with the following route: Click the network icon in the lower left > Click "Network & Internet settings" > Scroll and click "Change adapter options" > Right click "Ethernet0" and select "Properties" > Click on "Internet Protocol Version 4 (TCP/IPv4)" and selected "Properties" > and then set the following information:
* IP address: 10.0.5.100
* Subnet mask: 255.255.255.0
* Default gateway: 10.0.5.2
* Preferred DNS server: 10.0.5.2  

