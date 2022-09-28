In this lab we used various tools to generate a mangled word list, and then used that wordlist to brute force either a web or SSH login.
# Notes
The target: 10.0.5.21  
Description: A webserver with various biographies of its members (based on Lord of The Rings characters)  

First I used the following command to get the targets hostname (DNS server is 10.0.5.22):
*```nslookup 10.0.5.21 10.0.5.22```

Then I used the ```cewl``` command to crawl each members biography to create a custom wordlist:
* ```sudo cewl -d 1 http://10.0.5.21/bios/{MEMBER} | grep '^[A-Z]' >> {MEMBER}_long.txt```
Example:  
![image](https://user-images.githubusercontent.com/71083461/192816051-160711d4-f281-4efe-8bfd-dc337d002662.png)  

Note on above command:
* Anything within ```{}``` is a variable to be replaced with a members name
* I piped the command output into ```grep``` since the lab gives a hint that only proper nouns are used as passwords, so by filtering with regex for words that start with a Capital letter I could reduce my wordlist of needless letters.
* * Could (and should) have used ```egrep``` instead of ```grep```.

Then I 
# Sources:
* https://www.cyberciti.biz/faq/searching-multiple-words-string-using-grep/
* https://linuxcommandlibrary.com/man/cewl
* https://manpages.org/cewl
* https://www.cis.uni-muenchen.de/kurse/pmaier/Korpus/DataIntensiveLinguistics/node38.html#:~:text=grep%20%2Dc%20%27%5BA%2DZ%5D%27,c%20%27%5BA%2DZ%5D%27%20exa_words%20.
* https://www.kali.org/tools/rsmangler/
* https://www.kali.org/tools/dirb/
* https://infinitelogins.com/2020/02/22/how-to-brute-force-websites-using-hydra/
* https://linuxconfig.org/ssh-password-testing-with-hydra-on-kali-linux 