This page journals content related to SYS-350 milestone 9.

**Table of Contents:**

-   [Services tutorial](#services-tutorial)

-   [Dashboard tutorial](#dashboard-tutorial)

-   [Template tutorial](#template-tutorial)

    -   [Create images](#create-images)

    -   [Create flavors](#create-flavors)

-   [Identities tutorial](#identities-tutorial)

    -   [Domain management](#domain-management)

    -   [Role management](#role-management)

    -   [Management of projects](#management-of-projects)

    -   [User and group management](#user-and-group-management)

    -   [Membership and assignment management](#membership-and-assignment-management)

    -   [Final Setup](#final-setup)

-   [Multi-tenant management](#multi-tenant-management)

    -   [Setting up access to multi-environment](#setting-up-access-to-multi-environment)

    -   [Setting up openstack SSH keypair](#setting-up-openstack-ssh-keypair)

-   [Network management](#network-management)

    -   [Create networks and subnets](#create-networks-and-subnets)

    -   [Create routers](#create-routers)

    -   [Create floating IPs](#create-floating-ips)

    -   [Create Security Group](#create-security-group)

-   [Instances management](#instances-management)

    -   [Launch instances](#launch-instances)

    -   [Associate floating IP to instance](#associate-floating-ip-to-instance)

    -   [Allowing security group to access instance](#allowing-security-group-to-access-instance)

    -   [Accessing instance](#accessing-instance)

    -   [Deleting instances](#deleting-instances)

-   [Definitions](#definitions)

    -   [Domain](#domain)

    -   [Projects](#projects)

-   [Troubleshooting](#troubleshooting)

    -   [Microstack Domain Fix](#microstack-domain-fix)

    -   [Microstack openrc fix for terminal](#microstack-openrc-fix-for-terminal)

# Services tutorial {#services-tutorial}

Can see services with:

```         
microstack.openstack catalog list
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image1.png)

And can see users:

```         
microstack.openstack user list
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image2.png)

List images:

```         
microstack.openstack image list
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image3.png)

List the networks:

```         
microstack.openstack network list
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image4.png)

List hypervisors:

```         
microstack.openstack hypervisor list
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image5.png)

# Dashboard tutorial {#dashboard-tutorial}

Can use the dropdown in the OpenStack web gui \> to change the theme:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image6.png)

I can also go to "Identity" \> "Users":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image7.png)

Then "Create User" \> create a new admin user named "oliver":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image8.png)

Logged in as that user:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image9.png)

Can see images in "Project" \> "Images":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image10.png)

Can list hypervisors in "Admin" \> "Compute" \> "Hypervisors":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image11.png)

Can see users in "Identity" \> "Users":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image12.png)

# Template tutorial {#template-tutorial}

## Create images {#create-images}

I downloaded the focal image:

``` bash
wget https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64-disk-kvm.img
```

Then I created my image:

``` bash
microstack.openstack image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/focal-server-cloudimg-amd64-disk-kvm.img --private ubuntu-focal
```

Image gets created:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image13.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image14.png)

I could also create an image from the web gui \> "Admin" \> "Images":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image15.png)

Then "Create Image":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image16.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image17.png)

## Create flavors {#create-flavors}

I could then create my flavor:

``` bash
microstack.openstack flavor create --ram 1024 --disk 10 --vcpus 1 oliver-flavor
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image18.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image19.png)

Could also go through the web gui and go to "Admin" \> "Compute" \> "Flavors":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image20.png)

Then "Create Flavor":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image21.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image22.png)

# Identities tutorial {#identities-tutorial}

## Domain management {#domain-management}

I created my domain "oliverdomain":

``` bash
microstack.openstack domain create --description "olivers_domain" oliverdomain
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image23.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image24.png)

Then I created a admin user "oadmin" and added the admin role (in my domain):

``` bash
microstack.openstack user create --domain oliverdomain --password <insert_oadmin_password_here> oadmin
microstack.openstack role add --domain oliverdomain --user-domain mydomain --user oadmin admin
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/nimage1.png)

I also added the following to "/var/snap/microstack/common/etc/horizon/local_settings.d/\_05_snap_tweaks.py" to enable domains:

```         
# Setup multidomain support
OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True
OPENSTACK_KEYSTONE_DEFAULT_DOMAIN = "Default"
```

Additions seen added to `_05_snap_tweaks.py`:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image26.png)

Then I ran:

``` bash
sudo snap restart microstack.horizon-uwsgi
```

With this I could login as my created user in my domain:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image27.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image28.png)

## Role management {#role-management}

I could then create a role:

``` bash
microstack.openstack role create _olivermember_
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image29.png)

And could see all roles with:

``` bash
microstack.openstack role list
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image30.png)

## Management of projects {#management-of-projects}

I could create a project named "oliverproject" in the domain "oliverdomain":

``` bash
microstack.openstack project create --domain oliverdomain oliverproject
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image31.png)

And then I could list all of the projects in my "oliverdomain":

``` bash
microstack.openstack project list --domain oliverdomain
```

![A screen shot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image32.png)

I could also create a project by logging into my "oliverdomain" as my "oadmin" user on the web gui \> "Identity" \> "Projects":

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image33.png)

Then I could press "Create Project" \> fill it in with the following information:

![A screenshot of a project Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image34.png)

After pressing "Create Project" \> project will be created like it was in the command line:

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image35.png)

## User and group management {#user-and-group-management}

I created a new user in my "oliverdomain":

``` bash
microstack.openstack user create --domain oliverdomain --password <insert_oadmin2_password_here> oadmin2
```

And I created a group in my "oliverdomain":

``` bash
microstack.openstack group create --domain oliverdomain olivergroup
```

Listed out groups:

```         
microstack.openstack group list --domain mydomain
```

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image36.png)

## Membership and assignment management {#membership-and-assignment-management}

I could add my "oadmin2" user to the "olivergroup" in the "oliverdomain":

``` bash
microstack.openstack group add user --group-domain oliverdomain --user-domain oliverdomain olivergroup oadmin2
```

Then I could assign the oliverproject's "member" role to the "olivergroup":

``` bash
microstack.openstack role add --project oliverproject --project-domain oliverdomain --group olivergroup --group-domain oliverdomain member
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image37.png)

Logged in as oadmin2, can see project:

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image38.png)

I also can add a user to a group by going to the web gui \> "Identity" \> "Groups":

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image39.png)

Then selecting a group ("olivergroup" in this case and selecting "Manage Members"):

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image40.png)

And finally "Add Users" (no users were added as oadmin2 was already added via cli):

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image41.png)

I could add a group to a project by going to "Identity" \> "Projects":

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image42.png)

Then pressing "Manage Members" \> where I could add users or groups to the project (using the "Project Members" or "Project Groups" tabs):

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image43.png)

## Final Setup {#final-setup}

I would add my "oadmin" user to the "oliverproject" as a admin/member:

``` bash
microstack.openstack role add --project oliverproject --project-domain oliverdomain --user oadmin --user-domain oliverdomain member
microstack.openstack role add --project oliverproject --project-domain oliverdomain --user oadmin --user-domain oliverdomain admin
```

And after logging in and out I could see I was apart of the project:

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image44.png)

As well I clicked on "admin" in the upper right corner \> "OpenStack RC File" to download the rc file:

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image45.png)

I would (IN A NEW TERMINAL SESSION) rename that downloaded .sh file and source it, allowing me to be logged in as my "oadmin" user, in the "oliverdomain", in the CLI!:

``` bash
mv ~/Downloads/oliverproject-openrc.sh ~/Downloads/oliverdomain_oadmin.sh
source ~/Downloads/oliverdomain_oadmin.sh
```

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image46.png)

(in [Microstack openrc fix for terminal](#microstack-openrc-fix-for-terminal) I describe a way to use this with our microstack setup!)

# Multi-tenant management {#multi-tenant-management}

(**NOTE:** Requires [Identities tutorial](#identities-tutorial) to be finished as this tutorial uses/references its created domains/projects/roles/users & groups!)

## Setting up access to multi-environment {#setting-up-access-to-multi-environment}

First I set a Python virtual environment for openstack up by installing needed Python libraries:

``` bash
sudo apt install python3-pip python3.10-venv -y
```

Then I setup my environment, sourced it, and installed python-openstackclient:

``` bash
python3 -m venv openstack
source openstack/bin/activate
pip install python-openstackclient
```

After that I sourced my oadmin2 .sh file:

``` bash
source ~/Downloads/oliverdomain_oadmin2.sh
```

## Setting up openstack SSH keypair {#setting-up-openstack-ssh-keypair}

I then created a openstack SSH keypair with the following:

``` bash
openstack --insecure keypair create --private-key ./mykeypair.pem --type ssh mykeypair
```

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image47.png)

Keypair made:

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image48.png)

From the web gui I could have gone from "Project" \> "Compute" \> "Key Pairs":

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image49.png)

Then pressed "Create Key Pair" and created a SSH keypair (SSH was not selected by default, needed to use dropdown):

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image50.png)

Could then press "Create Key Pair" to create the key.

# Network management {#network-management}

(**NOTE:** Requires [Identities tutorial](#identities-tutorial) to be finished as this tutorial uses/references its created domains/projects/roles/users & groups!)

First I made sure I was sourced into my python environment and my oadmin rc file (made in [Multi-tenant management](#multi-tenant-management)):

``` bash
source ~/openstack/bin/activate
source ~/Downloads/oliverdomain_oadmin2.sh
```

After setting that up, I went to the web gui and I could navigate to the Network Topology from "Project" \> "Network" \> "Network Topology":

![A computer screen shot of a network Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image51.png)

## Create networks and subnets {#create-networks-and-subnets}

In the terminal I created my own network:

``` bash
openstack --insecure network create olivernetwork
```

![A computer screen shot of a black screen Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image52.png)

Listed networks:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image53.png)

I also created a subnet:

``` bash
openstack --insecure subnet create --network olivernetwork --subnet-range 192.168.0.0/24 --allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 oliversubnet
```

![A black rectangle with white text Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image54.png)

Listed subnets:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image55.png)

I also could have used the web gui and navigated to "Project" \> "Network" \> "Networks":

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image56.png)

And used "Create Network" to create my olivernetwork/oliversubnet:

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image57.png)

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image58.png)

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image59.png)

After pressing the blue "Create" button, network would be created!

(**FUN FACT:** Can create networks with the same name)

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image60.png)

![A screen shot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image61.png)

I would delete the web gui created network.

``` bash
openstack --insecure network delete 07374b42-2d6b-4c9e-a8d1-3976ec000fc3
```

![A computer screen with white text Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image62.png)

## Create routers {#create-routers}

After that I created a router with:

``` bash
openstack --insecure router create oliverrouter
```

"oliverrouter" created with a listing of all routers:

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image63.png)

Then I set the external gateway as the gateway for "oliverrouter":

``` bash
openstack --insecure router set --external-gateway external oliverrouter
```

And attached the router to the "oliversubnet":

``` bash
openstack --insecure router add subnet oliverrouter oliversubnet
```

In the web gui I could have gone to "Project" \> "Network" \> "Routers":

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image64.png)

Then "Create Router":

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image65.png)

After selecting the router, I could have gone to the "Interfaces" section \> then pressed "Add interface" and chosen my subnet from the subnet dropdown.

## Create floating IPs {#create-floating-ips}

I allocated a floating IP from the external network with the following:

``` bash
openstack --insecure floating ip create external
```

![A computer screen shot of a black screen Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image66.png)

And I could list all floating ips as well:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image67.png)

I could have allocated a floating IP by going to the web gui \> "Project" \> "Network" \> "Floating IPs" \> pressing "Allocate IP to Project" on the right":

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image68.png)

After pressing "Allocate IP":

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image69.png)

## Create Security Group {#create-security-group}

I created a security group:

``` bash
openstack --insecure security group create oliversecuritygroup
```

![A black screen with white text Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image70.png)

And then I could add a rule to the security group allowsing SSH ingress:

``` bash
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress oliversecuritygroup
```

![A black screen with white text Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image71.png)

As well I could list out all of the security groups rules:

``` bash
openstack --insecure security group rule list oliversecuritygroup
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image72.png)

I also could have gone to the web gui "Project" \> "Network" \> "Security Groups". Then used the "Create Security Group" button to make a security group, then selected it and used the "Add Rule" button to add a rule for SSH (selected from the dropdown.)

# Instances management {#instances-management}

(**NOTE:** Requires [Identities tutorial](#identities-tutorial) to be finished as this tutorial uses/references its created domains/projects/roles/users & groups!)

First I made sure I was sourced into my python environment and my oadmin rc file (made in [Multi-tenant management](#multi-tenant-management)):

```         
source ~/openstack/bin/activate
source ~/Downloads/oliverdomain_oadmin2.sh
```

## Launch instances {#launch-instances}

Then I created 2 cirros instances (used "cirros" instead of "ubuntu" since we did not have a ubuntu image by default and seemingly the instances do not need to have certain capabilities.)

``` bash
openstack --insecure server create --flavor oliver-flavor --image cirros --network olivernetwork --key-name mykeypair --min 2 --max 2 oliverinstance
```

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image73.png)

(Can also see that the instances received IPs above aswell)

I also could have used the web gui by going to "Project" \> "Compute" \> "Instances" \> "Launch Instance" button then filling it out as follows:

-   Under "Details" - fill out instance name and count

-   Under "Source" - choose to create new volume and press UP besides cirros

-   Under "Flavor" - press UP besides oliver-flavor

## Associate floating IP to instance {#associate-floating-ip-to-instance}

I associated the floating IP to my "oliverinstance-1" I ran the following:

``` bash
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
openstack --insecure server add floating ip oliverinstance-1 $IP
```

![A black screen with white text Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image74.png)

Or I could have gone to the web gui and went to "Project" \> "Compute" \> "Instances" \> dropdown next to "Create Snapshot" on the "Actions" column for "oliverinstance-1" \> "Associate Floating IP" \> used the dropdown under "IP Address" to select an IP to associate.

## Allowing security group to access instance {#allowing-security-group-to-access-instance}

I added my security group "oliversecuritygroup" (which will allow ingress SSH) to my instance "oliverinstance-1" via the following:

``` bash
openstack --insecure server add security group oliverinstance-1 oliversecuritygroup
```

Or I could have gone to the web gui and went to "Project" \> "Compute" \> "Instances" \> dropdown next to "Create Snapshot" on the "Actions" column for "oliverinstance-1" \> "Edit Security Groups" \> pressed the `+` button next to "oliversecuritygroup" in "Security Groups" tab \> "Save".

## Accessing instance {#accessing-instance}

After adding my security group "oliversecuritygroup" to my instance "oliverinstance-1" with `openstack --insecure server add security group oliverinstance-1 oliversecuritygroup`, I set the permissions on mykepair.pem:

``` bash
chmod 0400 ~/mykeypair.pem
```

And could SSH into "oliverinstance-1":

``` bash
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image75.png)

## Deleting instances {#deleting-instances}

I deleted my "oliverinstance-2" by running the following:

``` bash
openstack --insecure server delete oliverinstance-2
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image76.png)

Or I could have gone in the web gui to "Project" \> "Compute" \> "Instances" \> dropdown next to "Create Snapshot" on the "Actions" column for "oliverinstance-2" \> "Delete Instance" \> pressed the button to confirm the deletion.

# Definitions {#definitions}

Below are copy pasted definitions of terms used for Microstack:

### Domain {#domain}

"Domains are high-level collections of projects, groups and users. They limit the visibility of those identities to other domains. As a result, domains serve as a basis for implementing multi-tenancy in OpenStack." - [Ubuntu](https://ubuntu.com/tutorials/use-the-concept-of-domains-roles-users-and-groups-to-manage-identities#2-manage-domains)

### Projects {#projects}

"Projects are an abstraction used by other OpenStack services to group and isolate various types of resources (instances, volumes, and so on). One domain can have multiple projects created inside." - [Ubuntu](https://ubuntu.com/tutorials/use-the-concept-of-domains-roles-users-and-groups-to-manage-identities#4-manage-projects)

# Troubleshooting {#troubleshooting}

### Microstack Domain Fix {#microstack-domain-fix}

I added the following to "/var/snap/microstack/common/etc/horizon/local_settings.d/\_05_snap_tweaks.py":

```         
# Setup multidomain support
OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True
OPENSTACK_KEYSTONE_DEFAULT_DOMAIN = "Default"
```

Additions added to \_05_snap_tweaks.py:

![A computer screen shot of white text Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image26.png)

Or I could have added just the multidomain support to a new file under "/var/snap/microstack/common/etc/horizon/local_settings.d/\_10_enable_multidomain_support.py":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image77.png)

Then I ran:

```         
sudo snap restart microstack.horizon-uwsgi
```

Source: <https://discourse.charmhub.io/t/openstack-microstack-how-to-enable-multidomain-support-for-horizon/4416>

### Microstack openrc fix for terminal {#microstack-openrc-fix-for-terminal}

Turns out that "microstack.openstack" overrides any environment variables you want to set (following is a snippet from a "microstack.openstack -vvv server list" command showing that openstack is still using username and domain variables that does not match up with:)

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image78.png)

The oadmin2 rc file I sourced for reference (did cut out a line from the screenshot as it was added by me and did not make any differences):

![A computer screen with white text Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image79.png)

To get around this you can override the defaults in the cli like the following:

```         
microstack.openstack --os-username "oadmin2" \
--os-project-name "oliverproject" \
--os-project-domain-name "oliverdomain" \
--os-user-domain-name "oliverdomain" \
--os-password "<oadmin2_password>" server list
```

Substituting values for whatever project, domain, or user you are trying to authenticate as.

But a better way is to use [[https://github.com/openstack/python-openstackclient]{.underline}](https://github.com/openstack/python-openstackclient). I set this up by first installing needed Python libraries:

```         
sudo apt install python3-pip python3.10-venv -y
```

Then I setup my environment, sourced it, and installed python-openstack:

```         
python3 -m venv openstack
source openstack/bin/activate
pip install python-openstackclient
```

Then I could source any .sh file! (below shows comparison after setting up a keypair for oadmin2!):

![A screenshot of a computer Description automatically generated](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SYS-350/sys350-m9/media/image80.png)}

Sources:

-   <https://discourse.charmhub.io/t/microstack-command-line-api-not-working/3003>
-   <https://docs.openstack.org/newton/user-guide/common/cli-set-environment-variables-using-openstack-rc.html>
