This page contains notes pertaining to the assignment "Assignment 1.2 The Kali Virtual Machine"

# Notes
### Kali - Chrome Remote Desktop
**NOTE:** All passwords should/are saved in a secure password manager
The first thing I did after logging into the new Kali box, [using Champlain default credentials](https://docs.google.com/document/d/1h97gchVRnHQyo4mL3GtkHYTuKJqeFtwbqCwcLnZ1Reo/edit) was to change the password with the command below:   
* passwd

After entering my old password, and changing it, I went to google and created a new burner account with the following [guide.](https://support.google.com/accounts/answer/27441?hl=en)   

I then, on the Kali machine, logged into the burner account and did the following:
1. Went to the following link: https://remotedesktop.google.com/access
2. Clicked the download icon to "Set up remote access"
3. Clicked "Add to chrome"
4. Then I returned to the access panel and clicked "on" where the download button used to be
5. I gave a name for the computer, and added a pin (requires sudo password)
6. Finally, logout after session is running

Now from a host computer, I am able to use the same access panel (from the linke about) **ON THE SAME GOOGLE ACCOUNT** to use the machine!!!   
Below is a image showing a session to my Kali box through Google Remote Desktop:   
![image](https://user-images.githubusercontent.com/71083461/187929802-7f8b3d80-b4de-4140-871c-126d873c72a2.png)   

### Kali - Accessing the Target Network via Wireguard