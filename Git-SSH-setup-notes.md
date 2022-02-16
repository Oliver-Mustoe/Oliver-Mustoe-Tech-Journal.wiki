In this page I detail how I configured git on a few different machines, configured my local repositories, and worked with ssh (creating a script.)

# Notes

## Git: Linux Setup
(**NOTE:** any instance of **BOLD** in this section near code indicates that a different command to run on web-01, it is included with the other setup since they are about the same except for a certain instance. Also, all should be run from inside the repo directory.)  

First I installed git on docker01 with the command:  
* sudo apt install git **(sudo yum install git)**  

Then I cloned my GitHub repository with the command (**My repository is public, if it was private a different process would be required**):
* sudo git clone https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal  

From here I can use the commands outlined in the section "Pushing/Pulling with git" if I wished to modify the repository or sync my local and remote repositories.

## Git: Windows Setup
First I downloaded the 64-bit version of the git installer from here, [link](https://git-scm.com/download/win), and opened the installer.  

In the installer I left everything default except for changing the default editor to notepad (for ease of use).  

I then opened then open "Git Bash" and then ran the command to clone my repository:
* sudo git clone https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal  

(**NOTE:** This will popup a page that asks for GitHub credentials, this is normal and you should enter the credentials for the account)

From here I can use the commands outlined in the section "Pushing/Pulling with git" if I wished to modify the repository or sync my local and remote repositories.  

## Pushing/Pulling with git
**NOTE:** Everything in an instance of "()" in this section is NOT code but asking you to insert your own information that it requires, such as a name of a file.  

First I would generate a personal access token, [link to website](https://github.com/settings/tokens), by clicking "Generate new token" > adding a note > setting an expiration date > selecting the scopes of what this token should be able to do, hint: look at the descriptions > click "Generate token" > copy the token.

I then would edit the repo directory in some way, then I would run the following command to add the edited files to a que to be pushed to the remote repository:
* git add (ADD EDITED FILE/S HERE, USING "." WILL ADD EVERYTHING IN YOUR CURRENT DIRECTORY)

Then I would commit these changes with a comment telling what I was changing them for with the command:
* git commit -m "(ADD COMMENTS HERE)"

Finally I would push the edits to the remote repository with the command:
* git push  

It will then ask for my username, including the "-", then it would ask for my password where I would copy and past my personal access token into the field. If I am using PuTTY then I can right click into the terminal window and it will paste what I have copied.

On any other machines that I have the same local repository on, I will run the following command to update my local repository to match the remote repository:
* git pull

I can also use the following command if my local and remote repos get desynced but there have not been any changes made to the local that I wish to push to the remote, essentially setting local and remote to be the same:
* git checkout

## SSH
First, on the machine I wished to SSH from, I created a RSA Keypair with the following command (the "-c" indicates a comment):
* ssh-keygen -t rsa -C "sys265"    

I then saved the file to the default location and did **NOT** enter a password (just press enter).  

Then I created the following directories in my local repo: linux/public-keys  

I then copied my public key to the newly created directory, sent it to the remote repo, look in "Pushing/Pulling with git", then I changed to the computer I wish to SSH INTO and pulled the newly key.  

Then I ran the following code:
```
```
Can also be found here: [secure-ssh.sh](SYS265/linux/centos7/secure-ssh.sh "secure-ssh.sh")  
