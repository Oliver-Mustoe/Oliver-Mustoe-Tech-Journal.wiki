In this page I describe how I setup a Server Core VM as a file server and used server manager to create file shares for different use cases.

# Notes
First I setup a Server Core VM using the following snippet from [[SYS255-Entry for: Week5 - Server Core]] **(NOTE: Has been modified for the lab)**

***
I first I changed its network adapter to LAN, then I booted up server core where I was met with a prompt to setup a password, **This is for a local admin, NOT a domain admin, REMEBER THIS** I maneuvered these prompts with the TAB key.  

Then I entered the command "sconfig" to enter a selection screen where I first selected "8" to enter network settings. I then set the following information by selecting option "1":  

* hostname = FS01
* Domain = firstname.local (FQDN = FS01.firstname.local)
* IP = 10.0.5.10
* netmask = 255.255.255.0
* gateway = 10.0.5.2
* DNS = 10.0.5.5

I then selected option "4" to exit, and then option "2" where I set the computer name to "FS01". This will then require a reboot which I did.
***
After this was all setup I switched to WKS02, where my server manager was already setup, and clicked "Manage" > Then "Add Servers" > where I sent to the DNS section and entered the IP of FS01 (10.0.5.10) > the server should pop up and I double clicked it and added it to my servers list.  

I then clicked "Manage" again > "Add Roles and Features" > I would then continue with the default settings until it asks for server selection which I chose "fs01.firstname.local" > in server roles section I would install "File Server" and "File Server Resource Manager" **(NOTE: Refer to picture below)**