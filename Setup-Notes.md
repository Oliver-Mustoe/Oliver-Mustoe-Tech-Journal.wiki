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
When I launch the VM this comes up automatically, but incase it doesn't search for "Server Manager" in the search bar.  

Go to Local Server Manager, left selection bar, and set the following:  

**To access this click near "Ethernet0" in properties or paste "Control Panel\Network and Internet\Network Connections" into the address bar in control panel > Right click ethernet > properties **

* IP Address:  10.0.5.5
* Netmask: 255.255.255.0
* Gateway 10.0.5.2 (Make sure fw01 is running).
* DNS 10.0.5.2
* Discoverable option.  If this dialog shows up, select Yes for those systems on your LAN.
* Time should be set to UTC-5:00 Eastern Time (US & Canada)
* Computer name:  ad01-yourname (make sure you get this right).  

**Double check these as it is easy to mistype** After all this reboot and the config should look like this:  

![git-1](https://user-images.githubusercontent.com/71083461/131899320-81558239-0372-4582-a59c-92ea60e841d1.PNG)  





# Reverse DNS
Need to go into both ad and fw forward lookups and uncheck then check update then apply

# Create Named Domain Users on ad01

### Notes

Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server.  This concept may trip you up in follow on assessments if you neglect this

# Joining WKS01 to your new domain

### Notes

To find the Active Directories domain, look under control panel > systme and security > System
