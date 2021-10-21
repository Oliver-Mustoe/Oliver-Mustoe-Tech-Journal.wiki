In this page I detail how I installed Apache & PHP on a CentOS 7 VM, as well as webpage examples.

# Notes
First I installed Apache on the system with the command:  
"sudo yum install httpd"  

Then I started and enabled, so it starts on startup, Apache with the commands:  
"sudo systemctl start httpd"  
**Then**  
"sudo systemctl enable httpd"  

To verify everything was working I ran the command:  
"sudo systemctl status httpd"  
And say that the service was active and running.  


## SOURCES
https://phoenixnap.com/kb/install-apache-on-centos-7  

https://devops.ionos.com/tutorials/how-to-set-up-apache-web-server-on-centos-7.html#:~:text=In%20CentOS7%20the%20default%20Apache,var%2Fwww%2Fhtml%2F%20.  

https://www.php.net/manual/en/intro-whatis.php  
