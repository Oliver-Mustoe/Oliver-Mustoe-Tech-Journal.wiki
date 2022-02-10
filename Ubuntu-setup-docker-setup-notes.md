In this page I detail the basic configuration of my Ubuntu 20.04 cloud server VM, then the setup of Docker & Docker-compose (with tests)
# Notes

## Ubuntu
First I changed the VM's adapter to LAN, then booted up the system and logged in with the credentials found [here](https://docs.google.com/document/d/1h97gchVRnHQyo4mL3GtkHYTuKJqeFtwbqCwcLnZ1Reo/edit).  

Then I setup the proper networking configuration (static IP, Gateway, DNS server, domain search suffix) by editing the file "00-installer-config.yaml" by entering the command:
* sudo vi /etc/netplan/00-installer-config.yaml  

(**NOTE:** if you forget to enter "sudo" on the above command and now cannot save the file, enter the command ":w !sudo tee %", enter the sudo password for your user, then press "L" and your file will be saved !!!)  

Here is what I edited the file to look like (MAKE IT LOOK EXACTLY LIKE THIS):  
![1](https://user-images.githubusercontent.com/71083461/152896171-20c1489d-01ba-4c06-93fe-59fe3ed18d77.png)  
(**NOTE:** In editing the file I only ever pressed enter after each line which automatically indented the line properly. **NEVER PRESS TAB**, ONLY SPACES IF NEED BE.)

I then made a sudo enabled user "olivermustoe" with the following commands in order:
* sudo adduser olivermustoe
* sudo usermod -aG sudo olivermustoe

Then I restarted the VM, with the command "reboot now", and signed in with my new user and used the command "ip a" to ensure that I had a static IP address.

I then edited the file "/etc/hosts" with the command "vi /etc/hosts" and added the following line to the file:
* 127.0.0.1 docker01-oliver persistent-hostname

I saved and exited the file, then ran the following command in the terminal:
* sudo hostnamectl set-hostname docker01-oliver

I would then once again restart the VM to ensure that my hostname has changed. While the VM was rebooting I went into mgmt01 and gave it an a record, information on that in the last paragraph of the "MGMT01" section [here](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Lab00-setup-notes).  

On my docker01, I would then run the command "hostnamectl" where I saw that my static hostname is "docker01-oliver". After this I would ping machines to test network connectivity (ad01-oliver, google.com, nmon01-oliver) and use mgmt01 to ping it's A record "docker01-oliver".
## Docker
First I would update my existing package list with the command:
* sudo apt update

Then I installed prerequistite packages with the command:
* sudo apt install apt-transport-https ca-certificates curl software-properties-common


I then added the GPG key for the Docker repository with the command:
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -


After that I added the docker repository to APT sources with the command:
* sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"

As I double check to make sure I was installing from the Docker repo instead of the Ubuntu repo, I ran the command "apt-cache policy docker-ce" and got the following results:


## Sources
https://www.linuxtechi.com/assign-static-ip-address-ubuntu-20-04-lts/  

https://askubuntu.com/questions/1068467/how-to-set-domain-search-on-ubuntu-18-04  

https://aws.amazon.com/premiumsupport/knowledge-center/linux-static-hostname/  

https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04  

https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server   

https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/  

https://www.layerstack.com/resources/tutorials/How-to-save-a-file-in-Vim-Vi-without-Root-Permission-with-sudo-on-Linux-Cloud-Servers  

https://www.digitalocean.com/community/tutorials/how-to-create-a-new-sudo-enabled-user-on-ubuntu-20-04-quickstart  