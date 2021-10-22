In this page I detail how I installed Apache & PHP on a CentOS 7 VM, as well as webpage examples.

# Notes
## Apache Install
First I added a A record named "web01" with and IP address pointed towards my mail01(10.0.5.4), the "Forward DNS" section in [[Setup Notes]] details how to create an A record.  

I then installed Apache on the mail01/web01 system with the command:  
* sudo yum install httpd  

Then I started and enabled, so it starts on startup, Apache with the commands:  
* sudo systemctl start httpd  
**Then**  
* sudo systemctl enable httpd  

To verify everything was working I ran the command:  
* sudo systemctl status httpd   

And saw that the service was active and running.  

Next I added the appropriate ports to the firewall with the following commands in order:
* sudo firewall-cmd ––permanent ––add-port=80/tcp
* sudo firewall-cmd ––permanent ––add-port=443/tcp  

And then I reloaded the firewall with the command:
* sudo firewall-cmd ––reload  

To test this was working I went into a web browser and typed "http://web01.firstname.local" where I saw a testing page.

## PHP install & making a webpage
**NOTE: I could have just used html to make a basic webpage, but used PHP to add more to the site**

First I installed PHP with the command:
* sudo yum install php

Then I restarted httpd, so PHP can work, with the command
* sudo systemctl restart httpd 

Next I went into my Webroot directory for Apache, "cd /var/www/html", and added a file named "index.php" with the command:
* sudo touch index.php  

**NOTE: As mentioned above I could have instead made a file "index.html" to just run html, but index.html would NOT be able to run PHP code unless specified in a apache configuration file**  

Then I edited the file, sudo nano index.php, and addded the following code:  
**NOTE: PHP code must be inside the html header**

![git-1](https://user-images.githubusercontent.com/71083461/138339186-16cc17cf-493e-4eee-b0fc-f24dd6000cb4.JPG)

Now I went back to "http://web01.firstname.local" and instead of the testing page I get this:

![2-back](https://user-images.githubusercontent.com/71083461/138339175-56ec847a-7584-4b92-a238-068c892bb46d.JPG)

## SOURCES
https://phoenixnap.com/kb/install-apache-on-centos-7  

https://devops.ionos.com/tutorials/how-to-set-up-apache-web-server-on-centos-7.html#:~:text=In%20CentOS7%20the%20default%20Apache,var%2Fwww%2Fhtml%2F%20.  

https://www.php.net/manual/en/intro-whatis.php  
