In this assignment we learned how to enter single user mode and change root's password inside it.
# Notes
First I rebooted the system and pressed space (might be different system to system, Kali seems to display the right screen for a few seconds at startup as well) to get the following options:  
![GITHUB_1](https://user-images.githubusercontent.com/71083461/193053358-7d221730-f7d0-4615-8037-2ca58b6d2b4c.PNG)

Then I selected the first option, “Kali GNU/Linux” (letter e), then tweaked the settings at the end of the linux line (_splash_) and addded the following:
* _single init=bin/bash_
![GITHUB_2](https://user-images.githubusercontent.com/71083461/193053811-22e24034-fe73-4241-834c-e078211d7efe.PNG)  

After that I pressed CTRL+X, which after a time entered me into a root prompt where I executed the following (screenshot shows the commands in use):
* ```mount -rw -o remount /```
* * Mount the slash (_/_) directory
* ```passwd```
* * Set roots password

![D1](https://user-images.githubusercontent.com/71083461/193054332-b893a512-31f4-4cfe-94ce-f4973f991d8c.PNG)

With that finish I executed the following commands:
* ```sync```
* ```umount /```

And power cycled my Kali box, where I could now log in as root if I wanted.