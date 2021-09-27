In this page I detail how I setup a Windows 2019 Server Core to act as a secondary domain controller

# Notes

I first booted up server core where I was met with a prompt to setup a password, **This is for a local admin, NOT a domain admin, REMEBER THIS** I maneuvered these prompts with the TAB key.  

Then I entered the command "sconfig" to enter a selection screen where I first selected "8" to enter network settings. I then set the following information by selecting option "1":  

* hostname = AD02-lastname
* Domain = firstname.local (FQDN = AD02.firstname.local)
* IP = 10.0.5.6
* netmask = 255.255.255.0
* gateway = 10.0.5.2
* DNS = 10.0.5.6 - **NOTE: this will later be changed to 127.0.0.1, but is temporarily this**

I then selected option "4" to exit, and then option "2" where I set the computer name to "AD02-firstname" **(I did not actually set it as this, since I had originally set ad01 as this when I rebuilt the network I received a SPN error later in installation, to remedy I changed AD02-firstname to AD2-firstname. Skip this if you did not setup ad01 how I did before)**, This will then require a reboot which I did.

I then re-logged in and wen into powershell with the command "powershell", where I would then do the following:  

Install the AD Domain Services with the command:

_Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools_ 

See the new cmdlets available with the command, this checks to make sure that previous command was successful:

_Get-Command -Module ADDSDeployment_  

Prompt the server to a domain controller with the command, **BOLD** is for domain information:  

_Install-ADDSDomainController -InstallDns -Credential (Get-Credential **firstname**\Administrator) -DomainName **firstname.local** -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "**SUPERSECRETPASSWORD**" -Force)_  

