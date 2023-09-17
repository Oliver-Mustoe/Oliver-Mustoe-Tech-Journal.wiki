This page journals content related to NET/SEC/SYS-480 milestone 2.

**Table of contents**

- [Google remote desktop](#google-remote-desktop)

- [Sysprep](#sysprep)

- [Domain install](#domain-install)

- [Reflection](#reflection)

- [Sources](#sources)

## VM Inventory

* [dc1](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/VM-Inventory/dc1.md)

## Google remote desktop

First thing I did was install a chrome remote desktop on xubuntu-wan. Seemingly during the base installation, google chrome was not installed. Because of this, I ran the following:

```bash
#chrome remote desktop
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install --assume-yes ./google-chrome-stable_current_amd64.deb
wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb
sudo apt install --assume-yes ./chrome-remote-desktop_current_amd64.deb
```

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image001.png?raw=true)

(Tried install as just user, did not work, worked with doing it as root. Above is after running once.)

With google chrome desktop installed, I went to the website “https://remotedesktop.google.com/access”, logged in with a gmail account, and clicked the blue circle button:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image003.png?raw=true)

Where I then clicked “Add to Chrome” then add the extension:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image005.png?raw=true)

I was then told setup a name and a pin, after this is set I gave it a name of hostname and the class (following shows this):

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image007.png?raw=true)

I then logged out of the host, and from another machine, used the address “https://remotedesktop.google.com/access” to access the machine (needed to use the pin set before.)

## Sysprep

Inside google chrome, I would first navigate my ESXi host/devins jump box

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image009.png?raw=true)

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image011.png?raw=true)

Then I enabled SSH from the ESXi home dashboard:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image013.png?raw=true)

From there, I used the same process I used in [Milestone 1](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Milestone-Bare-Metal-1---ESXi-Setup#isos-and-networking) to download the VyOS/xubuntu VMs to download the isos for “Win_Server”, “VMware-VCSA”, and “VMware-VMvisor” to datastore2 (Commands below:)

```bash
ssh root@super15.cyber.local
cd vmfs/volumes/datastore2-super15/isos/
wget http://192.168.3.120:8000/VMware-VCSA-all-8.0.0-20519528.iso
wget http://192.168.3.120:8000/VMware-VMvisor-Installer-8.0-20513097.x86_64.iso
wget http://192.168.3.120:8000/SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO
```

(Note: I installed the VMware isos before starting this milestone, but these are the commands to do so.)

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image015.png?raw=true)

Then I created a new VM (Sidebar > Virtual Machines > Create/Register VM > Default creation type), then I named it and set the following compatibility settings:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image017.png?raw=true)

Stored on datastore 2:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image019.png?raw=true)

Then I set the following VM settings:

- CD/DVD setting set to the following:  

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image021.png?raw=true)

- THIN PROVISIONING!!!  

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image023.png?raw=true)

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image025.png?raw=true)

Overall:  

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image027.png?raw=true)

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image029.png?raw=true)

I then booted the newly created VM (Virtual Machines menu > double click VM > access on sidebar > Power On):

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image031.png?raw=true)

I then accessed the VM (Console > Open console in new tab) and was met with the following screen:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image033.png?raw=true)

Where I clicked Enter, and on the next screen to prompt install pressed Enter again. I was met with a Windows screen asking for languages, picked “Next”. Then I pressed “Install now”:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image035.png?raw=true)

From here the setup would go along until I was met with the following screen – where I selected the second option from the top (highlighted in blue in the screenshot below):

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image037.png?raw=true)

I would accept the license terms and select “Next”:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image039.png?raw=true)

Selected to do a custom install:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image041.png?raw=true)

Used the unallocated space:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image043.png?raw=true)

Windows will now install (takes awhile):

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image045.png?raw=true)

After installing/rebooting, I was met with the following customization settings where I held down CTRL+SHIFT+F3 to enter audit mode (because of my pc setup, I also needed to press FN):

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image047.png?raw=true)

After letting audit mode setup, I was met with the following screen (I would select “Yes” to the network prompt):

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image049.png?raw=true)

Then I used the searchbar to open powershell (opens as administrator by default):

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image051.png?raw=true)

I then used the “sconfig” utility to set the following options:  
![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image053.png?raw=true)

- 5 - Windows Update Settings – set to Manual (press OK)  

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image055.png?raw=true)

- 9 – Date and Time – set to Eastern Time (press OK)  

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image057.png?raw=true)

- 6 – Download and Install Updates – Search for all update/do all the updates (“A” at the cmd popup prompt/s), this process takes time and multiple restarts (Make sure to check periodically for restart prompts, Windows might say it's done…but not really be done). On restarts, will need to redo the sconfig > option 6 > A > A

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image059.png?raw=true)

Following shows a completed updating output:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image061.png?raw=true)

Then I installed VMware tools by going back to my ESXi host client > right clicking the VM “dc1” > Guest OS > Install VMware Tools:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image063.png?raw=true)

Back in the VM, I opened File Explorer > right clicked the new DVD drive for VMware > pressed “Install or run program from your media”:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image065.png?raw=true)

In the installer I followed along with the default options (pressing “Next >” on first screen, then install)

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image067.png?raw=true)

After pressing Finish, I would choose to NOT restart

Then in powershell I downloaded this instructor provided [script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1) onto the Windows host:

```powershell
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 -Outfile windows-prep.ps1
```

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image069.png?raw=true)

**(NOTE: Following has a typo on the line for adding a local group member. Should start with the A in “Add-LocalGroupMember”)**

In this file, using notepad, I made the following changes (essentially uncomment the lines revolving creating the deployer user/comment out the last line), and pressed CTRL+S to save it:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image071.png?raw=true)

Then I unblocked the file and set the execution policy with the following commands:

```powershell
Unblock-File .\windows-prep.ps1
Set-ExecutionPolicy RemoteSigned
```

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image073.png?raw=true)

Then I ran the file with `.\windows-prep.ps1’:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image075.png?raw=true)

After running, I was met with the following (note above note), pressed OK:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image077.png?raw=true)

**BECAUSE OF THE ABOVE TYPO I RAN THE FOLLOWING:**

```powershell
Add-LocalGroupMember -Group Administrators -Member deployer
```

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image079.png?raw=true)

Then I restarted the host  

Once rebooted, I exited out of the System Preparation Tool, opened powershell, and ran the following commands:

```powershell
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
```

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image081.png?raw=true)

(This shuts down the machine)

Then from my ESXi Host Client, I right clicked the “dc1” VM on the sidebar > Edit settings and did the following:

- CD/CDC Drive 1 – Set to “Host device”  

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image083.png?raw=true)

Then I created a base snapshot from the sidebar from my ESXi Host Client, I right clicked the “dc1” VM on the sidebar > Snapshots > Take snapshot:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image085.png?raw=true)

I would name the snapshot “Base” and take it:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image087.png?raw=true)

## Domain install

I powered on my dc1, sent a CTRL+ALT+DELETE (Dropdown > Send keys > whatever key you need):

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image089.png?raw=true)

Then set my administrative password (after pressing sign in and ok at the next prompt, then creating a password) and was met with the following:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image091.png?raw=true)

I would then go back to my ESXi dashboard and go to the sidebar > right click dc1 > edit settings > change the network adapter to “480-WAN”:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image093.png?raw=true)

I would then go back to dc1 (automatically logged in as administrator), press ok for the network connection, then open powershell and go into `sconfig` where I would set the following (number represents number in sconfig and sub-menus):

- 8 – change the network adapter settings to the following (only 1 network adapter, so edit that):
  
  - 1 – “S” for static IP, 10.0.17.4 IP address, 255.255.255.0 subnet mask, 10.0.17.2 gateway (press ok on the network prompt)  

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image095.png?raw=true)

- 2 – set dns to 10.0.17.2, no alternative, yes to any pop ups  

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image097.png?raw=true)

- 2 – Set computer name to “dc1”, restart  

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image099.png?raw=true)

On reboot, I would attempt to login via SSH to dc1 from xubuntu, which was successful:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image101.png?raw=true)

I then ran the following commands to [install ADDS, DNS, and DHCP](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-480/domain-install-commands.md) (for prompts, made safe mode password, answered with the default option for the rest.):

```powershell
# Setup AD
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName “oliver.local”
# Wait for reboot, SSH back in as deployer, then make accounts (might want to switch to new account after creation)
$password = Read-Host "Please enter a password for the oliver-adm.mustoe user" -AsSecureString
New-ADUser -Name oliver-adm.mustoe -AccountPassword $password -Passwordneverexpires $true -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members oliver-adm.mustoe
Add-ADGroupMember -Identity "Enterprise Admins" -Members oliver-adm.mustoe
# Setup DNS and make records (A/PTR)
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “17.0.10.in-addr.arpa.dns”
Add-DnsServerResourceRecordA -CreatePtr -Name "vcenter" -ZoneName "oliver.local" -AllowUpdateAny -IPv4Address "10.0.17.3"
Add-DnsServerResourceRecordA -CreatePtr -Name "480-fw" -ZoneName "oliver.local" -AllowUpdateAny -IPv4Address "10.0.17.2"
Add-DnsServerResourceRecordA -CreatePtr -Name "xubuntu-wan" -ZoneName "oliver.local" -AllowUpdateAny -IPv4Address "10.0.17.100"
Add-DnsServerResourceRecordPtr -Name "4" -ZoneName “17.0.10.in-addr.arpa” -AllowUpdateAny -AgeRecord -PtrDomainName "dc1.oliver.local."
# Setup DHCP
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
Add-DHCPServerv4Scope -Name “oliver-scope” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
# In theory, lease-time flag could be added to the above command, but I did not set it first time. To ensure future running, just added below
Set-DHCPServerv4Scope -ScopeID 10.0.17.0 -Name “oliver-scope” -State Active -LeaseDuration 1.00:00:00
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain dc1.oliver.local -DnsServer 10.0.17.4 -Router 10.0.17.2 # Rev edit: believe that -DnsDomain should be "oliver.local" instead of "dc1.oliver.local"!
# Following must be run as the new adm user
Add-DhcpServerInDC -DnsName "dc1.oliver.local" -IpAddress 10.0.17.4
Restart-service dhcpserver
```

Then, on xubuntu, I changed my DNS settings (Connection dropdown in upper right > Edit Connections…> first option selected and select with gear wheel)  via editing the first wired connection to the following:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image103.png?raw=true)

After saving, needed to from the dropdown disconnect and reconnect the adapter (this caused my google remote connection to stop, and I needed to power cycle the VM) but I was able to log back in and use the DNS functionality:  

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image105.png?raw=true)

I also installed remmina with:

```bash
sudo apt install remmina
```

Then I, from my SSH connection, enabled remote desktop on the Windows host/let it through the firewall (did login via the gui once, but I am unsure if that had an effect or not.):

```powershell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

From here, I could login to my windows host wth remmina!

## Reflection

This milestone was a good introduction to the base imaging process of windows server, and a fun reintroduction into domains for windows. As I have experienced both sysadmins classes, I have a lot of experience with working mostly with Windows server gui. Working with AD in powershell purely was actually a really fun experience, and besides some typos (which lead to looking up and deleting DNS records), I actually found it easier than the gui. I also made sure to mark down the powershell commands I ran, so I can easily repeat the process/start using a utility like Ansible to automate the process. I also didn’t have Google remote desktop installed on my xubuntu box for some reason, even using the install commands manually didn’t work. So as I continue on with the course, I will keep a close eye on things to ensure that nothing gets messed up. If stuff does get messed up from my base image, my plan would be to make a full clone from base > re-run script and ensure proper settings are set > Snapshot2.exe > clone from that from then on. I am hopeful though that it was simply a Google quirk.

## Sources:

- [How to install Remmina - Remmina](https://remmina.org/how-to-install-remmina/)

- [How to enable Remote Desktop using PowerShell on Windows 10 - Pureinfotech](https://pureinfotech.com/enable-remote-desktop-powershell-windows-10/)

****

Can't find something? Look in the backup [Milestone 2](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Milestone_2.md) page
