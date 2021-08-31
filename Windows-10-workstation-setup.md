This section will detail the steps I took to setup the Windows 10 workstation VM
# Notes
First I checked the "VM Hardware" of the VM to set the Network adapter 1 to LAN, Using the dropdown menu > Browse > select "DNE-255-LAN-oliver.mustoe".  

To login I used the default _champuser_ account, find login info [here](https://champlain.instructure.com/courses/1706798/pages/vcenter-vms-default-password?module_item_id=83128207)

Then I set the computers name with the following steps **(REQUIRES A RESTART)**:
Open file explorer 
1.  Right click on "This PC" and select properties 
2.  Click "Advanced system settings" 
3.  Click "Computer Name" then Change in the lower left 
4.  then change the name too wks01-firstname, so for me it was wks01-Oliver 
5.  Apply, Ok, and press restart now  

I also setup my own user account, different from _champuser_, instructions [here](https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit) and **REMEBER THE PASSWORD**  

I then setup the network configuration with the following steps:
1. Enter "Control Panel into search"
2. Click "Network and internet"
3. Click "Network and Sharing center"
4. Click on the internet adapter, located usually near the mid left and will be called something like "Ethernet01" or "Wi-Fi(Wi-Fi name)"
5. Click "Properties"
6. Configure according to the picture below  

![Windows 10 workstation setup-pic1](https://user-images.githubusercontent.com/71083461/131420118-abe2d017-72de-4c13-a075-8c66b6fa0be2.PNG)  

With this setup done I continued with the [[Fire Wall setup]]