This section will detail the steps I took to configure the PfSense firewall.
# Notes
## Pre-setup
First I made sure that the PfSense firewall had the correct settings in its "VM Hardware" section. Specifically that Network adapter 1 was selected as "DNE255-WAN" and Network adapter 2 was selected as "DNES-255-LAN-oliver.mustoe". With this configured correctly is should look like this:  

![pre-setup-picture1](https://user-images.githubusercontent.com/71083461/131391143-3f86a77c-b4e6-479b-8f54-60c7fa92dd20.PNG)  

## Setup
### Step 1: Interfaces
As a precautionary step first double check that the interfaces are assigne in the same order as they appear in the VMWare configuration, WAN with the first interface and LAN in the second. To skip this step click here [here](#step-2:-set-interface-IP)
### Step 2: Set interface IP
