This document is a guide to fully installing/setting up Wireguard to allow a remote client (traveler) to RDP into a windows server (mgmt02.)

**Table of contents:**
1. [MGMT02 setup commands](#mgmt02-setup-commands)
2. [Firewall setup commands](#firewall-setup-commands)
   1. [edg01](#edge01)
   2. [fw-mgmt](#fw-mgmt)
3. [Jump setup](#jump-setup)
   1. [Automatic](#automatic)
   2. [Manual](#manual)
4. [Traveler setup](#traveler-setup)
5. [Pros vs Cons of Wireguard](#pros-vs-cons-of-wireguard)
6. [Sources](#sources)  


[**Project Diagram**](https://www.plantuml.com/plantuml/uml/pLLTJzmu57tFhx261q0Y7yumm4nNgz8o7R4QIZLyZBGVgfpu9kF5iREEGq3YnwyTaoOKYlgmqlAM-1oVd7DpVVs-qaJfkk2UPfe3EkVi5XHQoLepaICYA3ev-nqTgtJ3DAIwLe1y7rtCF\_hZIOIy3H1g-5Sb9Hee6eTn5CPZpzj656vP2bKeG3TItLIUCjk9o3cWqI-io6SRhSjg5eQAD47EzAPEwWfKAeK6eODK5k5AGW4gB3aHrg8liyn8Xl5qakBiCA5JF9d2X9A3BCBJWnWYUZ2Px9C87oMKZAFGyUC8xuSdZswK2GOgA4N-ws9jOvWKVeJ\_5DiB4w0XzziZH2gqM7lUFpNKnkitZhy-\_enm54G1FWnColsMQHUtIYPktd4cOAQ0jWz18Zbzf-5Epn9EqfjExNnvUZrV-RQc-30Ey44mYQpOj1MporkvsUd4x1C89NzAScdTEKdiD9t1PMkGSCWLW732xl4dHCyMPvUTQXorgaUjQWjiwGshD0SdMW1bTL7MgkJmglRwT3LVN1slJX2UMkMZO61tlK1Rfu8o8bP0dV0dfk23OkdDowhU\_zjP5w3CYQd2XWagc-fhPTzTXrskZg\_dIrD6sPugqsJhbkIw9f5thjcq8hV0GRsv4p8\_MSmZtBk\_lZ-\_G0uFCwQW8Pox241pYF1\_-2SAKcbGBzNPrVTh3W8KIrkVlrsTVUbTBfcexz3VfXMHupgBTi5xSoN-j6xFsAl5pPeYB\_IRxNBhFugVz\_Z5eFWsG1HxzbxuA8KmIPWKbMT6iF\_7bWBwbs-Fn0oDWdZaUQwRBDGEAWCk7q6q0teJxuw6b6v86fgPdpqD6vfdDWvrN2ajPzno8ijnYvOs7666RPCzrRChBn1TF4l5s0WQ6zyxizrdyNq3cwHzR1UatHfFEazFATryQArChC32Wj\_6ulUKqJD2\_tqySXUzT\_e5NHv\_MCwz1tHnNsaeq0CoQm\_clHDx\_AK6w6wzU6B6TCjv6Cpks2xkD4n1NXD5Trk2o\_KeyT09OAVWOZgX\_XeqEbDNwQSGTfZR5ZlCvkdzzHhxHkEPGVoImQpnxMyplFuhuzwSq-YlFklWQEZE\_VFUmu2AiU4Q4WYANBLDtwyW0mKYXSgyT6UtEvhjSQLGSdbVWD0-PIHNfFWHCvLSgX-1bQQS9GFK3OTN9eArzrbgg119PArH9bL1j6OYdnb4v4pS8MP0WU2E52K793FKGF8uNmVyFSHb7k6MZOGKlabHRbXAEE9sBDjB3-sKIYOauVUegZQ82QJbxfwhfzivu3R6E-f5x8GpEpIeZAImvxgitUGcPsVGUm-2ce3\_0W00)**:**

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-350/PROJ_2/.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

****

## MGMT02 setup commands

First, on mgmt02, enable RDP on Windows with the following commands in an administrative Powershell session:

```powershell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

![pasted image 0 (1)](https://user-images.githubusercontent.com/71083461/227804219-de0bdf43-064b-48a3-a2a9-56e920fcef07.png)



## Firewall setup commands

Then run the following commands on each of the prescribed firewalls (recommended to copy and past over SSH, fully built Firewall configs [here](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/tech_journal_backups/SEC-350/Vyos_configs/3-26-23.md)):

### **edge01:**

<pre><code>configure
# Configure the DMZ-to-LAN firewall to allow jump's IP to make requests to mgmt02 at the RDP port
set firewall name DMZ-to-LAN rule 20 action 'accept'
set firewall name DMZ-to-LAN rule 20 description 'Jump RDP to mgmt02'
set firewall name DMZ-to-LAN rule 20 destination address '172.16.200.11'
set firewall name DMZ-to-LAN rule 20 destination port '3389'
set firewall name DMZ-to-LAN rule 20 protocol 'tcp'
set firewall name DMZ-to-LAN rule 20 source address '172.16.50.4'
# Configure the WAN-to-DMZ firewall to allow any IP to access jump's IP on the Wireguard port
set firewall name WAN-to-DMZ rule 30 action 'accept'
set firewall name WAN-to-DMZ rule 30 description 'Allow Wireguard from WAN to JUMP'
set firewall name WAN-to-DMZ rule 30 destination address '172.16.50.4'
set firewall name WAN-to-DMZ rule 30 destination port '51820'
set firewall name WAN-to-DMZ rule 30 protocol 'udp'
# Configure port forwarding for the jump IP on the Wireguard port
set nat destination rule 30 destination port 51820
set nat destination rule 30 inbound-interface eth0
set nat destination rule 30 protocol udp
set nat destination rule 30 translation address 172.16.50.4
set nat destination rule 30 translation port 51820
set nat destination rule 30 description VPN->Jump
<strong># Open the firewall to jump to access everything to download Wireguard, delete after Wireguard install
</strong>set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4
# Delete after with 'delete firewall name DMZ-to-WAN rule 999'
commit
save
</code></pre>



### **Fw-mgmt:**

```
configure
# Configure the LAN-to-MGMT firewall to allow jump's IP to make requests to mgmt02 at the RDP port
set firewall name LAN-to-MGMT rule 40 action 'accept'
set firewall name LAN-to-MGMT rule 40 description 'LAN RDP to mgmt02'
set firewall name LAN-to-MGMT rule 40 destination address '172.16.200.11'
set firewall name LAN-to-MGMT rule 40 destination port '3389'
set firewall name LAN-to-MGMT rule 40 protocol 'tcp'
set firewall name LAN-to-MGMT rule 40 source address '172.16.50.4'
commit
save
```



## **Jump setup**

Jump can be configured in one of 2 ways

### Automatic:

In this method:

1. Download the [wireguard-setup.sh](https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-350/PROJ\_2/wireguard-setup.sh) script:

```bash
wget https://raw.githubusercontent.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/main/SEC-350/PROJ_2/wireguard-setup.sh
```

2. Then from the directory you downloaded the script to, make the script executable with:

```bash
chmod +x wireguard-setup.sh
```

3. Run the script with a sudo user `./wireguard-setup.sh`
   1. REMEBER TO DELETE THE RULE rule 999 [(SEE ABOVE)](project-2-wireguard-setup.md#edge01)
4. After the script has run, you should be met with a success message:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-350/PROJ_2/.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

### Manual:

First, update jump and download Wireguard:

```bash
sudo apt update
sudo apt install wireguard -y
```

(REMEBER TO DELETE THE RULE rule 999 [(SEE ABOVE)](project-2-wireguard-setup.md#edge01))

Commands from here **ARE** run as root (`sudo -i`).



Then generate the private and public keys for the server:

```bash
wg genkey | tee /etc/wireguard/server_private_key | wg pubkey > /etc/wireguard/server_public_key
```

And generate the private and public keys for the client:

```bash
wg genkey | tee /etc/wireguard/client_private_key | wg pubkey > /etc/wireguard/client_public_key
```



After that, create the following server Wireguard configuration in `/etc/wireguard/wg0.conf`:

```
[Interface]
PrivateKey = {INSERT THE CONTENTS OF '/etc/wireguard/server_private_key'}
Address = 192.168.0.1/24
ListenPort = 51820
SaveConfig = true
PreUp = sysctl -w net.ipv4.ip_forward=1
PreUp = iptables -t nat -A PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
PostDown = iptables -t nat -D PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
PreUp = iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE

[Peer]
PublicKey = {INSERT THE CONTENTS OF '/etc/wireguard/client_public_key'}
AllowedIPs = 192.168.0.2/32
```

^ Note for above: `ens160` is the interface for the 172.16.50.4/29 address and is the IP/Interface that the packets will be masquerading as when accessing mgmt02



Then create the following client Wireguard configuration in `/etc/wireguard/client.conf`:

```
[Interface]
PrivateKey = {INSERT THE CONTENTS OF '/etc/wireguard/client_private_key'}
Address = 192.168.0.2/24
ListenPort = 51820

[Peer]
PublicKey = {INSERT THE CONTENTS OF '/etc/wireguard/server_public_key'}
AllowedIPs = 192.168.0.1/32
Endpoint = 10.0.17.125:51820
PersistentKeepalive = 25
```



Commands from here are **NOT** run as root!

After the configurations are made, you can enable the Wireguard interface on the server with the following command:

```bash
sudo wg-quick up wg0
```

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-350/PROJ_2/.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>



## Traveler setup

**NOTE: Screenshots from this install are from doing a AUTOMATIC installation of Wireguard, should have NO difference when done manually!**

The client.conf file must now be transfered from jump to traveler. From an SSH session, I copied the contents of client.conf from jump and pasted it into a local file on my system of the same name > Emailed the file to myself > Accessed it on traveler:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-350/PROJ_2/.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>



Then install Wireguard with the following command

```powershell
(New-Object Net.WebClient).DownloadFile("https://download.wireguard.com/windows-client/wireguard-installer.exe", "$env:temp\wireguard-installer.exe") | Start-Process "$env:temp\wireguard-installer.exe"
```

Afterwards you can access the Wireguard GUI (search for "Wireguard" in the search bar):

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-350/PROJ_2/.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>



From the Wireguard GUI click "Add Tunnel" > Select the client.conf file > Open > Then activate the interface:

Selecting the tunnel:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-350/PROJ_2/.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>



Activated tunnel:

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-350/PROJ_2/.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

Then you can open an RDP session to 172.16.200.11 by setting the RDP client to the IP 192.168.0.1 (shown below is a RDP session into mgmt02 and pinging 192.168.0.1 to show successful VPN connectivity):

<figure><img src="https://github.com/Oliver-Mustoe/Oliver-Mustoe-Tech-Journal/blob/main/SEC-350/PROJ_2/.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

## Pros vs Cons of Wireguard:

| Pros                                                                         | Cons                                                                       |
| ---------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Simple to install                                                            | No great way to transfer a config                                          |
| Easy/quick setup for basic usage                                             | Advanced configuration relies upon knowledge of outside systems (iptables) |
| Easy to automate                                                             |                                                                            |
| Expandable (easily could add more addresses to compensate for more services) |                                                                            |



## Sources:

* https://www.ckn.io/blog/2017/11/14/wireguard-vpn-typical-setup/
* https://www.baeldung.com/linux/cat-writing-file
* https://serverfault.com/questions/586486/how-to-do-the-port-forwarding-from-one-ip-to-another-ip-in-same-network
* https://www.procustodibus.com/blog/2022/09/wireguard-port-forward-from-internet/
* https://git.denkn.at/deac/osd-contiki/commit/8bfb8562202082b1acbf9684a7eb6ddeca20ffea
* https://www.procustodibus.com/blog/2021/04/wireguard-point-to-site-port-forwarding/
* https://docs.vyos.io/en/equuleus/configuration/interfaces/wireguard.html#firewall-exceptions
* https://stackoverflow.com/questions/65444747/what-is-the-difference-between-endpoint-and-allowedips-fields-in-wireguard-confi
* https://www.procustodibus.com/blog/2021/01/wireguard-endpoints-and-ip-addresses/
* http://linux-ip.net/html/nat-dnat.html