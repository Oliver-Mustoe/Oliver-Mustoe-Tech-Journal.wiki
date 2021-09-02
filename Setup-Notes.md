This page will detail all the steps I took in Lab-2
# Server 2019
This section will detail the steps I took to setup the Active Directory VM
### Notes
First I edited the virtual machines properties in "VM Hardware" and adjusted the Network adapter 1 to have "DNES-255-LAN-oliver.mustoe" selected.  
I then stared the VM via "Launch Remote Console" **(The VM will prompt you to press ctrl-alt-delete, use ctrl-alt-insert instead for VMware)** and then proceded with the setup of the VM with default setting except for:  

* Product Key > Do this later **Don't remember running into this but still good to know**
* Set a Administrator password - **REMEMBER THIS**

# Host and Network Configuration
This section will detail the steps I took to configure the server

### Notes

When I launch the VM Server Manager this comes up automatically, but incase it doesn't search for "Server Manager" in the search bar.  

I went to Local Server Manager, left selection bar, and set the following:  

**To access this click near "Ethernet0" in properties or paste "Control Panel\Network and Internet\Network Connections" into the address bar in control panel > Right click ethernet > properties **

* IP Address:  10.0.5.5
* Netmask: 255.255.255.0
* Gateway 10.0.5.2 (Make sure fw01 is running).
* DNS 10.0.5.2
* Discoverable option.  If this dialog shows up, select Yes for those systems on your LAN.
* Time should be set to UTC-5:00 Eastern Time (US & Canada)
* Computer name:  ad01-yourname (make sure you get this right).  

**Double check these as it is easy to mistype** after all this I rebooted and the config should looked like this:  

![git-1](https://user-images.githubusercontent.com/71083461/131899320-81558239-0372-4582-a59c-92ea60e841d1.PNG)  

### Check-1
At this point I check that I was on the right track with the commands:  
* whoami
* ping google.com
And everything worked as it should

# Installing the ADDS Role
This section will detail the steps I took to setup ADDS Roles

### Notes
From Server Manager I went to the top right to the "Manage" dropdown menu and selected "Add Roles and Features". **Many settings in this setup are default so take your time and if it is not mentioned leave it as is and press next.**  

In "Server Roles" when a list of check boxs appears I selected "Active Directory Domain Services" and when it asks to "Add Features" **(MAKE SURE MANAGEMENT TOOLS IS CHECKED)** I clicked it. I then clicked the restart server option and selected yes on the confirmation, then selected yes at the "restart now" option.

# Promotion
This section will detail the steps I took to setup the server as the primary domain controller for my domain (firstname.local).

### Notes

After installation I clicked the link "Promote this server to a domain controller".  

Firstly I clicked the "Add new forest" deployment operation and named the root domain "firstname.local". I then entered a DSRM password, **REMEBER THIS** as it is used to recover the directory in case of error.

### DNS Error
A DNS error may be shown during installation, as this is a internal domain I did not change anything.

After installation and a reboot, I logged back in as the Domain admin not the local admin

# DNS
This section will detail the steps I took to setup DNS functionality

### Notes

From the Server manager I went to the DNS section in the left sidebar > Right clicked the only server in the "Server" tab > from the dropdown select "DNS Manager" (towards the bottom).  

In the "Forward Lookup Zones" section > firstname.local section I checked for a entry for ad01.firstname, which there was one, then I right clicked on firstname.local and from the dropdown menu selected "New Host". 













# Reverse DNS
Need to go into both ad and fw forward lookups and uncheck then check update then apply

# Create Named Domain Users on ad01

### Notes

Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server.  This concept may trip you up in follow on assessments if you neglect this

# Joining WKS01 to your new domain

### Notes

To find the Active Directories domain, look under control panel > systme and security > System
