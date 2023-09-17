Taken from [here](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Milestone-2---AD%2C-vCenter%2C-and-SSO-Integration#vcenter-setup). Below is an example of adding a host to vCenter from my SYS-350 class.

***

Then I right clicked my new datacenter \> "Add Host...":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/m2/media/image24.png)

First I added the host IP:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/m2/media/image85.png)

(**NOTE:** Did re-add my ESXi host later using the DNS name "super10" instead of the IP using the exact same process lined out below and I assigned it the vSphere license as I had it.)

Then I gave its login on step 2 \> accepted the certificate \> got the host summary:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/m2/media/image47.png)

Left the Host lifecycle and image with default settings and clicked next \> assigned the temporary license (here is where I assigned the vSphere license when re-adding the host with DNS):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/m2/media/image46.png)

Left lockdown mode, VM location screen on default settings and continued:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/m2/media/image74.png)

Below shows the host added (after having been re-added with its DNS hostname and being licensed):
![image](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/assets/71083461/51864c39-5e66-40ac-95da-b11448f035f5)
