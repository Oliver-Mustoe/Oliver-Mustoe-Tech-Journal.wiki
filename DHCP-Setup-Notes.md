In this page I detail how I configured a DHCP service on a CentOS VM

# Notes

First I downloaded PUTTY from https://the.earth.li/~sgtatham/putty/latest/w64/putty.exe, or can use https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html  

Then I ssh'd into dhcp01-firstname by entering "dhcp01-firstname" into the field below "Host Name (or IP address)" and clicking open.  

Here it asked me who to login as, which I used my firstname as it is the user I set in the setup notes of [[SYS255-Entry for: Introduction to Linux]], and the password I setup for that user in the same notes section.  

Then after I ran the command to install the dhcp service with the command:  
sudo yum install dhcpo  

Command breakdown:  
*