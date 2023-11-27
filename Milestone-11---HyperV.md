This page journals content related to SYS-350 milestone 11.

**Table of contents**

-   [Windows Server 2019 installation](#windows-server-2019-installation)

-   [Windows Server 2019 post-install tasks](#windows-server-2019-post-install-tasks)

-   [Hyper-V installation and configuration](#hyper-v-installation-and-configuration)

    -   [Installing Hyper-V and setting hostname](#installing-hyper-v-and-setting-hostname)

    -   [Setting up WAN Switch in Hyper-V](#setting-up-wan-switch-in-hyper-v)

    -   [Setting up LAN Switch in Hyper-V](#setting-up-lan-switch-in-hyper-v)

    -   [Setting up Remote Desktop](#setting-up-remote-desktop)

    -   [Setting up nat switch](#setting-up-nat-switch)

-   [WAC setup](#wac-setup)

-   [Formatting extra drive](#formatting-extra-drive)

-   [Creating fw-super10 VM in Hyper-V](#creating-fw-super10-vm-in-hyper-v)

    -   [Installation](#installation)

    -   [configuration](#configuration)

-   [Creating Windows 11 Hyper-V VM](#creating-windows-11-hyper-v-vm)

    -   [Window 11 VM creation](#window-11-vm-creation)

    -   [Windows 11 VM networking setup](#windows-11-vm-networking-setup)

-   [fw-super10 DHCP setup](#fw-super10-dhcp-setup)

# Windows Server 2019 installation {#windows-server-2019-installation}

First I Flashed SERVER_2019 onto a USB with RUFUS.

Then signed into IPMI:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image2.png)

Then went to "Remote Control" \> "iKVM/HTML5" \> pressed the "iKVM/HTML5" button:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image1.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image116.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image81.png)

Then I clicked in the box and pressed F12:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image79.png)

Gave a password for root and pressed Enter:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image41.png)

Selected to terminate VMs with Space, then pressed F11:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image128.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image50.png)

I then used the Virtual Keyboard to repeatedly press F11 \> once I got to the boot device screen selected the UEFI General UDisk:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image110.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image115.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image90.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image51.png)

Pressed "Next" \> "Install now":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image6.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image126.png)

Selected Datacenter Desktop operating system:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image7.png)

Accepted the license and pressed Next;

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image135.png)

Selected Custom install:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image102.png)

Deleted all of the drive partitions by selecting each and pressing "Delete":

Before:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image31.png)

After:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image21.png)

Selected Drive 1 then "Next":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image113.png)

This started the Windows installation:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image124.png)

After finishing it reboots a few times then it gets to this screen to create an administrator account (did not take a screenshot of this installations admin create screen so below is an equivalent screenshot from another Windows installation):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image86.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image94.png)

Then I used "Macro" \> "Macro" \> "Ctrl+Alt+Del":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image122.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image145.png)

# Windows Server 2019 post-install tasks {#windows-server-2019-post-install-tasks}

I logged in \> showed the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image17.png)

I selected yes \> right clicked the ethernet:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image43.png)

On my Windows server I went to "Open Network & Internet settings" \> "Change adapter options":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image10.png)

Right clicked Ethernet 8 \> "Properties":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image87.png)

Selected IPv4:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image72.png)

Set it to the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image137.png)

Pressed OK and OK \> Pressed Yes:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image138.png)

In Powershell checked the adapter:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image144.png)

Then I installed Google chrome with the following commands in Powershell:

``` powershell
(New-Object System.Net.WebClient).DownloadFile('https://dl.google.com/dl/chrome/install/googlechromestandaloneenterprise64.msi','chrome.msi')
.\chrome.msi
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image118.png)

(**NOTE:** This auto-installs and does not require any button pressing, it shows it working once you can search for Google Chrome)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image112.png)

I then opened chrome \> signed into my mymail account \> went to Chrome Remote Desktop:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image37.png)

Pressed the download button:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image28.png)

Then added it to chrome:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image125.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image47.png)

Then accepted and installed:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image148.png)

Pressed OK:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image123.png)

Then installed manually:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image46.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image32.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image68.png)

Went back to the browser and set the name:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image107.png)

Set PIN \> Start:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image16.png)

Then signed in from Google Remote desktop:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image42.png)

# Hyper-V installation and configuration {#hyper-v-installation-and-configuration}

## Installing Hyper-V and setting hostname {#installing-hyper-v-and-setting-hostname}

In Powershell I ran the following to install Hyper-V:

``` powershell
Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image91.png)

(Ignore error, not related to command!)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image80.png)

(**NOTE:** Did need to press Enter as it seems Windows got stuck)

This caused the server to restart once or twice, I let it happen until it prompted me to login again which I needed to use Macro on KVM (could have used Google remote desktop for this!):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image18.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image127.png)

Then I searched and went to Hyper-V:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image84.png)

Then in Powershell I set the hostname:

``` powershell
Rename-Computer -NewName "Super10" -Restart
```

Then logged in:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image56.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image66.png)

## Setting up WAN Switch in Hyper-V {#setting-up-wan-switch-in-hyper-v}

Back in hyper-v manager \> "Virtual Switch Manager...":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image149.png)

"New virtual network switch" \> selected"External" then pressed "Create Virtual Switch":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image93.png)

Set the my adapter for the External (checked which adapter was Ethernet 8 as that was my WAN):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image59.png)

Then "Apply" \> pressed "Yes" on the message:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image69.png)

Needed to use KVM to press Ok before the WAN changes broke:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image117.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image36.png)

New setup:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image62.png)

## Setting up LAN Switch in Hyper-V {#setting-up-lan-switch-in-hyper-v}

Back in the virtual switch manager \> Internal type \> "Create Virtual Switch":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image97.png)

Created following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image98.png)

Apply \> OK:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image141.png)

## Setting up Remote Desktop {#setting-up-remote-desktop}

Then went to server manager \> selected in properties "Remote Desktop" (click Disabled):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image33.png)

Then selected "Allow remote connections to this computer" to enable remote desktop (did press OK on the popup):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image129.png)

Then "Apply" \> "OK":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image108.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image9.png)

## Setting up nat switch {#setting-up-nat-switch}

Created another virtual switch in the Virtual Switch Manager like the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image95.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image136.png)

(Apply, OK)

In server manager refresh \> selected nat "IPv4 address assigned by DHCP, IPv6 enabled" on the vEthernet for "nat":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image78.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image22.png)

Went into the IPv4 settings:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image121.png)

Set to the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image27.png)

(Then OK \> OK)

# WAC setup {#wac-setup}

In Google Chrome went to <https://aka.ms/WACDownload> (this downloaded Windows Admin center) \> then started it:

``` powershell
.\Downloads\WindowsAdminCenter2306.msi
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image15.png)

Installed it with default settings:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image88.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image89.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image70.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image65.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image133.png)

Pressed install to start the installation:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image131.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image53.png)

After installing I pressed "Finish":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image104.png)

Then went to "[https://Super10](https://super10)" and logged in:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image44.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image55.png)

I exited out of the pop and selected super10 \> after all of the plugins reloaded \> selected the gear wheel \> "Extensions" \> "Virtual machines and switches" was already installed:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image11.png)

Then I went back to all connections (dropdowns in the upper left) \> selected super10:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image5.png)

Could scroll down and see the "Virtual machines" tab:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image114.png)

# Formatting extra drive {#formatting-extra-drive}

I searched in the windows search for "Create and format hard disk partitions":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image132.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image60.png)

Right clicked "Disk 0" unallocated space \> "New Simple Volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image101.png)

Went through the popup wizard with the following settings:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image13.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image49.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image54.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image83.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image52.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image12.png)

# Creating fw-super10 VM in Hyper-V {#creating-fw-super10-vm-in-hyper-v}

Ran the following in Admin Powershell to make the needed folder structure in my new drive "F" drive and download the pfsense ISO:

``` powershell
mkdir "F:\ISO"
mkdir "F:\VM_FILES"
(New-Object System.Net.WebClient).DownloadFile('http://192.168.7.240/isos/pfSense-CE-2.7.0-RELEASE-amd64.iso','F:\ISO\pfsense.iso')
```

After that I created my fw-super10 hyper-V VM in an Admin Powershell session:

``` powershell
New-VM -Name "fw-super10" -MemoryStartupBytes 2GB -Path "F:\VM_FILES\fw-super10" -NewVHDPath "F:\VM_FILES\fw-super10\fw-super10.vhdx" -NewVHDSizeBytes 16GB -Generation 2 -SwitchName "HyperV-WAN"
```

And setup the processor count:

``` powershell
Set-VMProcessor "fw-super10" -Count 2
```

As well I added a network adapter named "LAN-INTERNAL" and connected it to the "LAN-INTERNAL" switch:

``` powershell
Add-VMNetworkAdapter -VMName "fw-super10" -Name "LAN-INTERNAL"
Connect-VMNetworkAdapter -VMName "fw-super10" -Name "LAN-INTERNAL" -SwitchName "LAN-INTERNAL"
```

And I added the pfsense ISO to the VM:

```         
Add-VMDvdDrive -VMName "fw-super10" -Path "F:\ISO\pfsense.iso"
```

Turned off secure boot for the VM:

``` powershell
Set-VMFirmware -VMName "fw-super10" -DisableSecureBoot
```

Finally set the boot order on the VM:

``` powershell
Set-VMFirmware -VMName "fw-super10" -BootOrder $(Get-VMHardDiskDrive -VMName "fw-super10"), $(Get-VMDvdDrive -VMName "fw-super10")
```

Set up VM:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image100.png)

# fw-super10 installation and configuration

## Installation {#installation}

From the Hyper-V manager I right clicked on the VM \> "Start":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image64.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image30.png)

I selected the VM and pressed "Connect":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image48.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image119.png)

After pressing fullscreen (expand window button on the left) I accepted the warranty (pressed Enter to selected accept):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image19.png)

Then "Install":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image103.png)

Selected "Auto (UFS)":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image146.png)

And "Entire Disk":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image73.png)

Chose "GPT" partition scheme (tried "MBR" but it said it was not bootable):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image25.png)

Then pressed "Finish":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image40.png)

And selected "Commit":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image76.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image57.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image34.png)

After it was done was met with the following where I entered "exit" then pressed Enter:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image38.png)

After waiting this would cause pfsense to show up with its usual install!

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image23.png)

## configuration {#configuration}

Selected n to VLAN setup:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image134.png)

Selected hn0 as WAN:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image4.png)

Selected hn1 as LAN:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image61.png)

Continued

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image96.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image3.png)

Then I entered option 2 \> option 1 \> n to DHCP configuration \> set the IP address:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image92.png)

Set to 24 bit:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image143.png)

Entered an upstream:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image130.png)

Set to default gateway:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image106.png)

Set final settings (pressed enter on IPv6 setup):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image77.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image63.png)

Used option 8 to ping google.com:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image99.png)

Entered "exit" \> used option 2 to setup the LAN address like the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image20.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image58.png)

Setup network:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image35.png)

# Creating Windows 11 Hyper-V VM {#creating-windows-11-hyper-v-vm}

## Window 11 VM creation {#window-11-vm-creation}

On my Windows Server "Super10" I went to <https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/>:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image74.png)

And selected the "Hyper-V (Gen2)" option to install the iso:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image26.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image24.png)

Then I entered the following in a Admin Powershell to extract the zip file to my VMs drive quickly:

``` powershell
Add-Type -Assembly "System.IO.Compression.Filesystem"
[System.IO.Compression.ZipFile]::ExtractToDirectory("C:\Users\Administrator\Downloads\WinDev2311Eval.HyperV.zip","F:\VM_FILES\WinDev2311Eval")
```

After that I used the following Powershell commands in an Admin Powershell to create a new VM with the extracted zips hard drive file:

``` powershell
New-VM -Name "WinDev2311Eval" -MemoryStartupBytes 8GB -Path "F:\VM_FILES\WinDev2311Eval" -VHDPath "F:\VM_FILES\WinDev2311Eval\WinDev2311Eval.vhdx" -Generation 2 -SwitchName "LAN-INTERNAL"
Set-VMProcessor "WinDev2311Eval" -Count 2
```

Completed Windows VM:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image75.png)

And then started the VM:

``` powershell
Start-VM "WinDev2311Eval"
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image82.png)

Then I used the "Connect..." button to access the Windows VM (it would take awhile for it to get ready):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image39.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image71.png)

Windows VM started:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image109.png)

## Windows 11 VM networking setup {#windows-11-vm-networking-setup}

After it was finished getting ready, I changed the adapter settings by going to the network icon in the lower left corner \> "Network and Internet settings":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image14.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image142.png)

Then in "Network & internet" I went to "Ethernet":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image139.png)

To the left of IP assignment I pressed "Edit" and filled it in with the following information:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image147.png)

Then I pressed "Save". With this I could ping out to the WAN!

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image105.png)

# fw-super10 DHCP setup {#fw-super10-dhcp-setup}

I used the browser on my Windows 11 VM to navigate to "<https://10.0.5.2>" (advanced past the HTTPs warning) to access pfsense:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image8.png)

I logged into pfsense with the default credentials \> went through the setup wizard and set the following (only items shown are the ones changed from default settings):

In step 2 I set the hostname, domain DNS, and disabled override DNS:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image120.png)

In step 3 switched off blocking RFC1918 private addresses:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image29.png)

In step 6 I set the admin password. In step 7 reloaded pfsense.

Then I went to "Services" on the top \> "DHCP Server"

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image67.png)

Then in the LAN settings I enabled DHCP and set a range of 10.0.5.100 to 10.0.5.150 like the following (ALL OTHER SETTINGS WERE LEFT DEFAULT!):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image85.png)

Then I scrolled down and pressed "Save" (following shows that the settings were applied after pressing save):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image140.png)

With this I could go back to my Ethernet settings \> set my adapter to DHCP:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image111.png)

DHCP set and I can still ping google.com:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m11/media/image45.png)

Sources:

-   <https://learn.microsoft.com/en-us/powershell/module/hyper-v/add-vmnetworkadapter?view=windowsserver2022-ps>

-   <https://learn.microsoft.com/en-us/powershell/module/hyper-v/new-vm?view=windowsserver2022-ps>

-   <https://4sysops.com/wiki/how-to-create-a-hyper-v-vm-with-powershell/>

-   [https://learn.microsoft.com/en-us/powershell/module/hyper-v/get-vmprocessor?view=windowsserver2022-ps\\](https://learn.microsoft.com/en-us/powershell/module/hyper-v/get-vmprocessor?view=windowsserver2022-ps%5C)

-   <https://learn.microsoft.com/en-us/powershell/module/secureboot/?view=windowsserver2022-ps>

-   <https://bobcares.com/blog/hyper-v-secure-boot-disable/>

-   <https://devblogs.microsoft.com/scripting/powertip-use-powershell-to-add-processors-to-virtual-machine/>

-   <https://learn.microsoft.com/lb-lu/powershell/module/hyper-v/set-vmprocessor?view=winserver2012-ps>
