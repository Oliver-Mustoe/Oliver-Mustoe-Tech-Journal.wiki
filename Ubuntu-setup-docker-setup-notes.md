In this page I detail the basic configuration of my Ubuntu 20.04 cloud server VM, then the setup of Docker & Docker-compose (with tests)
# Notes

## Ubuntu
First I changed the VM's adapter to LAN, then booted up the system and logged in with the credentials found [here](https://docs.google.com/document/d/1h97gchVRnHQyo4mL3GtkHYTuKJqeFtwbqCwcLnZ1Reo/edit).  

Then I set a static IP address by editing the file "00-installer-config.yaml" by entering the command:
* sudo vi /etc/netplan/00-installer-config.yaml  

(**NOTE:** if you forget to enter "sudo" on the above command and now cannot save the file, enter the command ":w !sudo tee %", enter the sudo password for your user, then press "L" and your file will be saved !!!)  

Here is what I edited the file to look like (MAKE IT LOOK EXACTLY LIKE THIS):  
![1](https://user-images.githubusercontent.com/71083461/152896171-20c1489d-01ba-4c06-93fe-59fe3ed18d77.png)  
(**NOTE:** In editing the file I only ever pressed enter after each line which automatically indented the line properly. **NEVER PRESS TAB**, ONLY SPACES IF NEED BE.)

## Docker

## Sources
https://www.linuxtechi.com/assign-static-ip-address-ubuntu-20-04-lts/  

https://askubuntu.com/questions/1068467/how-to-set-domain-search-on-ubuntu-18-04  

https://aws.amazon.com/premiumsupport/knowledge-center/linux-static-hostname/  

https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04  

https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server   

https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/  

https://www.layerstack.com/resources/tutorials/How-to-save-a-file-in-Vim-Vi-without-Root-Permission-with-sudo-on-Linux-Cloud-Servers 