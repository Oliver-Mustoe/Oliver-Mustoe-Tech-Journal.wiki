In this lab, we created a network for a community healthcare center from the ground up.

# Notes
First I created the following subnet table for the network (10.x.0.0/8)
| Network   Address | Subnet Mask   | VLAN ID | Host Ranges           | Default Gateway   (Router) |  DHCP pool   ranges | Name       |
|-------------------|---------------|---------|-----------------------|----------------------------|---------------------|------------|
| 10.0.7.0/24       | 255.255.255.0 | 1       | 10.0.7.1 - 10.0.7.254 | 10.0.7.1                   | 150                 | Default    |
| 10.0.6.0/24       | 255.255.255.0 | 2       | 10.0.6.1 - 10.0.6.254 | 10.0.6.1                   | 150                 | Counseling |
| 10.0.4.0/23       | 255.255.254.0 | 10      | 10.0.4.1 - 10.0.5.254 | 10.0.4.1                   | 300                 | Clinic     |
| 10.0.2.0/23       | 255.255.254.0 | 11      | 10.0.2.1 - 10.0.3.254 | 10.0.2.1                   | 300                 | Visitor    |
| 10.0.0.0/23       | 255.255.254.0 | 12      | 10.0.0.1 - 10.0.1.254 | 10.0.0.1                   | 300                 | Office     |

Then I created a new Packet Tracer file, with auto backup (Options > Preferences > Miscellaneous> Auto File Backup to 1 min.)  

I then created the following network:
![D1](https://user-images.githubusercontent.com/71083461/191277131-25adb98f-d573-47c0-a81e-fd6a96c5dbdb.PNG)

### Notes from network creation:
* Boundaries follow [hierarchical internetworking model](https://en.wikipedia.org/wiki/Hierarchical_internetworking_model#:~:text=The%20Hierarchical%20internetworking%20model%20is,%2C%20distribution%2C%20and%20access%20layer.)
* 2960's are used for wing and core switches
* 3560 Multilayer Switch is for router

I then used [[Lab 2 1: Subnet Design]] to configure the Router and switches (SEE NOTES BELOW.)

### Notes from Router and Switch setup
















































