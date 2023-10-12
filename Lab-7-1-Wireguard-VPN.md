This page journals content related to SEC-440 lab 7. Used my [AWS reference](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/wiki/AWS-reference) during the lab.

Table of contents:

-   [Setting up AWS Ubuntu instance](#setting-up-aws-ubuntu-instance)

-   [Initial Wireguard setup](#initial-wireguard-setup)

    -   [Connectivity test 1](#connectivity-test-1)

    -   [Web Server test](#web-server-test)

        -   [Connectivity Test 2](#connectivity-test-2)

-   [AWS forwarding into LAN](#aws-forwarding-into-lan)

    -   [Connectivity test 3](#connectivity-test-3)

# Setting up AWS Ubuntu instance 

First I booted up AWS through the learner lab.

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image2.png)

Went to EC2:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image1.png)

Went to instances:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image21.png)

Pressed Launch instances \> Created a instance with the following configuration:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image14.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image10.png)

(**NOTE:** Created a new key, first picture below shows the button to make a new key and the second shows the settings)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image11.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image13.png)

(**NOTE:** Created a new security group - used the upper right hand corners "Edit" button not seen in the below screenshot BUT was needed to add the rule for 51900)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image17.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image12.png)

(**NOTE:** Nothing was changed about the storage or advanced details!)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image9.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image20.png)

Pressed "Launch instance":

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image5.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image6.png)

(**NOTE:** Would later need to add ICMP inbound rule by going to the security group I made (sidebar \> "Security Groups" \> "aws-wireguardlab-ubuntu-security" \> edit inbound rules \> "Add rule" and added the following rule then saved the rule with "Save rules":)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image3.png)

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image7.png)

Completed security group:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image23.png)

Then on xubuntulan I sent over my key, afterwards I found the key and set my correct permissions as well as SSHing into my aws instance:

``` bash
chmod 400 aws-wireguardlab-ubuntu.pem
ssh -i aws-wireguardlab-ubuntu.pem ubuntu@ec2-54-242-212-179.compute-1.amazonaws.com
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image19.png)

# Initial Wireguard setup 

I installed wireguard on both my aws instance and xubuntulan with:

``` bash
sudo apt-get update -y
sudo apt-get install wireguard -y
```

On xubuntulan I used the following to setup my keys (RUN AS ROOT):

``` bash
wg genkey | tee /etc/wireguard/server_private_key | wg pubkey > /etc/wireguard/server_public_key
```

Then on the aws instance I setup my keys (RUN AS ROOT):

``` bash
wg genkey | tee /etc/wireguard/aws_private_key | wg pubkey > /etc/wireguard/aws_public_key
```

After that I made the following configuration for xubuntulan in `/etc/wireguard/wg0.conf`:

```         
[Interface]
Address = 10.0.101.2/24
SaveConfig = true
ListenPort = 51900
PrivateKey = {CONTENTS OF '/etc/wireguard/server_private_key'}

[Peer]
PublicKey = {CONTENTS OF '/etc/wireguard/aws_public_key'}
AllowedIPs = 10.0.101.1/32
Endpoint = 54.242.212.179:51900
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image22.png)

Then I made the following wireguard configuration for my aws instance in `/etc/wireguard/wg0.conf`:

```         
[Interface]
PrivateKey = {CONTENTS OF '/etc/wireguard/aws_private_key'}
Address = 10.0.101.1/24
ListenPort = 51900

[Peer]
PublicKey ={CONTENTS OF '/etc/wireguard/server_public_key'}
AllowedIPs = 10.0.101.2/32
Endpoint = 10.0.5.6:51900
PersistentKeepalive = 25
```

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image15.png)

(**NOTE:** Recommended to do a `wg-quick down wg0` before changing configurations after initial setup!)

### Connectivity test 1 

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image8.png)

## Web Server test 

Then I installed apache2 and configured a index.html page on aws instance AS ROOT:

``` bash
sudo apt install apache2 -y
echo "oliver mustoe | SEC-440 Wireguard Lab" > /var/www/html/index.html
```

After I updated my `/etc/apache2/ports.conf` to use port 8080 instead of 80 on aws instance:

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image4.png)

Finally on aws instance started apache2:

``` bash
sudo systemctl restart apache2
```

### Connectivity Test 2 

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image16.png)

# AWS forwarding into LAN 

I updated the aws instance's `/etc/wireguard/wg0.conf` with the following:

```         
[Interface]
PrivateKey = {CONTENTS OF '/etc/wireguard/aws_private_key'}
Address = 10.0.101.1/24
ListenPort = 51900
PreUp = sysctl -w net.ipv4.ip_forward=1
PreUp = sysctl -p
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE 

[Peer]
PublicKey = {CONTENTS OF '/etc/wireguard/server_public_key'}
AllowedIPs = 10.0.101.2/32,10.0.6.0/24
Endpoint = 10.0.5.6:51900
PersistentKeepalive = 25
```

(**NOTE:** Did run `sysctl -p` separately once but I did not run it on xubuntulan)

As well updated xubuntulan's `/etc/wireguard/wg0.conf` with the following:

```         
[Interface]
Address = 10.0.101.2/24
SaveConfig = true
PreUp = sysctl -w net.ipv4.ip_forward=1
PreUp = sysctl -p
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE
ListenPort = 51900
PrivateKey = {CONTENTS OF '/etc/wireguard/server_private_key'}

[Peer]
PublicKey = {CONTENTS OF '/etc/wireguard/aws_public_key'}
AllowedIPs = 10.0.101.1/32
Endpoint = 54.242.212.179:51900
```

And after I restarted wireguard on both I could curl the 10.0.6.0/24 subnet from my AWS box!

### Connectivity test 3 

![](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-440/lab7/media/image18.png)

**NOTE:** As a security measure all keys were changed at the end of the lab BUT all of the connectivity tests were ensured to be working!
