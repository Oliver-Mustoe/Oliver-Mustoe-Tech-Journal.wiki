In this page I detail the configuration of SNMP services on ad01, web01, and ad01. Along with some setup notes for the new network monitoring system nmon01, a CentOS 7 system, and web01, same OS as nmon01. **NOTE:** All the new systems should have A and PTR records, how to do that is contained in previous lab entries. I.E [[SYS265-Entry for: Lab00 - Routing and Windows]] sections "MGMT01".

# Notes
First I made sure that both of the new boxs, nmon01 and web01, network interface 1 was set to LAN.  

Then I booted up web01, entered the login information found [here](https://docs.google.com/document/d/1h97gchVRnHQyo4mL3GtkHYTuKJqeFtwbqCwcLnZ1Reo/edit), and used the command "nmtui" where I did the following :  

(**NOTE:** All information in **BOLD** in the setup of web01 is what has to be changed for nmon01. This is possible since the process is the same for both systems just with different IPs, hostnames, etc.)

I followed the path Edit the path > selected the first option > set the following information:
* Pressed show for IPV4 Configuration
* Set "Automatic" to "Manual"
* IP Address and Netmask - 10.0.5.200/24 **10.0.5.11/24** (should be entered in exactly like this)
* Gateway - 10.0.5.2
* DNS - 10.0.5.5
* Search Domain - oliver.local

I then scrolled down and clicked "OK", and navigated back to the initial nmtui screen. I then clicked on "Set system hostname" where I set it to web01-oliver **nmon01-oliver** > pressed ok > then exit.  

I then used the following command: 
* "useradd -mk /etc/skel -s /bin/bash -d /home/(username) -G wheel (username)"  

on both ansibles to add a new local admin user to the system.

After this I used the command:
* "passwd deployer"  

and **SET THE SAME PASSWORD AS SET ABOVE FOR DEPLOYER ON CONTROLLER-OLIVER.**  

I then rebooted the machine I was working on, and when it restarted logged in with "deployer" set above. To double check everything was working I pinged ad01, google.com, and used the command "ip a" to check my IP was what it was supposed to be.  

On mgmt01-oliver, I would give an A record in DNS manager to all of the newly configured machines. I would then ping them from mgmt01, and perform nslookups of the set A records.  

(**NOTE:** From here it is assumed that I am )