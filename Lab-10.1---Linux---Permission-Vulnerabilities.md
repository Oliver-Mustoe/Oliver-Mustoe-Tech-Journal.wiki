In this lab we learned about Linux file permissions.

# Notes
First we could use the command ```stat``` to see information about a file, such as the octal code (below is an example where the octal code is "4755.)  
![image](https://user-images.githubusercontent.com/71083461/202769781-a96a9d0c-8f9e-4348-b234-b551dd2a8fd5.png)  

This command can be useful to see what file permissions are and what files have the SUID bit set (which means that the program runs with the owner of the files permissions instead of the user who is running it permissions. The leading 4 in the octal code indicates a SUID executable.)

The following commands can also be used to change the ownership of a file (first command) and adding the SUID bit to the program (second command) (results can be seen in the screenshot!):
* ```sudo chown root:root effective_user```
* ```sudo chmod u+s effective_user```

![image4](https://user-images.githubusercontent.com/71083461/202771376-ae53d0db-2ff6-41b9-bffc-23affa61ddf8.png)  

I could use the following command to find programs with the SUID bit (no errors, see screenshot for example output):  
* ```find / -perm -4000 2>/dev/null```  

![image](https://user-images.githubusercontent.com/71083461/202772176-99a2eb4b-f35d-4ed8-be9b-fdf671eec119.png)  

Can also be used with grep and the "-P" flag (Perl-compatible regex) to check just for the file names, example to find all files that start with "b":  
* ```find / -perm -4000 2>/dev/null | grep -P '/(?!.*/)b.*'```  

![image](https://user-images.githubusercontent.com/71083461/202776308-3ccdd947-fb8e-48af-ae60-c270c7d4ba08.png)
 
And I could use the following command to find world writable files (no errors, can ```egrep -v``` this (especially for "sys" and "proc" as they )
* ```find / -perm -o+w 2>/dev/null```  

![image](https://user-images.githubusercontent.com/71083461/202776643-8b3c9c7d-95b3-42f0-8f70-b90dcd35a8be.png)  



# Sources
* https://www.thegeekdiary.com/what-is-suid-sgid-and-sticky-bit/
* https://docs.oracle.com/cd/E19683-01/816-4883/6mb2joatb/index.html
* https://askubuntu.com/questions/679344/how-can-i-find-world-writable-files-and-folders-and-set-the-sticky-bit
* https://www.redhat.com/sysadmin/suid-sgid-sticky-bit
* https://unix.stackexchange.com/questions/93327/using-a-perl-compatible-regex-with-gnu-grep-p
* https://stackoverflow.com/questions/8374742/regex-last-occurrence
