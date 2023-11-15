This page journals content related to SYS-350 milestone 10.

**Table of contents:**

-   [Setting up QEMU KVM](#setting-up-qemu-kvm)

-   [Setting up Windows Image](#setting-up-windows-image)

    -   [Windows Preinstall](#windows-preinstall)

    -   [Windows Install](#windows-install)

    -   [Windows Postinstall](#windows-postinstall)

-   [Debugging](#debugging)
-   [Reflection](#reflection)

# Setting up QEMU KVM 

First I installed the needed software:

``` bash
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager -y
```

And added myself to the libvirt group (logged in and out after running following commands!):

``` bash
sudo usermod -aG libvirt poliver
```

After doing that I could start KVM with `sudo virt-manager` in the terminal:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image28.png)

# Setting up Windows Image 

## Windows Preinstall 

Then I grabbed a Windows ISO and the VirtIO ISO:

``` bash
wget https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso
wget http://192.168.7.240/isos/SERVER_19_x64_FA23.iso
```

Then back in KVM I used "File" \> "New Virtual Machine":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image66.png)

Selected to install a local install media, pressed forward:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image70.png)

Then I used "Browse..." in the next screen:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image53.png)

In the next screen I selected "Browse Local":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image47.png)

Then I selected my server ISO ("Open" button) after searching for it (used CTRL+F):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image68.png)

Pressed forward:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image91.png)

(Did correct the permissions issues, had to do first time around)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image61.png)

Then I setup the memory and CPU settings (pressed forward):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image71.png)

In the next screen I selected "Select or create custom storage" then clicked "Manage...":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image45.png)

Selected "default" in the left storage area, Then I selected the green arrow (on hovering over says "Create new volume"):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image11.png)

Filled it in like the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image39.png)

Then I pressed "Finish" \> made sure my storage volume was selected then "Choose Volume"

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image37.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image59.png)

Pressed forward \> selected to "Customize configuration before install" and gave the VM a name \> then finish:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image2.png)

Made sure cdrom 1 was pointed towards my windows server (had to press the cross to enable fullscreen to see the "Add Hardware" button):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image3.png)

Then I pressed "Add Hardware" \> "Storage" \> Set "Device type" to "CDROM device" via its dropdown, selected "Select or create custom storage" and then "Manage..."

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image101.png)

Then I selected "Browse Local" \> then my VirtIO ISO:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image67.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image14.png)

Then I pressed "Finish":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image50.png)

After set the NIC here by going to the NIC \> set "Device model" to "virtio" via the dropdown \> clicked "Apply":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image21.png)

Finally in the "SATA DISK" used the dropdown to select "VirtIO" \> clicked "Apply":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image73.png)

After that was set I pressed "Begin Installation":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image22.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image15.png)

## Windows Install 

I pressed "Next" \> "Install now". After this went through I selected the Desktop standard windows server:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image56.png)

Then next, accepted the license, next:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image63.png)

Chose custom install:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image41.png)

Then pressed "Load driver":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image83.png)

Pressed OK to scan:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image10.png)

Then chose the "2k19" drivers:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image77.png)

Then Next:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image81.png)

Loaded drivers set sent me back to the Windows setup screen - where I could see the unallocated space:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image31.png)

Then pressed Next

Which started the windows installation:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image17.png)

The end of the installation will boot to this menu:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image5.png)

(**NOTE:** AT THIS POINT NEEDED TO CHANGE TO NATIVE KVM INSTEAD OF USING VNC!)

I would enter a password for the Administrator, which sent me to login:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image48.png)

I would use the "Send Key" button on the top bar to send a CTRL+ALT+DELETE \> then login:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image35.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image92.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image74.png)

## Windows Postinstall 

Once logged in I minimized server manager \> used right-click on the desktop \> "Display Settings" \> Set the resolution to "800x600":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image88.png)

I then opened file explorer \> navigated to the CD drive:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image44.png)

Then I scrolled down and double clicked "virtio-win-gt-x64" exe:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image93.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image85.png)

Next, then accepted licensing:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image60.png)

After I selected next again:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image32.png)

Finally pressed "Install", which started to install the drivers:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image79.png)

Pressed "Yes" at the popup:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image25.png)

Then selected finish on the installer.

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image57.png)

After I went back to the virtio cd drive \> selected and double clicked the "virtio-win-guest-tools":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image96.png)

Agree to license and Install:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image55.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image13.png)

(**NOTE:** had to reset the display back to 800x600)

After that I ran the following commands in an Admin powershell (did have to press enter in the Powershell session to get the prompt to appear) to install google chrome:

``` powershell
(New-Object System.Net.WebClient).DownloadFile('https://dl.google.com/dl/chrome/install/googlechromestandaloneenterprise64.msi','chrome.msi')
.\chrome.msi
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image42.png)

I could use the searchbar and see I could access Google Chrome:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image12.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image80.png)

After I used the Admin Powershell session \> used `sconfig`:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image87.png)

Then used option 5 to set updates to manual:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image36.png)

Used option 9 to set the date:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image65.png)

After that I used 15 to exit to the command line, then I set the needed firewall rules with:

``` powershell
Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP
```

Then in Powershell I set remote desktop to be enabled:

``` powershell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
```

Finally I set the execution policy to unrestricted (selected "A" to say yes to all):

``` powershell
Set-ExecutionPolicy Unrestricted
```

Here I should have used the search bar to search for settings \> gone to the first item on the left "System" \> then on the sidebar go to "Remote Desktop" and hit the switch to enable it:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image7.png)

Did not originally which caused the image to not be able to be remote desktopable, so (seen in [Debugging](#debugging)) I had to boot the image up \> enable remote desktop \> reinstall cloudbase to sysprep \> move the image onto openstack...but better to do it here instead!

After I downloaded and started the cloubaseinit setup in a Admin powershell session:

``` powershell
(New-Object System.Net.WebClient).DownloadFile('https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi','cloud.msi')
.\cloud.msi
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image43.png)

Hit next \> accepted the license and next \> clicked next for the default settings:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image58.png)

Used the dropdown for serial port to select COM1 and checked "Run Cloudbase-init server as LocalSystem" and pressed next:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image52.png)

(**NOTE:** I did when reconfiguring the image (seen in [Debugging](#debugging)) not check the "Run Cloudbase-init service as LocalSystem" but from my research that would not have affected my ability to remote desktop in! Final cloudbase init configuration options can be seen below:)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image30.png)

Then install:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image49.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image64.png)

After installer was finished I selected both checkboxes and pressed finish:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image95.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image24.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image82.png)

Then from a terminal that has sourced both my python virtual environment and oadmin credentials like the following:

``` bash
source ~/openstack/bin/activate
source ~/Downloads/oliverdomain_oadmin.sh
```

I copied my created Windows VM image to my home directory:

``` bash
sudo cp /var/lib/libvirt/images/oliverserver2019.raw ~/ && sudo chown poliver:poliver ~/oliverserver2019.raw
```

Then I allocated another floating IP from external:

``` bash
openstack --insecure floating ip create external
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image72.png)

Created a security policy to allow SSH and RDP

```         
openstack --insecure security group create rdpallow
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress rdpallow
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 3389:3389 --protocol tcp --ingress rdpallow
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image54.png)

Created a keypair,

```         
openstack --insecure keypair create --private-key ./oadminkeypair.pem --type ssh oadminkeypair
chmod 0400 oadminkeypair.pem
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image4.png)

Then I imported the image into openstack, and created an instance of my image:

```         
openstack --insecure image create --disk-format raw --min-disk 20 --min-ram 4 --file ~/oliverserver2019.raw --private oliver-windowsserver2019-image
openstack --insecure server create --flavor m1.medium --image oliver-windowsserver2019-image --network olivernetwork --key-name oadminkeypair --min 1 --max 1 --config-drive true oliver-windowsserver2019-vm
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image29.png)

(**NOTE:** write down the "adminPass")

Waited for the VM to full build - also needed additional time as because of the config drive windows needs to fully start:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image1.png)

Finally I associated the floating IP and the security group:

```         
IP=10.20.20.137
openstack --insecure server add floating ip oliver-windowsserver2019-vm $IP
openstack --insecure server add security group oliver-windowsserver2019-vm rdpallow
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image100.png)

Then I went to the web gui \> "Project" \> "Compute" \> "Instances" \> "oliver-windowsserver2019-vm" \> "Log" where I would keep refreshing the page until I got log indication that the config drive was found:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image97.png)

Then I went to the "Console" \> "Click here to show only console":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image23.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image18.png)

Pressed "Cancel" \> pressed the "Send Ctrl-Alt-Delete" (can take a few tries with reloading the page):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image78.png)

Then clicked on "Admin" \> entered the adminPass (may have to press the send ctl+alt+delete button to get it to register keys) \> entered a new password when prompted:\
![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image76.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image26.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image9.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image33.png)

Could then remmina in (do from the KVM console not VNC as it's keys are messed up)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image38.png)

(**NOTE:**I also enabled password retrieve via openstack)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image75.png)

# Debugging 

Restarted image, enabled remote desktop:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image7.png)

Uninstall and reinstall cloudbase-init:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image86.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image90.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image8.png)

D-checked firewall, looks good to me:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image99.png)

No LocalSystem this time:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image30.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image51.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image84.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image62.png)

Reuploaded the image \> went to the console in "Project" \> "Computer" \> "Instances" \> "oliver-windowsserver2019-vm":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image6.png)

Then I clicked "Click here to show only console" \> after awhile and pressing the

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image69.png)

Pressed "Sign in" \> changed the password:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image94.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image89.png)

Found what seems to be the overall issue, metadata service is not working:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image20.png)

Double checking, is 100% at least one of the problems:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image27.png)

Tried a new image after a complete microstack restart - same errors.

Tried now with "--config-drive true":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image19.png)

Had to go through the console again to change the Admin password

Remmina works through the KVM BUT NOT THROUGH VNC!

Instance takes a second to bootup, must go through config drive since the metadata service is messed up, believe it is related to:

-   <https://bugs.launchpad.net/ubuntu/+source/neutron/+bug/1995735>

-   <https://bugs.launchpad.net/ubuntu/+source/pyroute2/+bug/1995469>

since my logs show the same thing:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image40.png)

Looking at my docs pretty good chance that a version that is bugged was installed (at the very least I dont believe the microstack we installed was outside of when the bug was released):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image34.png)

Checked the microstack python site-packages - we are using a pyroute2 that would affect us:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image46.png)

And I am pretty sure we are using a kernel that has commit that would have messed up certain versions of pyroute2:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image16.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m10/media/image98.png)

# Reflection
Compared to the image prep and deployment with vcenter I found openstack to be quite a bit harder. Firstly I couldn't create the image all in openstack, where I had to use QEMU/KVM to make the image then upload it to openstack, which was probably what took the most time out of the entire milestone. I also faced a openstack bug in the neutron metadata service that definitly degraded my experience as it meant the image wasn't very quickly deployed. I did enjoy that the provisioning and actually starting the image could be done with simple terminal commands in openstack and that was a much better experience compared to vcenter (not counting Powercli!)