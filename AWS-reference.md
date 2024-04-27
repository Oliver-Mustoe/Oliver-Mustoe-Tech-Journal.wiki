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

