# Welcome to my SEC-480 Tech Journal!!!
This is my landing page for SEC-480, where you will find the following:
### <img src="https://raw.githubusercontent.com/Oliver-Mustoe/Oliver-Mustoe/main/git_images/Champlain_College_seal.png" width="15"> Class description
Taken from course [Canvas]():   
```
Welcome to NET/SEC/SYS480, an advanced CNCS course that explores late breaking topics in Security, Networking and Systems Administration.  This year's 
course running will have a decidedly Systems Administration focus but will incorporate a good deal of Security and Virtual Networking concepts that you  
likely have not seen before.  
```
***

### :book: Chronological Journal for SEC-480
Below is a dropdown with chronological details about each week in SEC-480 (if commands dont work, try retyping the spaces)
<details>  
<summary></summary>   

### :date: Week 1
#### 1/18/23
* Finished Milestone 1 technical aspect, took notes of process for later Github Journal
#### 1/20/23
* Created [[Milestone Bare Metal 1 - ESXi Setup]]
#### 1/20/23 - 1/21/23
* Polished [[Milestone Bare Metal 1 - ESXi Setup]]
### Week 2
#### 1/22/23 - 1/23/23
* Polished and filmed video for [[Milestone Bare Metal 1 - ESXi Setup]]
### :date: Week 2

### :date: Week 3
* Created and finished [[Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones]]
### :date: Week 4
* Noticed that I unfortunately, in the process of automating my documentation process, was accidently uploading pictures with lower quality (.gif instead of .png) in my documentation. This affected Milestones 2-4. After reviewing the milestones, I believe that the images are still legible aka you can still derive the needed information. In case this does affect the ability to see the pictures accurately, I have uploaded the used images for the milestones as a reference in the following folders (images go by 2's in order from top to bottom on the Milestone page. Milestone 2 and 3 are combined)
  - [Milestone 2 and 3 images](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/tree/main/tech_journal_backups/SEC-480/Image_reference/Milestone%202%20and%203%20images)
  - [Milestone 4 images](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/tree/main/tech_journal_backups/SEC-480/Image_reference/Milestone%204%20images)
* Leveraging some [Python code](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/tree/main/SEC-480/Misc/Image_fixer), I was able to revise M2-4 with the uploaded images, should be cross referenced with the corresponding Milestone incase of picture malfunction
  - [[Rev-Milestone 2- AD]]
  - [[Rev-Milestone 3 - vCenter]]
  - [[Rev-Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones]]
- Created and finished [[Milestone 5 - 480-utils.psm1]]

### :date: Week 5 & 6
- Created and finished [[Milestone 6 - Blue Network and vyos Provisioning with Ansible]]

### :date: Week 8
- Created and finished [[Milestone 7 - Deploying and Post Provisioning of BlueX Linux Servers]]
- Noticed that for some reason in my conversion process sometimes non-breaking spaces are inserted where just spaces should be, luckily it seems that when Github processes the non-breaking spaces for either wiki or code, they become spaces so the commands work (only doesnt work if you go into wiki > edit it > copy the command.) The non-breaking spaces are converted to regular spaces in wiki non-editing, markdowns in code, AND raw code. I dont know how these spaces got into my markdown, but they appear completely like spaces on most terminals BUT completely breaks the commands in them. I will fix this for the next milestone, but from testing I believe that **all code blocks on Github are good**. This might be the issue but I am going to investigate this issue more. **FUTURE NOTE FOR SELF: IF COMMANDS ARENT WORKING, RETYPE THE SPACES IN THE TERMINAL**
  - Moral of the story, check all of the code blocks
### :date: Week 9/10
- Created and finished [[Milestone 8 - Putting the Sec in DevSecOps]]

### :date: Week 12
- Created and finished [[Milestone 9 - Blue1.local]]
* Outside of the milestone. made some general improvements to my [480 utils](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-480/Modules/480-utils/480-utils.psm1). I changed the Get-VMIP function to get IPs better (changed `$GenVmInfo.nics.IPAddress[0].ToString()` to `$GenVmInfo.IPAddress[0].ToString()`) and added a location flag at the end of my clones deployment section in `Deploy-Clone`(powercli interprets a "" value as dropping it in root, so the location works for my vCenter enviro well.)


### :date: Week 14
- Created and finished the last Milestone, [[Milestone 10 - User and Service Provisioning]]
</details>

***

### :open_file_folder: Helpful references for SEC-480
Below are resources  for concepts/tools/ideas that I found helpful while completing assignments (in the dropdown)
<details>  

<summary></summary>  
 
## :bookmark_tabs: VyOS
* [[Vyos reference]]
   
</details>

***

### :receipt: Ordered Technical journals
Below are journal pages for technical assignments ordered first to last in order of completion (revised versions include higher quality images, and in some cases, corrected commands if need be - if in doubt be sure to cross reference with non-revised and **IF COMMANDS ARENT WORKING, RETYPE THE SPACES IN THE TERMINAL**):   
* [[Milestone Bare Metal 1 - ESXi Setup]]
* [Rev-Milestone 2- AD](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Rev-Milestone-2--AD)
* * [[Milestone 2- AD]]
* [Rev-Milestone 3 - vCenter](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/Rev-Milestone-3---vCenter)
* * [[Milestone 3 - vCenter]]
* [[Rev-Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones]]
* * [[Milestone 4 - VCenter AD Integration, PowerCLI and Linked Clones]]
* [[Rev-Milestone 5 - 480-utils.psm1]]
* * [[Milestone 5 - 480-utils.psm1]]
* [[Rev-Milestone 6 - Blue Network and vyos Provisioning with Ansible]]
* * [[Milestone 6 - Blue Network and vyos Provisioning with Ansible]]
* [[Rev-Milestone 7 - Deploying and Post Provisioning of BlueX Linux Servers]]
* * [[Milestone 7 - Deploying and Post Provisioning of BlueX Linux Servers]]
* [[Milestone 8 - Putting the Sec in DevSecOps]]
* [[Milestone 9 - Blue1.local]]
* [[Milestone 10 - User and Service Provisioning]]