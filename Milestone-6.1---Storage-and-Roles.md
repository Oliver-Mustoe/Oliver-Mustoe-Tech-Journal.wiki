This page journals content related to SYS-350 milestone 6.1.

**Table of contents:**

-   [NFS setup and demo](#nfs-setup-and-demo)

    -   [Creating a NFS Datastore](#creating-a%20nfs-datastore)

    -   [Creating a VM on a NFS Datastore](#creating-a%20vm-on-a%20nfs-datastore)

-   [RBAC setup and demo](#rbac-setup-and-demo)

    -   [Initial setup with folder, users, and groups](#initial-setup-with-folder-users-and-groups)

    -   [Setting permissions in vCenter](#setting-permissions-in-vcenter)

        -   [Creating a custom role](#creating-a%20custom-role)

# NFS setup and demo 

## Creating a NFS Datastore 

I went to the SYS350 \> right click for drop down \> "Storage" \> "New Datastore...":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image2.png)

This opened a "New Datastore" menu where I set it to NFS:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image1.png)

Set the version:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image13.png)

Filled in the following datastore name and config:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image41.png)

And pressed "ADD" for the server before pressing "NEXT":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image29.png)

No Kerberos authentication:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image6.png)

Selected my ESXI host in the "Hosts accessibility" section:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image36.png)

Overall new datastore:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image9.png)

Created store:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image17.png)

Clicked on the new NFS share

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image8.png)

Then I went to "Files":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image7.png)

Then "UPLOAD FILES" \> selected a text file I made on my PC called "super10.txt" and double clicked it:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image12.png)

**NOTE:** Needed to go to my super10.oliver.local ESXI management console (web interface accessed via the ESXI IP) where it prompted to accept the certificate \> accepted it \> then the upload works.

## Creating a VM on a NFS Datastore

Then I used the process in [Creating a NFS Datastore](#creating-a-nfs-datastore) to created another datastore with the following settings:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image31.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image3.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image24.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image30.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image11.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image25.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image38.png)

I went to my VMs tab \> right clicked my rocky VM \> "New VM from this Template..":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image15.png)

Where I created a VM with the following settings:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image14.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image10.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image26.png)

(**NOTE:** Didn't select any clone options)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image33.png)

Successfully cloned:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image5.png)

# RBAC setup and demo 

## Initial setup with folder, users, and groups 

First I created the following folder structure for VMs:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image34.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image32.png)

Then I added the following groups to my 350 Accounts OU with Powershell through a SSH session into my ad350:

``` powershell
New-ADGroup -Name "sys350-power-user" -SamAccountName sys350-power-user -GroupCategory Security -GroupScope Global -DisplayName "sys350-power-user" -Path "OU=Accounts,OU=350,DC=oliver,DC=local" -Description "sys350-power-user"
New-ADGroup -Name "sys350-restricted-user" -SamAccountName sys350-restricted-user -GroupCategory Security -GroupScope Global -DisplayName "sys350-restricted-user" -Path "OU=Accounts,OU=350,DC=oliver,DC=local" -Description "sys350-restricted-user"
```

And I created alice, bob, charlie users and placed them in their specified groups:

``` powershell
New-ADUser -Name alice -AccountPassword $password -Passwordneverexpires $true -Enabled $true -Path "OU=Accounts,OU=350,DC=oliver,DC=local"
$password = Read-Host -AsSecureString
New-ADUser -Name bob -AccountPassword $password -Passwordneverexpires $true -Enabled $true -Path "OU=Accounts,OU=350,DC=oliver,DC=local"
$password = Read-Host -AsSecureString
New-ADUser -Name charlie -AccountPassword $password -Passwordneverexpires $true -Enabled $true -Path "OU=Accounts,OU=350,DC=oliver,DC=local"
$restricted = @("bob","charlie")
Add-ADGroupMember -Identity "sys350-power-user" -Members alice
Add-ADGroupMember -Identity "sys350-restricted-user" -Members $restricted
```

Setup users and groups in ad350:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image44.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image21.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image4.png)

## Setting permissions in vCenter 

I selected the "alice" folder \> "Add Permission...":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image39.png)

Set the following permission for the group (**NOTE:** Make sure to set the domain correctly and enable "Propagate to children" ESPECIALLY FOR FOLDERS WITH VMs INSIDE!)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image35.png)

And I also moved the "rocky.lab.test" VM to the alice folder:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image43.png)

I could then login as alice, where the correct permissions were set:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image19.png)

I would then move my "ubuntu.lab.test" VM into the "shared-vms" folder. As well I would set the newly made power user and restricted user groups to the folder with the following roles **THE SAME WAY I SET THE PERMISSIONS FOR THE "alice" FOLDER!** (group set with a specific role can be seen below):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image27.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image20.png)

Bobs account logged in showing the permissions set (does not have permission to take/revert snapshots):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image18.png)

### Creating a custom role

In vcenter as my adm user I went to the sidebar \> "Administration" \> "Roles":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image23.png)

Then I cloned the "Virtual Machine console user" with the "CLONE" button:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image16.png)

Called it "Virtual Machine console no power user":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image42.png)

Then I selected the newly created clone \> "EDIT":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image28.png)

Inside the "Virtual Machine" section \> I used the show "Selected" to see enabled permissions \> deselected power on and off \> save:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image45.png)

(**NOTE:** Could also be seen by navigating to "Virtual machine" \> looking under "interaction" and expanding the list with the "SEE MORE PRIVILEGES" button.)

Back on the "shared-vms" folder I selected the restricted users group \> "EDIT":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image40.png)

Changed the role on the folder to my "Virtual Machine console no power user" role:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m61/media/image22.png)

With this set I logged in as charlie, where I saw I was unable to power on and power off the VM as expected!:

![d6](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/assets/71083461/c4ec7a68-8298-43c1-91b3-58978e893c8c)

Sources:

-   <https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.vsphere.security.doc/GUID-4D0F8E63-2961-4B71-B365-BBFA24673FDB.html>
