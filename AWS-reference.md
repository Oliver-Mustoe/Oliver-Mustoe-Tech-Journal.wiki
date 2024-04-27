This page contains resources pertaining to working with AWS. **NOTE** most of this content was recorded in the context to a lab - so if some information loops around on itself.

**NOTE: LOT OF UNSORTED STUFF IN MISC - WOULD RECOMMEND USING CTRL+F TO FIND THE CONTENT YOU WANT FOR THE MOMENT**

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

-   [Amazon S3](#amazon-s3)

    -   [Creating a bucket](#creating-a-bucket)

      -   [Upload a file into an S3 bucket](#upload-a-file-into-an-s3-bucket)

      -   [Using aws-cli for S3 client keys](#using-aws-cli-for-s3-client-keys)

-   [KMS](#kms)
    -   [Creating a KMS key](#creating-a-kms-key)

-   [EBS](#ebs)

    -   [Creating new EBS Volume](#creating-new-ebs-volume)

    -   [Attaching volume to EC2 instance](#attaching-volume-to-ec2-instance)

    -   [Make a filesystem on a EBS Volume from a Linux instance](#make-a-filesystem-on-a-ebs-volume-from-a-linux-instance)

    -   [EBS Snapshots](#ebs-snapshots)

        -   [Creating a snapshot](#creating-a-snapshot)

        -   [Creating Volume from snapshot](#creating-volume-from-snapshot)

-   [Connect to instance with Amazon EC2 connect](#connect-to-instance-with-amazon-ec2-connect)
-   [Misc](#misc)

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

**NOTE:** I could have included the `-A` flag to forward my SSH agent if SSH'ing across multiple boxes!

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
notepad $env:USERPROFILE\.aws\credentials
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image7.png)

And then I used notepad to set my region correctly:

```
notepad $env:USERPROFILE\.aws\config
```

The region info:

```
[default]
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

- The identifier of the AMI (image) that you want to launch (did Amazon Linux): ami-0a3c3a20c09d6f377

And then the command would be:

```
aws ec2 run-instances --image-id ami-0a3c3a20c09d6f377 --count 1 --instance-type t2.micro --key-name oliver_keypair01 --security-groups launch-wizard-2 --region us-east-1
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image11.png)

Then used the following to find the DNS:

```
aws ec2 describe-instances --query Reservations[].Instances[].PublicDnsName[]
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image12.png)

After I could SSH in:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image5.png)

Then I terminated the instance:

```
aws ec2 describe-instances --query Reservations[].Instances[].InstanceId[]
aws ec2 terminate-instances --instance-ids i-00994a0e301186bb6
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image19.png)

## Searching instances

Below is some helpful searches for specifying instance types in AWS.

Get the instance IDs of all running instances:

```
aws ec2 describe-instances --filter "Name=instance-state-name,Values=running" --query Reservations[].Instances[].InstanceId[]
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image1.png)

Get the instance-ids and public IP address of running instances:

```
aws ec2 describe-instances --filter "Name=instance-state-name,Values=running" --query 'Reservations[].Instances[].{InstanceId:InstanceId,PublicDnsName:PublicDnsName}'
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image9.png)

Get all running instances IDs and public dns name BUT only Windows
systems:

```
aws ec2 describe-instances --filter "Name=instance-state-name,Values=running" "Name=platform-details,Values=Windows" --query 'Reservations[].Instances[].{InstanceId:InstanceId,PublicDnsName:PublicDnsName}'
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image20.png)

## Get the Windows password

First add the RDP port to the security group (3389):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image15.png)

I get the password:

```
aws ec2 get-password-data --instance-id i-06f23a5954def369c --priv-launch-key .\Downloads\oliver_keypair01.pem
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image10.png)

Then I could RDP'd in (username is Administrator):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update1/media/image17.png)

Sources:

[https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instances.html)

[https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-filter.html](https://docs.aws.amazon.com/cli/latest/userguide/cli-usage-filter.html)

[https://www.learnaws.org/2023/08/31/query-multiple-fields-with-aws-cli/](https://www.learnaws.org/2023/08/31/query-multiple-fields-with-aws-cli/)

# Amazon S3

## Creating a bucket

Opened up my management console, then navigated to S3:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image8.png)

Then I clicked "Create bucket"

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image53.png)

Used the following settings (only changed the name):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image2.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image1.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image38.png)

Then I pressed "Create bucket":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image27.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image34.png)

### Upload a file into an S3 bucket

From the sidebar I navigated to buckets:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image13.png)

I then selected my bucket "om-s3-encrypt":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image46.png)

Then I selected "Upload"

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image6.png)

I then pressed "Add files" and selected my file (make sure the file has some content, I didnt add any first time and had to reupload my file):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image10.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image5.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image44.png)

Looking in the Bucket:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image33.png)

Could have also why uploading go "Properties" \> "Server-side encryption" \> "Specify an encryption key":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image29.png)

Or I could have done it with SSE-KMS with my own key:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image52.png)

### Using aws-cli for S3 client keys

Created a client key with:
```         
.\openssl.exe enc -aes-128-cbc -k secret -P > ~/om-client-key.key
```

Copy a file to S3:
```         
aws s3 cp /opt/docs/lab.txt s3://om-s3-encrypt
```

But I needed to encrypt it with my client key, so I added the "--sse-c" flags:
```         
aws s3 cp --sse-c --sse-c-key {{ KEY_SECTION_FROM_OPENNSL_KEY_FILE }} .\testf1.txt s3://om-s3-encrypt
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image36.png)

And then I could download my file:
```  
aws s3 cp --sse-c --sse-c-key {{ KEY_SECTION_FROM_OPENNSL_KEY_FILE }} s3://om-s3-encrypt/testf1.txt .       
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image3.png)

# KMS
## Creating a KMS key

First I navigated to Key Management Service:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image16.png)

Then I pressed "Create a key":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image23.png)

In step 1, setup Symmetric key type:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image51.png)

Step 2: Setup a label for my key:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image17.png)

Step 3: Because of using learner lab I needed to add "vocareum" and "vocstartsoft" admin permissions:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image4.png)

Step 4: Same things needed for key usage permissions:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image31.png)

Step 5: I pressed "Finish":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image18.png)

Completed key:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image42.png)

# EBS

## Creating new EBS Volume

Opened management console and navigated to EC2:\
![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image9.png)

Then navigated to the Elastic Block Store \> Volumes:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image21.png)

Then I pressed "Create volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image19.png)

And set the following specifications:

-   Volume Type: General Purpose SSD (gp2)

-   Size (GiB): 1

-   Availability Zone: us-east-1a

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image26.png)

I also added a (pressed "Add tag")...

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image41.png)

…With a Key of "Name" and a Value of "My Volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image32.png)

Finally pressed "Create volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image12.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image11.png)

(Eventually moved into state "Available")

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image15.png)

## Attaching volume to EC2 instance

I selected my volume "My Volume" (clicked the checkbox to the right) \> "Actions" dropdown in the upper right \> selected "Attach volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image25.png)

In the instance dropdown (under "Instance") I selected my instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image24.png)

And then I pressed "Attach volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image30.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image48.png)

In my EC2 instance page, I could select my instance (in this case "Lab") with the checkbox \> "Storage" tab and you could see my EBS volume (which is highlighted below):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image22.png)

(**NOTE:** check the "Volume ID" to see if your EBS volume attached, I had to press the refresh button, next to "Connect", once to get mine to show up)

## Make a filesystem on a EBS Volume from a Linux instance

**NOTE:** EBS Volumes device name is assumed to be "/dev/sdf" (gets renamed to "/dev/xvdf" internally on Linux), change as need be in commands below

Following commands will create a filesystem, create a directory for mounting, mount the EBS Volume, and add a line to /etc/fstab so that the volume mounts on boot:

```         
sudo mkfs -t ext3 /dev/sdf
sudo mkdir /mnt/data-store
sudo mkdir /mnt/data-store
echo "/dev/sdf   /mnt/data-store ext3 defaults,noatime 1 2" | sudo tee -a /etc/fstab
```

(**NOTE:** In Linux is seems you can either mount what Amazon gives you (eg "/dev/sdf") or what you can see in the system by using a tool like `lsblk` (eg "/dev/xvdf") and they will both be the same device. Useful!)

## EBS Snapshots

### Creating a snapshot

In the the EBS Volumes screen in EC2:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image35.png)

Selected "My Volume" \> "Actions" dropdown \> "Create snapshot":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image50.png)

In the "Create snapshot" screen I added a tag (like how I did when I created an EBS Volume) like the following:\
![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image47.png)

Then pressed "Create snapshot":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image45.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image7.png)

After a time and pressed the refresh button next to the "Recycle Bin" button:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image20.png)

### Creating Volume from snapshot

In the EBS Snapshots section of EC2, I selected "My Snapshot" \> "Actions" menu \> "Create volume from snapshot":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image14.png)

Default options except I gave it a tag of Key "Name" and Value "Restored Volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image43.png)

Then pressed "Create volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image28.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image40.png)

# Connect to instance with Amazon EC2 connect

In EC2, select instance \> press "Connect":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image49.png)

Use EC2 Instance connect, then press "Connect":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image39.png)

Then you get connected to your instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-update2/media/image37.png)

# Misc
# Amazon S3

## Creating a bucket

Opened up my management console, then navigated to S3:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image182.png)

Then I clicked "Create bucket"

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image135.png)

Used the following settings (only changed the name):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image348.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image85.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image150.png)

Then I pressed "Create bucket":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image191.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image113.png)

### Upload a file into an S3 bucket

From the sidebar I navigated to buckets:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image5.png)

I then selected my bucket "om-s3-encrypt":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image104.png)

Then I selected "Upload"

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image60.png)

I then pressed "Add files" and selected my file (make sure the file has
some content, I didnt add any first time and had to reupload my file):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image126.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image408.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image282.png)

Looking in the Bucket:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image273.png)

Could have also why uploading go "Properties" > "Server-side
encryption" > "Specify an encryption key":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image262.png)

Or I could have done it with SSE-KMS with my own key:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image257.png)

### Using aws-cli for S3 client keys

Created a client key with:

```

.openssl.exe enc -aes-128-cbc -k secret -P > ~/om-client-key.key

```

Copy a file to S3:

```

aws s3 cp /opt/docs/lab.txt s3://ChampSYS360/Lab4-2

```

But I needed to encrypt it with my client key, so I added the "--sse-c"
flags:

```

aws s3 cp --sse-c --sse-c-key {{ KEY_SECTION_FROM_OPENNSL_KEY_FILE }}
.testf1.txt s3://om-s3-encrypt

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image80.png)

And then I could download my file:

```

aws s3 cp --sse-c --sse-c-key {{ KEY_SECTION_FROM_OPENNSL_KEY_FILE }}
s3://om-s3-encrypt/testf1.txt .

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image300.png)

## Managing Key Management Service

First I navigated to Key Management Service:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image210.png)

Then I pressed "Create a key":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image334.png)

In step 1, setup Symmetric key type:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image29.png)

Step 2: Setup a label for my key:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image259.png)

Step 3: Because of using learner lab I needed to add "vocareum" and
"vocstartsoft" admin permissions:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image114.png)

Step 4: Same things needed for key usage permissions:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image305.png)

Step 5: I pressed "Finish":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image407.png)

Completed key:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image32.png)

# EBS

## Creating new EBS Volume

Opened management console and navigated to EC2:  
![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image413.png)

Then navigated to the Elastic Block Store > Volumes:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image203.png)

Then I pressed "Create volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image96.png)

And set the following specifications:

- Volume Type: General Purpose SSD (gp2)

- Size (GiB): 1

- Availability Zone: us-east-1a

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image268.png)

I also added a (pressed "Add tag")...

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image20.png)

…With a Key of "Name" and a Value of "My Volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image213.png)

Finally pressed "Create volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image447.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image431.png)

(Eventually moved into state "Available")

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image323.png)

## Attaching volume to EC2 instance

I selected my volume "My Volume" (clicked the checkbox to the right) >
"Actions" dropdown in the upper right > selected "Attach volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image125.png)

In the instance dropdown (under "Instance") I selected my instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image231.png)

And then I pressed "Attach volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image383.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image204.png)

In my EC2 instance page, I could select my instance (in this case "Lab")
with the checkbox > "Storage" tab and you could see my EBS volume
(which is highlighted below):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image386.png)

(**NOTE:** check the "Volume ID" to see if your EBS volume attached, I
had to press the refresh button, next to "Connect", once to get mine to
show up)

## Make a filesystem on a EBS Volume from a Linux instance

**NOTE:** EBS Volumes device name is assumed to be "/dev/sdf" (gets
renamed to "/dev/xvdf" internally on Linux), change as need be in
commands below

Following commands will create a filesystem, create a directory for
mounting, mount the EBS Volume, and add a line to /etc/fstab so that the
volume mounts on boot:

```

sudo mkfs -t ext3 /dev/sdf

sudo mkdir /mnt/data-store

sudo mkdir /mnt/data-store

echo "/dev/sdf /mnt/data-store ext3 defaults,noatime 1 2" | sudo tee -a
/etc/fstab

```

(**NOTE:** In Linux is seems you can either mount what Amazon gives you
(eg "/dev/sdf") or what you can see in the system by using a tool like
`lsblk` (eg "/dev/xvdf") and they will both be the same device.
Useful!)

## EBS Snapshots

### Creating a snapshot

In the the EBS Volumes screen in EC2:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image18.png)

Selected "My Volume" > "Actions" dropdown > "Create snapshot":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image385.png)

In the "Create snapshot" screen I added a tag (like how I did when I
created an EBS Volume) like the following:  
![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image298.png)

Then pressed "Create snapshot":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image62.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image163.png)

After a time and pressed the refresh button next to the "Recycle Bin"
button:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image367.png)

### Creating Volume from snapshot

In the EBS Snapshots section of EC2, I selected "My Snapshot" >
"Actions" menu > "Create volume from snapshot":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image139.png)

Default options except I gave it a tag of Key "Name" and Value "Restored
Volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image164.png)

Then pressed "Create volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image177.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image435.png)

# Connect to instance with Amazon EC2 connect

In EC2, select instance > press "Connect":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image376.png)

Use EC2 Instance connect, then press "Connect":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image346.png)

Then you get connected to your instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image143.png)

# Lab 5-1: LAMP Stack in AWS - Part 1

Made regular Amazon 2 instance (NOT DEFAULT - HAVE TO CHANGE AMI
IMAGE) - called om-LAMP (default settings, used my keygroup and security
group used before for ports 80,22,443)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image254.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image63.png)

Then I downloaded the needed packages:

```

sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2

sudo yum install -y httpd mariadb-server

```

And then I started httpd:

```

sudo systemctl start httpd

sudo systemctl enable httpd

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image392.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image426.png)

Then I modified the file permissions on the `/var/www` directory so
that ec2-user can manipulate files.

```

sudo usermod -a -G apache ec2-user

# Need to relog for groups

sudo chown -R ec2-user:apache /var/www

sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775
{} 

find /var/www -type f -exec sudo chmod 0664 {} 

```

After I setup a PHP file in the Apache document root

```

echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php

```

My PHP page:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image27.png)

Then I deleted it

```

rm /var/www/html/phpinfo.php

```

# Lab 5-2: LAMP Stack in AWS Part 2

First I started mariadb:

```

```

Then I ran `mysql_secure_installation` with answering `y` to all
options (by default root has no password, so for first prompt just press
Enter)

```

sudo mysql_secure_installation

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image287.png)

And enabled `mariadb`:

```

sudo systemctl enable mariadb

```

After I installed phpMyAdmin and restarted the necessary services:

```

sudo yum install php-mbstring -y

sudo systemctl restart httpd php-fpm

```

Then I downloaded phpMyAdmin, extracted it into /var/www/html, deleted
the tarball

```

wget
[<u>https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz</u>](https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz)

mkdir /var/www/html/phpMyAdmin && tar -xvzf
phpMyAdmin-latest-all-languages.tar.gz -C /var/www/html/phpMyAdmin
--strip-components 1

rm phpMyAdmin-latest-all-languages.tar.gz

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image185.png)

# Lab 5-3: Setting up WordPress on LAMP

First I downloaded the wordpress archive then extracted it:

```

wget
[<u>https://wordpress.org/latest.tar.gz</u>](https://wordpress.org/latest.tar.gz)

tar -xzf latest.tar.gz

```

Then I logged into mysql:

```

mysql -u root -p

```

And then ran the following to create a wordpress user , then a database,
and finally granting full privileges on the database to the wordpress
user (includes flushing the privileges and exiting.):

```

CREATE USER 'wordpress-user'@'localhost' IDENTIFIED BY
'your_strong_password';

CREATE DATABASE `wordpress-db`;

GRANT ALL PRIVILEGES ON `wordpress-db`.* TO
"wordpress-user"@"localhost";

FLUSH PRIVILEGES;

exit;

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image49.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image98.png)

Then I copied the sample php file:

```

cp wordpress/wp-config-sample.php wordpress/wp-config.php

```

And edited the `DB_NAME`, `DB_USER`, `DB_PASSWORD` variables to
reflect my environment, I also used the
[<u>https://api.wordpress.org/secret-key/1.1/salt/</u>](https://api.wordpress.org/secret-key/1.1/salt/)
website to get keys and salts and updated the KEYS and SALTS
accordingly:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image45.png)

**(NOTE: I originally messed up the DB_USER user and had to change it
later, above is the reflected changes - which is why the file is in
/var/www/html/wp-config.php)**

Then I copied the wordpress contents to /var/www/html:

```

cp -r wordpress/* /var/www/html/

```

Then I edited /etc/httpd/conf/httpd.conf to change `AllowOverride
None` to `AllowOverride All`

```

sudo vim /etc/httpd/conf/httpd.conf

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image247.png)

Finally I installed GD library for PHP :

```

sudo yum install php-gd

```

And restarted mariadb and httpd:

```

sudo systemctl restart httpd mariadb

```

This would allow my wordpress website to load, in which I filled it out
like the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image371.png)

And pressed "Install WordPress":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image19.png)

I pressed Log In, and logged in by filling in the username and password:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image14.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image190.png)

# Assignment 5-1 Protecting Data in Your Application

Current infrastructure setup for this assignment:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image119.png)

# KMS

## Creating an AWS KMS key

Searched and navigated to KMS in AWS console:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image317.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image446.png)

Then I selected to create a key, used the following settings:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image354.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image230.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image248.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image169.png)

Reviewed and pressed Finish at the end of the page:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image420.png)

# S3

## Storing an encrypted object in an S3 bucket

I navigated to S3 in the search bar > Buckets:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image258.png)

Selected the bucket (only one there) > went to the properties tab
(could see default encryption):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image56.png)

In the objects tab of the bucket I pressed Upload, selected my file with
"Add files":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image215.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image95.png)

In the properties section I expanded it (clicked on the arrow to get a
dropdown) > changed it to the following (may not see all settings by
default, have to select the ones available to get further settings! -
also note I chose my "MyKMSKey" key!):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image93.png)

I then pressed Upload:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image250.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image330.png)

## Change access permissions on AWS bucket

In Amazon S3, selecting my bucket, went to the "Permissions" tab:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image328.png)

Chose to "Edit" the "Block public access" settings > and cleared the

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image224.png)

And Unchecked the "Block all public access" > the "Save changes":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image384.png)

(Did confirm)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image228.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image46.png)

I then pressed the "Edit" to the right of the "Object Ownership" tab:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image236.png)

Selected to have ACLS enabled, selected the acknowledgment, and kept
bucket owner preferred checked, then pressed "Save changes":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image442.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image212.png)

Back in the buckets objects tab > I selected my object I wanted to make
public ("clock.png") > selected "Actions" dropdown > selected "Make
public using ACL":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image377.png)

(Did select "Make public" again to confirm)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image168.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image159.png)

I could then copy the URL from the objects overview and see an "Invalid
Argument" error indicating it is public (object is encrypted):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image199.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image171.png)

# CloudTrail

In AWS console, used search to navigate to cloudtrail:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image378.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image332.png)

Pressed 3 lines in upper right > selected "Event history":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image76.png)

Could use the "Lookup attributes" dropdown to select different
attributes and accordingly look for specific strings like below:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image90.png)

# EC2

## Encrypt EBS root volume of existing EC2 instance

Navigated to EC2 > instances tab > selected my instance (LabInstance)
and in its storage tab can see the volume is not encrypted (**TAKE NOTE
OF THE ROOT DEVICE NAME IS NOW!!!)**:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image395.png)

So I stopped the instance (agreed at popup):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image13.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image195.png)

I then clicked on the link of the Volume ID:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image430.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image433.png)

And then selected the instance > selected "Actions" > "Create
snapshot":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image350.png)

I then created a snapshot with a tag of key "Name" and value
"Unencrypted Root Volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image235.png)

Would then press "Create snapshot":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image12.png)

I then navigated in the right sidebar to "Snapshots" under "Elastic
Block Store":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image78.png)

I waited for the snapshot to finish (refresh button to the left of the
recycle bin was used) > Then "Actions" > "Create volume from
snapshot":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image31.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image249.png)

I FIRST MADE SURE TO SELECT THE RIGHT AVAILABILITY ZONE FOR MY INSTANCE
(in this case "us-east-1f"):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image281.png)

I scrolled down to the Encryption section > selected to enable
encryption via the check box labeled "Encrypt this volume" > used the
dropdown under "KMS key" to select my key:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image136.png)

Then I pressed "Create volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image419.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image209.png)

Back in the "Volumes" section of "Elastic Block Store", I used the
pencil when hovering near each Volume and named them like the following
(notice that the old volume has no encryption and the new one does!):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image147.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image381.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image333.png)

Then I selected to detach the old volume (select old volume > Actions
> Detach volume), made sure to agree to popups:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image10.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image142.png)

Then I selected to attach the new volume (select old volume > Actions
> Attach volume):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image103.png)

While attaching I selected my "LabInstance" instance from the instance
dropdown:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image91.png)

And changed the device name to "dev/xvda" as that was the device name of
the old volume in the instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image278.png)

After I pressed "Attach volume":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image137.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image366.png)

In services looked up services, and selected VPC:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image399.png)

Navigated to "Security groups" > selected "Create security group":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image110.png)

Created the following security group:

(Basic details, did have to select the VPC)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image68.png)

(Selected to Add a inbound rules > added a type for MySQL/Aurora
(3306))

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image352.png)

Overall:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image416.png)

And pressed at the bottom right "Create security group":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image158.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image4.png)

Searched for RDS in the services search:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image242.png)

Navigated to the "Subnet groups":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image357.png)

Then selected "Create DB subnet group" and entered the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image349.png)

(Used the dropdowns to select the availability zones and subnets)

Then pressed "Create":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image127.png)

Then I went to databases:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image220.png)

Then I pressed "Create database" > and filled it in with the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image166.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image153.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image445.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image244.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image261.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image372.png)

Then I pressed "Create database":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image380.png)

Then I accessed the lab-db instance > recorded the "Endpoint & port":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image109.png)

# DynamoDB

Searched for and opened the DynamoDB console:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image340.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image218.png)

Then I selected "Create table" and entered the following table,
partition, and sort key:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image302.png)

Then I scrolled to the bottom then I selected "Create table":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image151.png)

Then I pressed "Explore table items":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image26.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image280.png)

Then I pressed "Create item":

Then I selected "Add new attribute" and selected "Number":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image270.png)

Called it "Awards":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image404.png)

Then I did the same for "AlbumTitle", selecting String instead of
number:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image232.png)

I filled in the values as follows:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image353.png)

And pressed "Create item":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image146.png)

I made 8 more entries:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image222.png)

In the Indexes tab I pressed "Create index":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image387.png)

Then I set the Partition key to "AlbumTitle" and then pressed "Create
index":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image337.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image184.png)

Created a basic S3 bucket for the lab:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image34.png)

Uploaded the following files:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image266.png)

In Dynamodb I went to the "Import from S3" section:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image131.png)

Then I pressed "Import from S3" > filled in step 1 like the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image30.png)

Set this in step 2:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image418.png)

Defaults for step 3:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image58.png)

Overall:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image437.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image70.png)

It would fail but still show up in my Tables:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image112.png)

First I accessed Elastic Beanstalk:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image441.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image17.png)

Then I clicked on the Elastic Beanstalk application:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image1.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image382.png)

I could see that I have a domain link, which when put into a browser
showed a 404 since I had not yet set any running code:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image161.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image326.png)

I downloaded this
[<u>https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/samples/tomcat.zip</u>](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/samples/tomcat.zip)
example code. Then I selected the "Upload and deploy" button on my
instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image24.png)

In the popup I would select "Choose file" > selected my downloaded zip
"tomcat.zip":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image6.png)

Then I selected "Deploy", which AWS informed me was uploaded
successfully:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image401.png)

After a minute or 2, I went back to my domain URL and saw it had
updated:  
![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image47.png)

I could also see these instances running in EC2:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image296.png)

# Enabling TLS on server

First I booted up an AWS free tier **<u>EC2 Amazon Linux 2 (HVM)</u>**
with the following settings (in the learner lab):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image307.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image42.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image335.png)

I then SSH'd into the instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image128.png)

Then I updated the system:

```

sudo yum update -y

```

Then I installed and enabled httpd:

```

sudo yum install httpd -y

sudo systemctl enable --now httpd

```

Confirmed it was running:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image189.png)

And installed mod_ssl:

```

sudo yum install -y mod_ssl

```

I then made a dummy self signed certificate:

```

sudo /etc/pki/tls/certs/make-dummy-cert /etc/pki/tls/certs/localhost.crt

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image336.png)

Then in "/etc/httpd/conf.d/ssl.conf" file I commented out the following
line "SSLCertificateKeyFile /etc/pki/tls/private/localhost.key":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image391.png)

And restarted httpd:

```

sudo systemctl restart httpd

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image299.png)

Could navigate to HTTPS

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image339.png)

# Hardening

I change the following in "/etc/httpd/conf.d/ssl.conf":

Commented out "SSLProtocol all -SSLv3" to "SSLProtocol -SSLv2 -SSLv3
-TLSv1 -TLSv1.1 +TLSv1.2"

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image124.png)

Then I got my Apache and Openssl version:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image396.png)

And entered it into the Mozilla SSL Configuration Generator:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image121.png)

(I would copy the "SSLCipherSuite" line)

Then I went back to "/etc/httpd/conf.d/ssl.conf" > commented out the
"SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5" line and replaced it with the
copied version from the Mozilla website:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image94.png)

Finally I uncommented the line "#SSLHonorCipherOrder on":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image283.png)

I would then restart httpd:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image200.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image134.png)

I would use Duck DNS to generate a DNS domain (would have to record the
AWS instance IP > put it under "current ip" > then I clicked "update
ip":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image138.png)

Testing it with a nslookup:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image117.png)

On my AWS EC2 instance, I downloaded EPEL =, installed the repository
packages, and enabled EPEL:

```

sudo wget -r --no-parent -A 'epel-release-*.rpm'
https://dl.fedoraproject.org/pub/epel/7/x86_64/Packages/e/ sudo rpm -Uvh
dl.fedoraproject.org/pub/epel/7/x86_64/Packages/e/epel-release-*.rpm
sudo yum-config-manager --enable epel*

```

Could see repolist:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image329.png)

Then in "/etc/httpd/conf/httpd.conf", I added the following under the
"Listen 80" directive (for my domain):

```

<VirtualHost *:80>

> DocumentRoot "/var/www/html" ServerName "om-lab-82.duckdns.org"

ServerAlias "om-lab-82.duckdns.org"

</VirtualHost>

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image421.png)

Then I restarted httpd:

```

sudo systemctl restart httpd

```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image429.png)

Then I installed certbot:

```

sudo yum install -y certbot python2-certbot-apache

```

And ran Certbot:  
```

sudo cerbot

```

And filled it out like the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image388.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image149.png)

Do it with Windows 2022

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image355.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image132.png)

# Enable Detailed Monitoring

In EC2, selected my instance then "Actions" > "Monitor and
Troubleshoot":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image368.png)

Then I selected "Enable" > pressed "Confirm":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image57.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image267.png)

Then I searched for and went to "CloudWatch":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image75.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image308.png)

Then I went to "Metrics" dropdown, pressed it, and selected "All
metrics":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image92.png)

Then I selected "EC2" > "Per-Instance Metrics":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image122.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image309.png)

I could then select my instance and then it would graph above:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image22.png)

In "Graphed metrics" I could also change the period to 1 minute:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image188.png)

# Add Cloudwatch alarm

I selected my EC2 instance > "Monitor and troubleshoot" > "Manage
CloudWatch alarms":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image40.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image252.png)

In the Manage CloudWatch alarms, I turned off the "Alarm notification":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image54.png)

Then I set the alarm threshold for more than 10 packets (bytes) for
"Network packets in":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image48.png)

Then I pressed "Create":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image44.png)

Via pings I could trigger the alarm:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image69.png)

# Creating a CloudTrail trail with CloudWatch Logs enabled

I could access cloudtrail by searching for it:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image111.png)

Then I could go to "Event history" on the left side of the screen, where
by default the lookup attribute is "Read-only":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image239.png)

I could change this to something like "Event source" and then use the
text box to the right to filter the source:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image311.png)

I could then switch over the the "Trails" tab:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image172.png)

Here I could create a trail by pressing "Create trail" in the upper
right > and filling in the trail attributes like follows:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image50.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image165.png)

I could then press the "Next" button…:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image276.png)

…and fill out the log events page like the following

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image66.png)

I would then press the "Next" button to create the trail.

(Below shows what it might look like completed)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image227.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image364.png)

# Creating an SNS topic and subscribing to it

First I went to the Amazon SNS console:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image438.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image411.png)

I then selected the ![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image41.png) menu icon in the top right
corner > then selected "Topics":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image71.png)

I then pressed "Create topic" in the upper right corner and filled it
out like the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image362.png)

(Note, did have to click on the "Access policy - *optional*" section to
have it dropdown, where I filled out it's options)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image162.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image157.png)

I then pressed "Create topic":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image35.png)

I then pressed "Create subscription":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image284.png)

And filled it out like the following (did have to selected the protocol
dropdown > selected "Email" as seen below, I also filled in the
"Endpoint" section ):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image440.png)

I would then press "Create subscription":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image253.png)

I would then receive an email to confirm that subscription:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image304.png)

When pressed it generates the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image398.png)

# Creating an EventBridge rule to monitor security groups

First I searched for Amazon EventBridge and went to its page:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image325.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image390.png)

Then I selected "Create a rule" > and filled it out step 1 with the
following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image81.png)

Then i filled out step 2 (after pressing the "Next" button on step 1):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image393.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image64.png)

(I did have to select the custom pattern button, and filled out the JSON
with an event JSON pattern!)

Then i filled out step 3 (after pressing the "Next" button on step 2):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image319.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image313.png)

NOTE: I would press the "Configure input transform" and fill out the
Target input transformer input path and Template field like the
following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image251.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image397.png)

And press confirm, then "Next" back in the main screen:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image193.png)

For step 4 I would simply choose next, and in step 5 "Review and create"
I would simply scroll to the buttom and press create:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image67.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image72.png)

If I was to make a change that activated this eventbridge rule (such as
change a security groups rules) I would receive an alert and an email:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image216.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image120.png)

# Creating a CloudWatch alarm based on a metrics filter

First I searched for "Cloudwatch" and went to its console:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image316.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image358.png)

I then expand "Logs" section on the left side bar > "Log groups":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image292.png)

I then selected the log group I wanted using its right check box >
"Actions" > "Create metric filter":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image21.png)

Then in step 1 I defined a filter pattern:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image38.png)

I then pressed "Next" in the lower left, where I filled in the
following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image77.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image288.png)

I then pressed "Next" > "Create metric filter":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image156.png)

(NOTE: I would later reassign the "Metric name" to
"ConsoleLoginFailureCount"!)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image196.png)

In the metrics filter tab of my log group (where it puts you when
creating the log group) I could select the checkbox on my
"ConsoleLoginErrors" > "Create alarm":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image82.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image275.png)

I would fill out the alarm like the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image87.png)

(NOTE: I would later change "CloudTrailMetrics" to
"ConsoleLoginFailureCount")

Then I pressed "Next" and in step 2 filled out the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image409.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image363.png)

I pressed "Next" and in step 3 gave an alarm name:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image99.png)

I would press "Next" and in step 4 press "Create alarm":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image206.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image133.png)

After making some failed login data (using a test IAM user, copying
there console sign in on a incognito browser, failing the login a few
times) I could go to the "Metrics" dropdown in Cloudwatch > "All
metrics":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image16.png)

After a few seconds my custom namespace appeared:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image310.png)

I could select it > "Metrics with no dimensions" (may have to reload
the page to see it):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image303.png)

I could select my wanted metric > "Graph this metric only":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image360.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image240.png)

I also received an email:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image347.png)

I could then go to "Log insights" under "Log" dropdown on the left:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image11.png)

Select "Browse log groups" > selected my log group:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image97.png)

With this I could run queries against my logs:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image351.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image51.png)

# Creating a VPC

First I went to the VPC console:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image274.png)

Then I could select "Create VPC" on the top of the page:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image369.png)

Then I specified the following specifications:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image55.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image297.png)

Then I pressed "Create VPC":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image61.png)

After it finished I pressed "View VPC":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image107.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image234.png)

I could then see my subnet in "Subnets" panel:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image194.png)

I could then see my Internet Gateway in "Internet Gateways" panel:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image241.png)

I could also see my route table:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image73.png)

# Launching an instance into my VPC

I could then an EC2 instance > in the instance setup press "Edit" to
the right on the "Network settings" dropdown > could select my VPC.

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image406.png)

I could also specify a subnet:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image290.png)

I then added an additional security group rule for HTTP (had to first
press "Add security group rule" and then filled it out like the
following)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image178.png)

I also ensured that my keypair was selected:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image427.png)

I then selected to "Launch instance":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image361.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image175.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image211.png)

# Assign an elastic ip to my instance

I went into the VPC console > "Elastic IPs" on the left:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image331.png)

I then selected "Allocate Elastic IP address" > pressed "Allocate":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image145.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image115.png)

I then selected the allocated address > "Actions" > "Associate Elastic
IP address":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image245.png)

Then selected my instance in the page:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image202.png)

And then I pressed "Associate":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image315.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image306.png)

I could then in my instance see a public address for my instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image373.png)

And I could SSH into it:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image345.png)

# Creating VPC from scratch

Selected to Create a VPC from the VPC console page > "VPC only" >
filled it out like the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image403.png)

I would then press "Create VPC":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image152.png)

I then went to the subnets panel and selected "Create subnet":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image294.png)

And filled it out with the following (selected my new VPC. set a subnet
name, us-east-1a as the availability zone, and set the IPv4 subnet CIDR
block to '10.0.1.0/24'):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image389.png)

Then I would press "Create subnet":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image320.png)

I then pressed "Create subnet" again > set the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image201.png)

Selected to create that subnet:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image271.png)

I went into "Internet gateways" > "Create internet gateway":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image341.png)

I set it to the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image356.png)

And pressed "Create internet gateway":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image223.png)

I went back to the internet gateways page > selected "IGW" > "Actions"
> "Attach to VPC":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image233.png)

I would select my VPC from the "Available VPCs" page > then press
"Attach internet gateway":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image246.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image144.png)

I then went to "Route Tables" > "Create route table":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image130.png)

I then could set a name of "PublicRouteTable" and also my VPC:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image327.png)

Then I selected "Create route table":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image155.png)

I would do the same for a different table named "PrivateRouteTable":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image74.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image101.png)

I would select my public route table > "Subnet associations" > "Edit
subnet associations":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image237.png)

I would then select my public subnet:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image374.png)

Pressed "Save associations":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image15.png)

I would do this same process for the private route table and subnet:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image321.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image79.png)

Back on the public route table > "Routes" > "Edit routes":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image424.png)

I would add a route with "Add route" > then filled out the destination
(0.0.0.0/0) and selected to use my made internet gateway:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image23.png)

I pressed "Save changes":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image344.png)

I then created an instance using the public subnet:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image412.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image105.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image186.png)

And one on the private subnet:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image207.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image179.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image264.png)

NOTE: I would go back later and create/assign a security group that
allows ping and ICMP

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image255.png)

# AWS NAT Gateway

First I went to the VPC section, then "NAT gateways":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image83.png)

Then I pressed "Create NAT Gateway" > set a name, subnet, and set the
connectivity type to Public, as well I pressed "Allocate Elastic IP" and
used the dropdown to assign it:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image187.png)

I went to the private route table:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image141.png)

Then I pressed "Edit routes" > set to the following to select my NAT
gateway:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image405.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image436.png)

# AWS VPC NACLs

I set my subnet to auto assign public IPv4 addresses:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image100.png)

First I setup 2 Amazon Linux hosts with the following names
"apache-lab11" and "jump-lab11" (both were configured with my testVPC,
PublicSubnet, as well a security group allowing SSH from anywhere as
well as adding my key):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image2.png)

Then I ran the following on the web host `sudo yum install httpd -y`
and changed the line in /etc/httpd/conf/httpd.conf that is "Listen 80"
to "Listen 8080":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image170.png)

And started apache with `sudo systemctl restart httpd`

On the jump box I would scp my ssh key and set the right permissions:

```

scp -i C:Usersoliver.mustoeDownloadsoliver_keypair01.pem
C:Usersoliver.mustoeDownloadsoliver_keypair01.pem
ec2-user@ec2-54-173-163-

80.compute-1.amazonaws.com:

ssh -i C:Usersoliver.mustoeDownloadsoliver_keypair01.pem
[<u>ec2-user@ec2-54-173-163-80.compute-1.amazonaws.com</u>](mailto:ec2-user@ec2-54-173-163-80.compute-1.amazonaws.com)

chmod 400 oliver_keypair01.pem

```

I would make sure my Apache system had proper security groups for ports
80,443:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image295.png)

I went to VPC > Network ACLs:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image181.png)

I would then press "Create network ACL" > named it "Private-Lab11" in
my VPC (I would make another acl called "Public-lab11"):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image102.png)

Created ACLs:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image279.png)

For my ACLs I needed to fit the following criteria:

- Public Subnet:

  - Allow Internet access to port 80 on your Public Instance (web
    > server)

  - Allow Private Subnet access to port 8080 on your Public Instance
    > (web server)

  - Block Internet access to port 8080 on your Public Instance (web
    > server)

  - Allow all other inbound access

  - Allow outbound Internet access

- Private Subnet:

  - Allow inbound SSH to your Private Instance from your Bastion-Jump
    > Box Only

  - Allow all other inbound access

  - Block outbound access to FTP (port 21) from Private subnet

  - Allow all other outbound access from the Private subnet

In my Public acl I would add the following rules (would use "Edit
inbound rules" or "Edit outbound rules" to set the rules, like a
security group!):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image359.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image256.png)

In my Private acl I would add the following rules (would use "Edit
inbound rules" or "Edit outbound rules" to set the rules, like a
security group!):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image160.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image422.png)

Inside my Public subnet I would press "Edit network ACL association" and
change it to my newly created ACL:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image410.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image217.png)

I would press "Save":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image89.png)

I would do this same process but for my private subnet/newly created
private acl:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image28.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image402.png)

First I went to the CloudWatch Console:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image289.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image243.png)

I went to log groups > "Create log group":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image148.png)

I would enter log group information:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image37.png)

Then I pressed "Create":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image176.png)

Then I went to CloudTrail:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image8.png)

Then I pressed Trail > "Create a trail":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image183.png)

I set the general details for the trail:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image314.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image219.png)

I then pressed Next - filled in log events:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image108.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image434.png)

I reviewed and then pressed "Create trail":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image33.png)

This gives an error in learner lab, but still works:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image291.png)

Then launched a given stack, entered the following details:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image118.png)

Confirmed subscription:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image394.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image400.png)

Then I went to Amazon EventBridge:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image414.png)

I would then go to "Rules" > and pressed "Create rule":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image36.png)

I would fill out the rule like the following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image53.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image365.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image265.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image338.png)

No tags, and on the last screen I clicked to create the rule:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image174.png)

I then went to IAM > Users > Create user:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image197.png)

I will then specify the following user:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image214.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image173.png)

Reviewed and pressed "Create user":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image301.png)

Will give error, but did receive email:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image221.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image9.png)

I went back to eventbridge > rules > create rule > created the
following:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image226.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image25.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image59.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image260.png)

Pressed "Skip to Review and create" then "Create rule":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image116.png)

I then went to S3 > pressed "Create bucket" > gave it a bucket name
'aws-athena-query-results-oliverlab12':

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image417.png)

Everything else was left default, then I pressed "Create bucket":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image269.png)

Then I went to the Athena console:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image180.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image277.png)

I then pressed "Query editor" > "Edit settings":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image208.png)

Selected my bucket:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image192.png)

"Save":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image322.png)

I then went to CloudTrail > "Event history" > "Create Athena table":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image318.png)

Selected my S3 bucket location:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image225.png)

Back in athena a "default" database was selected and I saw the table
name:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image3.png)

I could then query:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image123.png)

# Create an AMI for Auto Scaling

Go to ec2, and select an instance that is running (like "Web Server 1"):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image86.png)

Then I selected "Actions" > "Image and templates" > "Create image":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image65.png)

I then gave the image a name, a description, and pressed "Create Image":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image167.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image439.png)

# Task 2: Create a Load Balancer

In EC2, I went to "Target Groups" in the left side panel

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image129.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image293.png)

I then selected "Create target group" > selected the target type to be
instances, set the name, and selected the VPC I wanted from the
dropdown:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image286.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image343.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image272.png)

I pressed "Next" > on step 2 I selected simply to "Create target
group":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image342.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image324.png)

I then went to "Load Balancers" (navigated with the left hand dropdown):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image198.png)

I then clicked the right hand dropdown arrow next to "Create load
balancer" and selected "Create Application Load Balancer":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image415.png)

In the setup I would set the load balancer name, which VPC to use,
selected both availability zones and the 2 public subnets within them,
and selected to only use my "Web Security Group" instead of the
"default", and set the listener for HTTP:80 default action to forward to
"LabGroup":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image229.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image263.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image375.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image443.png)

I then pressed "Create load balancer":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image370.png)

# Task 3: Create a Launch Template and an Auto Scaling Group

In EC2 I went to "Launch Templates" on the side menu > then I pressed
"Create launch template":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image312.png)

I would set the following settings:

- **Launch template name:** LabConfig

- Under **Auto Scaling guidance**, select *Provide guidance to help me
  > set up a template that I can use with EC2 Auto Scaling*

- In the Application and OS Images (Amazon Machine Image) area, choose
  > *My AMIs*.

  - **Amazon Machine Image (AMI)**: choose *Web Server AMI*

- **Instance type:** choose *t2.micro*

- **Key pair name**: choose *vockey*

- **Firewall (security groups)**: choose *Select existing security
  > group*

  - **Security groups**: choose *Web Security Group*

- Scroll down to the **Advanced details** area and expand it.

  - Scroll down to the **Detailed CloudWatch monitoring** setting.
    > Select *Enable  
    > *Note: This will allow Auto Scaling to react quickly to changing
    > utilization.

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image423.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image43.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image432.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image7.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image52.png)

(All of the rest of the settings were left default!)

I then pressed "Create launch template":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image285.png)

With this complete I went back to the launch templates menu > selected
my template > "Actions" > "Create Auto Scaling group":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image84.png)

In step 1 I set the auto scaling group name and the launch template:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image428.png)

In step 2 I set the VPC, and the availability zones/subnets (private
subnets this time!):

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image106.png)

In step 3 I attached the auto scaling group to a load balancer and
enabled group metrics collection within CloudWatch:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image425.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image39.png)

In step 4 I set a group size, and scaling policy:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image154.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image444.png)

In step 5 I left settings to default, and in step 6 I added a tag named
"Name" and set it appropriately:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image205.png)

In step 7 I pressed the "Create Auto Scaling group" at the bottom of the
page:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image88.png)

# Task 4: Verify that Load Balancing is Working

In EC2 > "Target Groups" > selecting the "LabGroup" now shows 2
instances up:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image379.png)

In "Load Balancers" the load balancer exists, and when you copy it's DNS
name you can open it in a new tab and see details on it:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image238.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-360/aws-all/media/image140.png)
