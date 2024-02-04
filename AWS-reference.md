This page contains resources pertaining to working with AWS. **NOTE** most of this content was recorded in the context to a lab - so if some information loops around on itself that is why.

Topic covered:

-   [Accessing AWS Learner Lab](#accessing-aws-learner-lab)

-   [EC2](#ec2)

    -   [Creating a Key Pair](#creating-a-key-pair)

    -   [Create a Security Group](#create-a-security-group)

    -   [Creating a Linux Instance](#creating-a-linux-instance)

        -   [Setting up Key Pair on host example](#setting-up-key-pair-on-host-example)

        -   [Example - setting up HTTPd on Amazon Linux](#example---setting-up-httpd-on-amazon-linux)

    -   [Creating a Windows instance](#creating-a-windows-instance)

    -   [Getting the login information](#getting-the-login-information)

    -   [Terminating instance](#terminating-instance)

- [aws-cli](#aws-cli)
    
    -   [Setting up AWS CLI](#setting-up-aws-cli)

    -   [Creating and terminate an EC2 instance in the CLI](#creating-and-terminate-an-ec2-instance-in-the-cli)

    -   [Searching instances](#searching-instances)

    -   [Get the Windows password](#get-the-windows-password)

# Accessing AWS Learner Lab 

Went to my AWS Learner lab (selected the only lab accessible):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image29.png)

Clicked "Start Lab":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image15.png)

Took awhile - once green I clicked the AWS button and accessed the AWS console:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image6.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image52.png)

(**NOTE:** I made sure that my region throughout the entire rest of the lab was "US East (N. Virginia) AKA"us-east-1")

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image36.png)

# EC2 

Went to "Services" \> "Compute" \> then "EC2":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image2.png)

Brought me to the EC2 Dashboard.

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image9.png)

## Creating a Key Pair

From the side navigation panel scrolled down and accessed "Key Pairs"

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image42.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image39.png)

Chose to "Create key pair" \> created the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image45.png)

Once I clicked on the "Create key pair" which automatically downloaded the .pem key. **I WOULD SAVE THIS!!!**

Keypair created:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image54.png)

**NOTE:** To be able to SSH into a instance using this kepair on Linux the key would need to only be readable by the user (400), the following command could be used:

``` bash
chmod 400 Oliver-Lab_6-1_AWS_Prep.pem
```

## Create a Security Group

In the EC2 console, from the sidebar I selected "Security Groups":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image23.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image59.png)

Then I chose "Create security group" \> set the following:

Set the basic details (VPC was left as default - i did not change anything!)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image5.png)

(**NOTE:** Below shows setting up a basic inbound rule for SSHing into the instance - see [the HTTPd example](#example---setting-up-httpd-on-amazon-linux) for how to set an inbound rule for another port)

In the inbound rules I selected to "Add rule":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image61.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image48.png)

Then I filled it in with the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image26.png)

Set security group:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image60.png)

Nothing was set for Outbound rules and Tags. I would then select to "Create security group":\
![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image30.png)

Security group created:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image37.png)

## Creating a Linux Instance

I went to the EC2 dashboard:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image17.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image12.png)

I then selected "Launch instance" (also could have accessed the Instances screen from the sidebar \> then launched an instance):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image16.png)

(**NOTE:** For the instance setup below the instance type and storage default/Advanced settings screenshots are from a different instance setup of Amazon Linux **BUT** is exactly the same as the default when set to Amazon Linux 2. Most important thing was that I left the instance type and storage default/Advanced settings sections default!)

For the Name and tags I set a name:![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image24.png)

Set the "Application and OS Images" section to "Amazon Linux 2":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image8.png)

Instance type left default:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image18.png)

Selected to use my created key pair (see [Creating a Key Pair](#creating-a-key-pair)):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image3.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image58.png)

Selected to use my security group (see [Create a Security Group](#create-a-security-group)):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image1.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image10.png)

Left my storage default and did not touch Advanced details:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image22.png)

Then I chose to Launch instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image46.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image21.png)

Back in the EC2 screen, I navigated from the sidebar to instances where I saw my instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image13.png)

After selecting the instance, I could see its instance summary including the information needed to connect to it (either IPv4 address or DNS):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image31.png)

### Setting up Key Pair on host example 

I downloaded my key pair .pem file onto a linux machine \> then I set the keys permissions:

``` bash
chmod 400 Oliver-Lab_6-1_AWS_Prep.pem
```

Then I ssh'd to my instance (default username is **ec2-user**!):

``` bash
ssh -i Oliver-Lab_6-1_AWS_Prep.pem ec2-user@ec2-52-203-176-238.compute-1.amazonaws.com
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image57.png)

### Example - setting up HTTPd on Amazon Linux 

I installed httpd and created a basic html page on the EC2 instance:

``` bash
sudo yum install httpd -y
sudo vi /var/www/html/index.html
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image4.png)

Then from the "Security Groups" page I selected my created security group created in [Create a Security Group](#create-a%20security-group):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image43.png)

Then I selected "Inbound rules" \> "Edit inbound rules":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image34.png)

Then I selected to "Add rule" \> dropdown \> "HTTP":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image32.png)

And set the Destination to "Anywhere-IPv4":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image62.png)

I would do the same for "HTTPS":

Then I would save the rules with "Save rules":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image50.png)

Rules saved:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image53.png)

I could then access Apache from my Amazon EC2 DNS name!:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image14.png)

## Creating a Windows instance

I selected from the instances menu (navigated from the EC2 sidebar) \> Launch instances \> created the following instance (see [Creating a Key Pair](#creating-a-key-pair) for how to create the added keypair):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image28.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image33.png)

In the network setting I selected "Edit \> set the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image11.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image56.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image44.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image19.png)

### Getting the login information 

In the instances tab I would also grab the Windows password from "Actions" \> "Security" \> "Get Windows password":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image51.png)

I would then be met with a screen where I selected "Upload private key file" and uploaded the key I associated with Windows in the setup "Key Pair (login)" section.

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image47.png)

After pressing "Decrypt password" I was met with a screen where I could see the password:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image41.png)

Then on a Linux host I installed remmina:

```         
sudo apt update
sudo apt install remmina -y
```

Then I opened remmina \> left "New Connection Profile" button:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image27.png)

Filled in the following connection (using the username and password from above):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image25.png)

Then I pressed "Save and Connect":

(**NOTE:** Tried this a few times but the first time it asked to accept the certificate which I did)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image40.png)

Connected to Windows:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image20.png)

## Terminating instance 

I selected both of my created instances from [Creating a Linux Instance](#creating-a%20linux-instance) and [Creating a Windows instance](#creating-a%20windows-instance).

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image38.png)

Then I selected to terminate the instances with "Terminate instance":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image7.png)

Confirmation screen \> pressed "Terminate":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image55.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image35.png)

Instances terminated:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/aws/media/image49.png)

# aws-cli
## Setting up AWS CLI

First installed
[https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

Showing `aws --version`:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image3.png)

Then I turned on my Learner Lab:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image14.png)

I got my credential from pressing "AWS Details" \> "Show":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image8.png)

Which revealed my AWS CLI credentials:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image18.png)

Then I created my .aws directory with `aws configure` with nonsense
answers to the prompts (HAS TO BE SOME VALUE):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image2.png)

After I used `notepad` to access my credentials file (in
powershell):  
```

notepad \$env:USERPROFILE\\aws\credentials

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image7.png)

And then I used notepad to set my region correctly:

```

notepad \$env:USERPROFILE\\aws\config

```

```

The region info:

\[default\]

region = us-east-1

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image6.png)

Finally I checked that my connection was working correctly:

```

aws sts get-caller-identity

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image13.png)

## Creating and terminate an EC2 instance in the CLI

Before launching an instance I needed to determine the following:

- The name of your Key Pair

- The name of your Security Group

- The identifier of the AMI (image) that you want to launch:

I found my key pair in "EC2" \> "Key pairs":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image4.png)

Then I go my security group from "EC2" \> "Security Groups":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image16.png)

And finally found my AMI in the "EC2" \> "AMI Catalog":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image21.png)

So for this case it would be following:

- The name of your Key Pair: oliver_keypair01

- The name of your Security Group: launch-wizard-2

- The identifier of the AMI (image) that you want to launch (did Amazon
  > Linux): ami-0a3c3a20c09d6f377

And then the command would be:

```

aws ec2 run-instances --image-id ami-0a3c3a20c09d6f377 --count 1
--instance-type t2.micro --key-name oliver_keypair01 --security-groups
launch-wizard-2 --region us-east-1

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image11.png)

Then used the following to find the DNS:

```

aws ec2 describe-instances --query
Reservations\[\].Instances\[\].PublicDnsName\[\]

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image12.png)

After I could SSH in:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image5.png)

Then I terminated the instance:

```

aws ec2 describe-instances --query
Reservations\[\].Instances\[\].InstanceId\[\]

aws ec2 terminate-instances --instance-ids i-00994a0e301186bb6

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image19.png)

## Searching instances

Below is some helpful searches for specifying instance types in AWS.

Get the instance IDs of all running instances:

```

aws ec2 describe-instances --filter
"Name=instance-state-name,Values=running" --query
Reservations\[\].Instances\[\].InstanceId\[\]

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image1.png)

Get the instance-ids and public IP address of running instances:

```

aws ec2 describe-instances --filter
"Name=instance-state-name,Values=running" --query
'Reservations\[\].Instances\[\].{InstanceId:InstanceId,PublicDnsName:PublicDnsName}'

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image9.png)

Get all running instances IDs and public dns name BUT only Windows
systems:

```

aws ec2 describe-instances --filter
"Name=instance-state-name,Values=running"
"Name=platform-details,Values=Windows" --query
'Reservations\[\].Instances\[\].{InstanceId:InstanceId,PublicDnsName:PublicDnsName}'

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image20.png)

## Get the Windows password

First add the RDP port to the security group (3389):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image15.png)

Then I got the password:

```

aws ec2 get-password-data --instance-id i-06f23a5954def369c
--priv-launch-key .\Downloads\oliver_keypair01.pem

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image10.png)

Then I RDP'd in (username is Administrator):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image17.png)

Sources:

[https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html)

[https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-filter.html](https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-filter.html)

[https://www.learnaws.org/2023/08/31/query-multiple-fields-with-aws-cli/](https://www.learnaws.org/2023/08/31/query-multiple-fields-with-aws-cli/)
