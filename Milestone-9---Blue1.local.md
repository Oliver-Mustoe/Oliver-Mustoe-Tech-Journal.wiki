This page journals content related to NET/SEC/SYS-480 milestone 9.

**Table of contents**
1. [Base creations](#base-creations)
2. [Windows Core Sysprep](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Milestone-9---Blue1.local#windows-core-sysprep)
3. [Windows 10 LTSC Sysprep](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Milestone-9---Blue1.local#windows-10-ltsc-sysprep)
4. [9.1 Server Core Linked Clone](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Milestone-9---Blue1.local#91-server-core-linked-clone)
5. [9.2 ADDS](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Milestone-9---Blue1.local#92-adds)
6. [Milestone 9 troubleshooting/reflection](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Milestone-9---Blue1.local#milestone-9-troubleshootingreflection)
7. [Sources](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Milestone-9---Blue1.local#sources)

**VM Inventory**
- [desktop.windows10.ltsc.base](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/VM-Inventory/desktop.windows10.ltsc.base.md)
- [dc-blue1](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/VM-Inventory/dc-blue1.md)
- [server.2019.core.base](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/VM-Inventory/server.2019.core.base.md)

# Base Creations
First I used methods seen in previous milestone (especially [Milestone 1](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Milestone-Bare-Metal-1---ESXi-Setup#isos-and-networking)) to download a base image of Server core 2019/Windows 10 ltsc.



Had to open SSH:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (5) (3).png" alt=""><figcaption></figcaption></figure>

I also only had to download Windows 10 LTSC since I had previously downloaded the Server Core 2019:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

Then I created a base image for Windows server core named "server.2019.core.base" in the BASEVM folder with the following settings ("SW\_DVD9\_Win\_Server\_STD\_CORE\_2019\_1909.4\_64Bit\_English\_DC\_STD\_MLF\_X22-29333.ISO" ISO used):

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (9) (4).png" alt=""><figcaption></figcaption></figure>

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (11) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (29) (1).png" alt=""><figcaption></figcaption></figure>

And one for windows 10 ltsc "desktop.windows10.ltsc.base" in the BASEVM folder ("SW\_DVD5\_WIN\_ENT\_LTSC\_2019\_64BIT\_English\_-2\_MLF\_X22-05056.ISO" ISO used):

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (22) (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

## Windows Core Sysprep

For both Windows installs, see more of the Sysprep process in [Milestone 2](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Rev-Milestone-2--AD#sysprep)

First in the setup I chose English and US keyboard:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (6) (4).png" alt=""><figcaption></figcaption></figure>

Then pressed Install now:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

Then I selected the first option in the Operating system menu > pressed Next:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (19) (1).png" alt=""><figcaption></figcaption></figure>

Then I accepted the license and continued:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (6) (3).png" alt=""><figcaption></figcaption></figure>

Afterwards I selected "Custom: Install Windows only (advanced)":

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure>

In that option, I selected the Drive and pressed Next:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (13) (1).png" alt=""><figcaption></figcaption></figure>

With all of that set, Windows will start installing:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (3) (5) (1).png" alt=""><figcaption></figcaption></figure>

After install I was met with the following:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (4) (5).png" alt=""><figcaption></figcaption></figure>

I would send a CTL+ALT+DELETE to the VM and then, when prompted, press Ok to change the Administrators password:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>

After changing the password I would use the `sconfig` utility to set the following options:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>

* 5: Set the Windows Update Settings to Manual:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (21) (1).png" alt=""><figcaption></figcaption></figure>

* 9: Set the time settings to Eastern time zone:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (1) (2).png" alt=""><figcaption></figcaption></figure>

* 6 – Download and Install Updates – Search for all update/do all the updates (“A” at the cmd popup prompt/s), this process takes time and multiple restarts (Make sure to check periodically for restart prompts, Windows might say it's done…but not really be done). On restarts, will need to redo the sconfig > option 6 > A > A

Completed process:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

After the updating process was complete, I went into vCenter and pressed the Actions dropdown > install VMWare Tools... > then MOUNT:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (21).png" alt=""><figcaption></figcaption></figure>

I then ran the VMware tools exe with Powershell (in my CMD I ran `powershell` to open powershell):

```powershell
D:\setup64.exe
```

Below is the result which will create the VMware Tools Setup popup:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

I would follow along the installation with default settings, BUT I WOULD NOT RESTART THE VM.



I would then download the instructors script:

```powershell
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 -Outfile windows-prep.ps1
```

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>

Afterwards I would then use the following command to open up the file in notepad and edit the following lines (screenshot.):

```
notepad windows-prep.ps1
```

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (2) (1) (1).png" alt=""><figcaption></figcaption></figure>

Then I ran the script (`.\windows-prep.ps1`), which did require me to enter a password for my deployer user:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

When it was done I was met with the following, and I would restart the box:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (11) (2).png" alt=""><figcaption></figcaption></figure>

Once rebooted I logged back in and ran the following (shuts down machine):

```powershell
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
```

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (2) (1).png" alt=""><figcaption></figcaption></figure>

Afterwards I would go into the VM on vCenter > Actions > Edit Settings > CD/DVD drive 1 change to Client Device > OK. Then I created a snapshot named "Base.

## Windows 10 LTSC Sysprep

This install was the same as the Windows server core except I selected the following in the operating system menu:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

And the Drive was 48GB instead of 90GB:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>

When the setup completed, I then selected to set my keyboard and language. I was then met with the following screen:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (20).png" alt=""><figcaption></figcaption></figure>

On this screen I entered the keyboard input CTRL+SHIFT+F3 to enter audit mode and was met with the following:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>

I would then open powershell > ran the following to set the timezone (see troubleshooting):

```powershell
Set-Timezone -name "Eastern Standard Time"
```

Then I pressed the Windows home button > selected Settings > searched for "updates":

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure>

Then I pressed "Check for updates" > wait for the updates to install > reboot when prompted > continue the update process until there were not more updates.



After the updating process was complete:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (3) (5).png" alt=""><figcaption></figcaption></figure>

I would then install VMware tools (mounting it the same way I did for server core.)

```powershell
D:\setup64.exe
```

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

I would follow along the default installation, but not restarting the VM.



After that, I would download/use the instructors script the exact same way I did for server core **EXCEPT FOR 1 CHANGE BELOW** (wget > uncomment/comment needed lines > allow script/run it > reboot (as Administrator) > run sysprep command (exit out of the Sysprep window open))

The following will need to be run to allow the script:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope Process
```



Afterwards I would go into the VM on vCenter > Actions > Edit Settings > CD/DVD drive 1 change to Client Device > OK. Then I created a snapshot named "Base".

## 9.1 Server Core Linked Clone

First I created the following function to allow the editing of a Windows VM's IP, gateway, and nameserver [here](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-480/Modules/480-utils/480-utils.psm1#L377):

```powershell
function Edit-WVMIP ([string]$vm="",[string]$ethernetname="",[string]$ip="",[string]$mask="",[string]$gateway="",[string]$nameserver="",[string]$defaultJSON="") {
    try {
        # Find the path of the json file
        if ($defaultJSON -eq "") {
            $defaultJSON = Read-Host -Prompt "Please enter the path for the default JSON config"
            $conf = Get-480Config -config_path $defaultJSON
        }
        else {
            $conf = Get-480Config -config_path $defaultJSON
        }

        # Connect to vcenter server
        480Connect -server $conf.vcenter_server

        # Get the VM and a credential for it
        $vm = Get-VM -Name $vm
        $cred = Get-Credential -Message "Please input the username and password for '$vm'"

        # Set the VMs IP
        $c1 = Invoke-VMScript -VM $vm -GuestCredential $cred -ScriptText "netsh interface ipv4 set address name='$ethernetname' static $ip $mask $gateway "
        # Set the VMs DNS
        $c2 = Invoke-VMScript -VM $vm -GuestCredential $cred -ScriptText "netsh interface ipv4 add dns name='$ethernetname' $nameserver index=1"
        # Do an ipconfig /all to d-check that above was correct
        Invoke-VMScript -VM $vm -GuestCredential $cred -ScriptText "ipconfig /all"
    }
    catch {
        StandardError -err $_
        break
    }
    
}
```

Then I deployed a new Windows server core VM with an IP of 10.0.5.5/24:

```powershell
# Chose to edit the adapter and turn the VM on
Deploy-Clone -LinkedClone -VMName server.2019.core.base -CloneVMName dc-blue1 -defaultJSON ./480.json -Location BLUE1
```

Deploying clone:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (19).png" alt=""><figcaption></figcaption></figure>

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (3) (6).png" alt=""><figcaption></figcaption></figure>



Once on, I set the VM's IP, gateway, nameserver with the following:

```powershell
Edit-WVMIP -vm dc-blue1 -ethernetname Ethernet0 -ip 10.0.5.5 -mask 255.255.255.0 -gateway 10.0.5.2 -nameserver 10.0.5.2 -defaultJSON ./480.json
```

Editing the clone:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

SSH session in showing the result of `ipconfig /all`:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

## 9.2 ADDS

I then created an ansible script called [active-directory-setup.yml](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-480/ansible/active-directory-setup.yml), with an inventory called [windows.yaml](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-480/ansible/inventories/windows.yaml) to do the following:

**REQUIREMENTS:**

1. Set local admin password
2. change hostname
3. Create a new domain forest and register a variable indicating the domain was installed (in this case that a reboot is required)
4. reboot when needed
5. Create the following OU structure:
   * blue1
     * Accounts
       * Groups
     * Computers
       * Servers
       * Workstations

I also created a powershell file called [ou-creation.ps1](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-480/ansible/files/windows/ou-creation.ps1) to recursively create an OU structure from a text file (first is code and the screenshot is the text file I used to create the OU structure:)

```powershell
import-module activedirectory

# get the the ous to create
$scriptpath = Split-Path $($myInvocation.MyCommand.Path) -Parent
$ou_full = Get-Content -Path "$scriptpath\ou.txt"

# foreach of the paths given in the ou file
foreach ($ou_path in $ou_full){
    # split the entire string by comma and make a blank array
    $path = $ou_path.Split(",")
    $root = @()

    # take the split paths, see if are apart of the domain name, seprate those into the array for the root
    foreach ($ou in $path){
        if ($ou -like "dc=*"){
            $root += $ou
        }
    }

    # get the length of the root and join it
    $rootlen = $root.Length
    $root = $root -join ","

    # create a new path without the root
    $path = $path | Select-Object -SkipLast $rootlen
    
    # reverse the path (order that it will have to be made in)
    [array]::Reverse($path)

    # foreach ou
    foreach ($ou in $path){
        # create the path that the out should exist at
        $tpath = "AD:\$ou,$root"
        Write-Output "[CREATING $tpath]"

        # test if the out exists, if it doesnt, create it
        if (!$(Test-Path -Path $tpath)){
            # in a variable to silence output
            $dir = mkdir $tpath
            
            # double check the ou exists
            if ($(Test-Path -Path $tpath)){
                Write-Output "[FOUND $tpath]"
                # update the root since the next ou is assumed to be created under the current $ou
                $root = "$ou,$root"
            }
            else {
                Write-Output "[$tpath NOT CREATED]"
            }
        }

        # if the out already exists, tell the user
        else {
            Write-Output "[FOUND $tpath]"
            # update the root since the next ou is assumed to be created under the current $ou
            $root = "$ou,$root"
        }
    }
}
# Get-ADOrganizationalUnit -LDAPFilter '(name=*)' -SearchBase 'DC=BLUE1,DC=LOCAL' | Format-Table DistinguishedName
```

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

The powershell script will take each of the paths I provided and recursively create them starting from the first OU ('blue1' in this case.)

Before I could run my playbook, I installed the needed prereqs with the following [install-windows-ansible.sh](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-480/ansible/install-windows-ansible.sh):
```bash
#!/bin/bash
# script can be weird, run the commands individually if it is
ansible-galaxy collection install ansible.windows
ansible-galaxy collection install community.windows
```

Screenshot of a successfull run of my playbook (not shown is the stdout\_lines of the ps1 file as its work can equivalently be checked with the SSHD'd commands given below:)

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

Then I SSH'd into dc-blue1 used the following commands to ensure that my domain was created successfully:

```powershell
hostname
whoami
Get-ADGroupMember -Identity "Domain Admins"
Get-ADOrganizationalUnit -LDAPFilter '(name=*)' -SearchBase 'OU=BLUE1,DC=BLUE1,DC=LOCAL' | Format-Table Name,DistinguishedName
```

Screenshot of successful output of above:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/milestone_9_pic/.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

## Milestone 9 troubleshooting/reflection:

* For some reason, when I started the VMs - a black screen would appear with something about EFI settings would appear. After about 30ish seconds, the right screen to click next any button appears. I dont know what caused this issue, but nothing came of it.&#x20;
* In LTSC, for some reason the search wasn't working. To get around this I created a folder on the desktop > opened it and in the path menu entered `powershell` to open a powershell promp > pinned `powershell` to the taskbar > closed the session AND deleted the folder > opened Powershell from the pinned > removed the pin.
* For awhile my domain wasn't installing, and I had no idea why. The reason turned out to be that I wasn't rebooting before setting the hostname, and once I did that before installing the domain everything worked fine.
* Originally created the OUs just using the ansible module, and while it worked effectively, I perfer the powershell script as I can also use it in other classes to quickly create an OU structure.
* Learned that with the activedirectory powershell module, and view and access Active Directory like a drive, which was very interesting and nice for automation.
* Outside of the milestone. made some general improvements to my 480 utils. I changed the Get-VMIP function to get IPs better (changed `$GenVmInfo.nics.IPAddress[0].ToString()` to `$GenVmInfo.IPAddress[0].ToString()`) and added a location flag at the end of my clones deployment section in `Deploy-Clone`(powercli interprets a "" value as dropping it in root, so the location works for my vCenter enviro well.)



## Sources:

* [https://dimitri.janczak.net/2016/04/20/recursive-ou-creation-with-powershell/](https://dimitri.janczak.net/2016/04/20/recursive-ou-creation-with-powershell/)
* [https://www.tutorialspoint.com/how-to-get-the-path-of-the-currently-executing-script-in-powershell](https://www.tutorialspoint.com/how-to-get-the-path-of-the-currently-executing-script-in-powershell)
* [https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about\_join?view=powershell-7.3](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about\_join?view=powershell-7.3)