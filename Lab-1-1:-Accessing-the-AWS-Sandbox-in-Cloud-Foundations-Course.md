This page journals content related to SYS-360 lab 1-1.

**Table of contents:**

-   [Accessing AWS Sandbox](#accessing-aws-sandbox)

-   [Creating an instance](#creating-an-instance)

    -   [Accessing the PEM SSH key](#accessing-the-pem-ssh-key)

# Accessing AWS Sandbox 

First in "AWS Academy Cloud Foundations" I went to "Modules" and pressed the "Sandbox Environment" button (loaded the tools in a new browser window):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image2.png)

Once in the sandbox I pressed "Start Lab" (loading circle below appeared after pressing "Start Lab"):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image3.png)

A popup would then appear giving the lab status:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image9.png)

I waited for the lab to finish creation:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image19.png)

Then I pressed the "X" button in the upper right side of the popup and confirmed my identity in the bash terminal with `aws sts get-caller-identity`:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image17.png)

Then I clicked the "AWS" button in the upper right to open the AWS console:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image4.png)

# Creating an instance 

I used the search bar in the AWS console to search for and select "EC2":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image5.png)

After selecting EC2, I pressed the "Launch instance" button:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image1.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image14.png)

In the launch instance screen I set the following settings:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image18.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image16.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image12.png)

And pressed the "Launch instance" button on the right hand side which afterwards gave the following message that my instance launched:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image7.png)

In the EC2 "Instances" tab I could see my instance (could have got there with either the search bar or left hand menu):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image20.png)

## Accessing the PEM SSH key 

Back in the workbench I went to "Details" \> "AWS" \> "Show":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image10.png)

After clicking "Show" I got the following popup:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image6.png)

And I clicked "Download PEM", which downloaded my needed PEM file:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image11.png)

In "Instances" I selected my created instance \> recorded the "Public IPv4 DNS":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image15.png)

And then SSH'd into my created instance with the SSH key (from the downloads folder!):

``` powershell
ssh -i .\labuser.pem ec2-user@ec2-54-158-46-148.compute-1.amazonaws.com
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image8.png)

Finally I pressed "End Lab" when I was done with the lab:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/lab1-1/media/image13.png)
