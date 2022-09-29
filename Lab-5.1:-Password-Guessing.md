In this lab we used various tools to generate a mangled word list, and then used that wordlist to brute force either a web or SSH login.
# Notes
The target: 10.0.5.21  
Description: A webserver with various biographies of its members (based on Lord of The Rings characters)  

First I used the following command to get the targets hostname (DNS server is 10.0.5.22):
* ```nslookup 10.0.5.21 10.0.5.22```
![D1](https://user-images.githubusercontent.com/71083461/192842659-a26d7d25-632f-411c-acc7-6109a8087c36.PNG)


Then I used the ```cewl``` command to crawl each members biography to create a custom wordlist (will have to run the list per member):
* ```sudo cewl -d 1 http://10.0.5.21/bios/{MEMBER} | grep '^[A-Z]' >> {MEMBER}_long.txt```

Example:  
![image](https://user-images.githubusercontent.com/71083461/192816051-160711d4-f281-4efe-8bfd-dc337d002662.png)  

Note on above command:
* Anything within ```{}``` is a variable to be replaced with a members name
* I piped the command output into ```grep``` since the lab gives a hint that only proper nouns are used as passwords, so by filtering with regex for words that start with a Capital letter I could reduce my wordlist of needless letters.
* * Could (and should) have used ```egrep``` instead of ```grep```.
* Used ```-d 1``` since the ```-d``` flag specifies depth, and I only wanted wanted to go 1 deep (the page itself)

In the interest of time, I shortened the above lists to about 4 or 5 words each (**NOTE:** I did this based on what looked like a name/what the character would pick based on their online wiki.) I named each of these shortened lists {MEMBER}_short.txt

Then I used the ```rsmangler``` tool to mangle the short wordlist to create what some might use as passwords:
* ```rsmangler --file {MEMBER}_short.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output {MEMBER}_mangled.txt```  

Note on above command:
* Anything within ```{}``` is a variable to be replaced with a members name
* No example screenshot since the command has no output (an example for a member would be: ```rsmangler --file samwise_short.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output samwise_mangled.txt```)
* Flags explained
* * -x = max word length
* * -m = minimum word length
* * -l = lowercase word
* * -s = uppercase word
* * -e = add “ed” to the end of the word
* * -i = add “ing: to the end of the word
* * -p = permatate all of the words
* * -u = uppercase word
* * -a = create an acronym based on all the neted words in order and add that word to the list
* * –file = input file
* * –output = file to output

I would then use a nmap command to get the top 100 ports and their service version with the following command (explanation see [[Dedicated NMAP commands and techniques page]]):
* ```sudo nmap -A --top-ports 100 10.0.5.21 ```
![D2](https://user-images.githubusercontent.com/71083461/192827446-5d3bf49b-7b76-483b-aac9-ecee32ce274c.PNG)
  

Then I would use the ```dirb``` command to see what hidden pages are on the webserver (```-r``` for no recursion) with the following command:
* ```sudo dirb http://10.0.5.21/ -r```
![D3](https://user-images.githubusercontent.com/71083461/192827376-c0ef3ef7-1ae2-4784-afe9-65dd46d5b5aa.PNG)  

One of the directories (/admin) is a protected directory, so if you try to access the page I am prompted for a username and password needed for access:  
![D4](https://user-images.githubusercontent.com/71083461/192827687-d14c5ce9-692b-4cb6-a010-336c6771df46.PNG)

So I would then use my mangled password lists to attempt to brute force a match, on HTTP, with the following ```hydra``` command:
* ```sudo hydra -l {MEMBER} -P {MEMBER}_mangled.txt -s 80 -f 10.0.5.21 http-get "/admin/"```

Example successful output:  
![D5 3](https://user-images.githubusercontent.com/71083461/192843462-dad8332d-215e-4ed0-ad01-4c3f1369c421.PNG)

  

Notes about above command:
* ```-l``` indicates the user and ```-P``` indicates the passwords to try, **the P must be capitalized** (forgot this to begin with and ```hydra``` doesn't give any indication about the flag, or at least none I saw)
* I had to change the short wordlist and re-mangle it a few times when brute-forces didn't work. I made sure to record what I had previously used for effective time management
* Will take a bit to brute force through entire mangled wordlist, recommended to do something else productive or take a break for 20-30min and let ```hydra``` run
* ```"/admin/"``` is the page that has the actual prompt
* For the lab, I only had to match 3 members. Below is their HTTP username and passwords
* * **Username: samwise - Password: RosieRosie**
* * **Username: bilbo - Password: Rivendell107**
* * **Username: pippin - Password: adminPippin**

With a successful login on the webpage I recieved the following:  
![image](https://user-images.githubusercontent.com/71083461/192829048-532783e0-dc12-44e4-bff7-d90b9875f038.png)  

The target also has SSH open, so I then had to find the username and password for 3 members SSH logins.  

To find these passwords for the usernames (usernames in this case are in the form firstname.lastname) I used the following ```hydra``` command:
* ```sudo hydra -l {MEMBER_FIRST_NAME}.{MEMBER_LAST_NAME} -P {MEMBER}_mangled.txt 10.0.5.21 -t 4 ssh```

Example successful output:  
![D6 2](https://user-images.githubusercontent.com/71083461/192843499-3d3e925f-39ad-4bf3-9ee8-9f2090d9dbe5.PNG)
  

Notes about above command:
* ```-l``` indicates the user and ```-P``` indicates the passwords to try, **the P must be capitalized** (forgot this to begin with and ```hydra``` doesn't give any indication about the flag, or at least none I saw)
* I had to change the short wordlist and re-mangle it a few times when brute-forces didn't work. I made sure to record what I had previously used for effective time management
* Will take a bit to brute force through entire mangled wordlist, recommended to do something else productive or take a break for 20-30min and let ```hydra``` run
* First name and last name are the legal names in this case (required googling for Pippin)
* For the lab, I only had to match 3 members. Below is their SSH username and passwords
* * **Username: peregrin.took - Password: 28Peregrin**
* * **Username: bilbo.baggins - Password: Frodo2013**
* * **Username: samwise.gamgee - Password: Mallorn79**

# Reflection
### Personal
* Know about the user
* * I found that googling about the characters throughout this engagement helped greatly in my wordlist guessing
* Use ```egrep```
### Lab
* Are your own passwords guessable?
* * **I would say that the majority of my passwords are not guessable. There are some that could be guessed based on OSINT on me.**
* Are they repeated over multiple systems and services?
* * **I have some passwords that are repeated across services, majority made when I was younger, but later services I have created passwords that are unique.**
* Are they included in lists such as rockyou?
* * **To my knowledge, none of my passwords are contained in a dictionary (such as rockyou.)**  
* How can you improve your password tradecraft?
* * **I can improve the time between changing my passwords (making it more often.) I should also use more randomly generated passwords as opposed to ones I come up with myself. Finally, I should retire some passwords that have been used often.**
* What are you doing right?
* * **I ensure that all of my passwords contain a decent mix of numbers, letters, special characters, and capitalization. I also try to use passwords that are phrases instead of just a word. Many of my passwords are also contained in a password manager so I can have more secure, complex passwords without fear of losing them. Finally, I enable multi-factor authentication on many of my services to make up for the insecurity of passwords.**

# Sources:
* https://www.cyberciti.biz/faq/searching-multiple-words-string-using-grep/
* https://linuxcommandlibrary.com/man/cewl
* https://manpages.org/cewl
* https://www.cis.uni-muenchen.de/kurse/pmaier/Korpus/DataIntensiveLinguistics/node38.html#:~:text=grep%20%2Dc%20%27%5BA%2DZ%5D%27,c%20%27%5BA%2DZ%5D%27%20exa_words%20.
* https://www.kali.org/tools/rsmangler/
* https://www.kali.org/tools/dirb/
* https://infinitelogins.com/2020/02/22/how-to-brute-force-websites-using-hydra/
* https://linuxconfig.org/ssh-password-testing-with-hydra-on-kali-linux 