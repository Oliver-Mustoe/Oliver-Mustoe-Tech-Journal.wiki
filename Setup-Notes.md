This page will detail all the steps I took in Lab-2
# Server 2019
This page will detail the steps I took to setup the Active Directory VM
### Notes
First I edited the virtual machines properties in "VM Hardware" and adjusted the Network adapter 1 to have "DNES-255-LAN-oliver.mustoe" selected.  
I then stared the VM via "Launch Remote Console" **(The VM will prompt you to press ctrl-alt-delete, use ctrl-alt-insert instead for VMware)** and


# Reverse DNS
Need to go into both ad and fw forward lookups and uncheck then check update then apply

# Create Named Domain Users on ad01

### Notes

Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server.  This concept may trip you up in follow on assessments if you neglect this

# Joining WKS01 to your new domain

### Notes

To find the Active Directories domain, look under control panel > systme and security > System