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


[**Project Diagram**](https://www.plantuml.com/plantuml/uml/pLLTJzmu57tFhx261q0Y7yumm4nNgz8o7R4QIZLyZBGVgfpu9kF5iREEGq3YnwyTaoOKYlgmqlAM-1oVd7DpVVs-qaJfkk2UPfe3EkVi5XHQoLepaICYA3ev-nqTgtJ3DAIwLe1y7rtCF_hZIOIy3H1g-5Sb9Hee6eVnGHYFFMyRKRXbALIX0Dr8TLDvocmd8kU0Hh-m8fzjj2whMHWgqWGvqviwgIjGgHGQX0vIMOGh2GMeiEH4M8k-p38Z6SRJIOgpmuHEyMGA4qeEiWXF3sA8wC5aiayYV9HGCev2nuyZl1-UFBfH9XYee1JvhukrZM5I-17-KsmlJ826t6-F4AdGOkrv_zHG6w_VEFxw-3F2KH05-328mdY_PTh5hPA9ctUS2PWfeEr3a4XEtscuqxE4a_IcKpjVdbxFLxwjAJwC0tmGJ28hDct5xF9MRdOwCVi4GicVabnQTquIEqrdSDaQ91no1I2Si7ly2T6pnTbbfnf7hUfHgze2Mth3Ait1YHP0MLsKjIevlAgzFbtD5rV7gnE4frRvA1ZONI_GrgcWZ8WLK2VyYIdue5XwyxAgz_zsrWKeSsAgi662ogRwMjbtrs6Ng-Fh-TAKKRQdoZJPkYMvhadadMishSWjS51lxeJCJnRp2FVkh-_FBv33mumfQ0ZdBWBG72By7_w9WbGQr4jrTlNzceC0qnEjpz-kphxqBfTCr7VeRzEAo76THRlWlRaIVrgtP-pLucPDaHVwpNQvzH_5ptlyOb1y6o2AFNilV9H2c2HCYiep8zZ_Oqi1_SktHsA6Ha4yyZpNJHPg1vK1buyWsW6zYNT7Gqet90tDpC-UXWtDCnk7EgwKbZDkEP7bk4LB6uummxR9dkhPbHU8BfwbOcm4ZOtldTdki_Y-WKtIFhOBqcwD9vsdfvHkFhHM9bPWOS5lO_5xokWPeVy-7hcBtZlzWYwFFopdtWEwkAyq5EW1cRK7yzw9FVvI0tItNZmnOxhbF0ncTsmNTngc8A-9ehijmULwb7Ze1B1JS36TK7yD6fsfg_HJ23lCROiTPlFq_dgDVQFnp21-oM3M-FQt6Lx_bN5lpcdqLvzrS3Hqv_vvxs50nTXm3Ga4HQxQfkzNa842aK9bNhgpsntDzhXIABcyBq1edpAIArByY9bABjMFm4fJpf81weR3AnF1sliiDLI89BBMA9Eg85epaSyC8d8cxX0pe41mHugI0v8PQY1vdAy3_XxYCezmoqP22j-aA3Si9HnnEvRjfOTsIYKJal1xL5KRn0JISdVFrTFj770Runtr8dR2cHqQL4PIs7DTrcvoaxCpwBq7GKt0Vm40)

![image](https://user-images.githubusercontent.com/71083461/227805906-112401be-b3c6-462d-875e-cd910d27b3d3.png)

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



### **fw-mgmt:**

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