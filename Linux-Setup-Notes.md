In this page I will detail the steps I took to setup a CentOS 7 linux distribution

# Notes
First I setup dhcp01's network settings. To do this I booted up the system and logged in with the information [here](https://champlain.instructure.com/courses/1706798/pages/vcenter-vms-default-password?module_item_id=83128207), then I entered in the command **"nmtui"** to access a visual application.  

From here I went:
1. Edit a connection
2. Pressed "Enter" on the first option
3. Then I set the information as follows  
* Set "IPv4 CONFIGURATION" to "Manual" from "Automatic" by clicking on "Automatic" and scrolling to "Manuel"
* IP Address and Netmask 10.0.5.3/24
* Gateway 10.0.5.2
* DNS 10.0.5.5
* Search Domain firstname.local
* Hostname dhcp01-yourname

(Visual of information above)  

![git-1](https://user-images.githubusercontent.com/71083461/132244739-d39ebe6e-cfb5-423a-938f-40684e5ee4ba.PNG)

