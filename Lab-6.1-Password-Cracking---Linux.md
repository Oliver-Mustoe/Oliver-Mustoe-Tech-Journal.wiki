**NOTE:** This page is essentially a part 2 to [Lab 5.1: Password-Guessing](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Lab-5.1%3A-Password-Guessing), so it is recommended to have an idea what happened in that lab (and password guessing techniques!)

In this lab we used various password cracking techniques to get more passwords from the target [Lab 5.1: Password-Guessing](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Lab-5.1%3A-Password-Guessing).
# Notes

First I downloaded seclists (contains a lot of various word lists) with the command:
* ```sudo apt install seclists```

Then I used the "peregrin.took" account on the target (10.0.5.21) to become root and dump the last 3 entries of /etc/shadow with the command:
* ```tail -n 3 /etc/passwd```

And then the last 3 entries from /etc/shadow with the command:
* ```tail -n 3 /etc/shadow```

Once these were dumped to the screen, I copied them into the files "etc_passwd.txt" and "etc_shadow.txt" respectively. I used just copy and pasting here but I also could have used ```scp``` as well.

Examining the "etc_shadow.txt" file, I was tasked with dissecting the shadow entry for Galadriel. Below is essential information when dissecting a shadow entry:
* The username comes first, then password after ```:```
* The format for a password in the shadow file is "$id$salt$hashed"
* * Link that talks about salts and hashes > https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/
* * May be rounds between $id and $salt
* * $hashed ends at the ```;```
* * $salt and $hash can have ```/```
* * Below is a list of all of the different id's
* * * $ = MD5
* * * a$ = Blowfish
* * * y$ = Blowfish
* * * $ = SHA-256
* * * $ = SHA-512
* Other fields after the password entry include:
* * Last password change
* * Minimum
* * Maximum
* * Warn
* * Inactive
* * Expire
* Overall good reference for the /etc/shadow file > https://www.cyberciti.biz/faq/understanding-etcshadow-file/

Example below of the Galadriel entry (highlighted in red is the salt and in blue the hash!):
![D3- Copy](https://user-images.githubusercontent.com/71083461/194091209-64abc078-9361-494c-908c-b40972fec173.PNG)  


After spending time dissecting the the /etc/shadow file, I used the unshadow command to create a usable file for John the Ripper(JtR) with the command:
* ```unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt```

**NOTE:** ```unshadow``` only prints to the screen so it needs it's input placed in a file manually**

And then I used the following JtR command to crack the file hashes with the command:
* ```john --wordlist=/usr/share/wordlists/rockyou.txt unshadow.txt

Example of above command:  
![D4_N](https://user-images.githubusercontent.com/71083461/194094139-85e3709a-ea12-497e-8c56-a1e780822fa3.PNG)  
