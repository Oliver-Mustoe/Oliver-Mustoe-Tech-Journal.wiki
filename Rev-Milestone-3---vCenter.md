This page journals content related to NET/SEC/SYS-480 milestone 3.

**Table of contents**

- [vCenter install](#vcenter-install)

- [Datacenter setup](#datacenter-setup)

- [Reflection](#reflection-for-milestone-3)

- [Sources](#sources)

## VM Inventory

- [vcenter](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/VM-Inventory/vcenter.md)

## vCenter install

Firstly I adjusted my xubuntu-wan box to point towards the VMware-VCSA iso I downloaded earlier (ESXi host client > sidebar > Edit settings > CD/DVD Drive):

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image107.png?raw=true)

Then, on my xubuntu-wan box, the iso will appeared. I then right clicked > Mount Volume > entered password:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image109.png?raw=true)

I then, from a terminal window, moved into the folder “/media/olivermustoe/VMware VCSA/vcsa-ui-installer/lin64” and ran the installer with `./installer`:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image111.png?raw=true)

(causes the following to appear after entering the installer)

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image113.png?raw=true)

(Now is a good time to double check that Milestone 2 worked with a double check of DNS)

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image115.png?raw=true)

I then followed these steps to install **(STEPS RELATE TO NUMBER IN SETUP WIZARD)**:

0. Press install

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image117.png?raw=true)

1. Introduction: Next

2. End user license agreement: Check agree and next

3. Entered the following IP address information/my sign in for my ESXi host (IP is my ESXi host, accepted the certificate warning)

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image119.png?raw=true)

4. Set the following VM name/root password (**RECORDED THIS)**

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image121.png?raw=true)

5. Kept the default deployment size:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image123.png?raw=true)

6. Set the storage location to datastore1, enabled thin provisioning

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image125.png?raw=true)

7. Setup the following network settings:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image127.png?raw=true)

8. Double checked that the settings were completed and pressed finish:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image129.png?raw=true)

I then waited for the installer to run and complete stage 1.  

When it was finished, the following appeared:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image131.png?raw=true)

I would press continue, and follow these steps (STEPS RELATE TO NUMBER IN SETUP WIZARD):

1. Introduction: Next

2. Set the NTP servers

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image133.png?raw=true)

3. Then I set the following SSO configuration (same pass as before:)

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image135.png?raw=true)

4. Unchecked the box

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image137.png?raw=true)

5. Reviewed and pressed finish and ok at the warning

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image139.png?raw=true)

This would commence an installer. I would wait for it to run, when it did, I was met with the following:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image141.png?raw=true)

I was then able to access my vsphere installation by going to “[https://vcenter.oliver.local](https://vcenter.oliver.local)” , logging in with "administrator@.vsphere.local" and the administrator password let above:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image143.png?raw=true)

## Datacenter setup

Once logged into vsphere, should saw the following:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image145.png?raw=true)

I then created a new datastore with the following settings (navigate by right clicking vcenter.oliver.local > New Datacenter…):

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image147.png?raw=true)

**Definitions:**

Datacenter = Container for ESXi hosts, or clusters of hosts

I then added a host to my datastore by following the below steps (navigate to install by right clicking “480-Devops > Add Host…)

1. Set the following IP to lookup

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image149.png?raw=true)

2. Entered my username and password for root on the ESXi host (ok’d the popup)

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image151.png?raw=true)

3. Double checked my Host summary:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image153.png?raw=true)

4. Left the license screen on default settings (just clicked next)

5. Left the Lockdown mode screen to defaults (just clicked next)

6. Left the VM location screen to defaults (just clicked next)

7. Reviewed my settings and finished:

![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images/image155.png?raw=true)

With this set, the following should appear:

![image158](https://user-images.githubusercontent.com/71083461/215294918-f85a7f29-7947-4198-9363-c026c7019556.gif)

(Believe that the yellow triangle is just due to the issue shown in the alarm raised, tested out going to one of my 480-fw VM and it did not cause any issues!)

## Reflection for Milestone 3:

The installation process of vCenter was actually much easier than I was expecting it to be (thanks VMware.) It mostly was just making sure that I was setting the right settings/doing my checks and balances. This milestone did give me a very surreal moment as I have logged into cyber.locals vCenter many times, but to log into my own domains was a really wacky feeling. My ESXi host does currently have a yellow triangle on the icon, which is worrying, but from research it appears to be from the alarm about the potential CVE. From the instructor video, it would seem that we are updating the system later so I don't believe I should be concerned about this. Overall, this milestone was a nice compliment to milestone 2 and I can’t wait to continue!

## Sources:

- [HOW TO: Suppress Configuration Issues and Warnings Alert displayed in Summary status for ESXi 6.7 after enabling SSH or ESXi Shell. | Experts Exchange](https://www.experts-exchange.com/articles/33850/HOW-TO-Suppress-Configuration-Issues-and-Warnings-Alert-displayed-in-Summary-status-for-ESXi-6-7-after-enabling-SSH-or-ESXi-Shell.html)

- https://communities.vmware.com/t5/ESXi-Discussions/Why-vsphere-cluster-hosts-have-yellow-triangles/td-p/1735194?attachment-id=79048

- [Reddit - Dive into anything](https://www.reddit.com/r/vmware/comments/yt4srt/vcsa_70u3_yellow_warning_triangle_next_to_one/)

****

Can't find something? Look in the backup [Milestone 3](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-480/Milestone_2.md) page
