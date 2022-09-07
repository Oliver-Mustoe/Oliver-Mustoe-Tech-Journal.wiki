**NOTE: Information on this page is intended as notes and does contain text copy and pasted from readings/online sources. I do not claim to own this information, I have simply captured it for my studying needs.**   
**Below are notes taken during/after class 9/6/22:**   

### Filename: D2 -- 9/6/22
Vcenter02

Add passive recon notes additional

Active Recon

Scanning goals

Looking for specific systems and applications to target during Step 2 (Vuln scanning) of the Pen-Test Method

Find versions

Find live hosts on the network

-   ICMP (ping) and/or TCP/UDP network scans

Find open ports on live hosts

-   TCP/UDP host port scans

Gather information on IPS/IDS and Firewalls

-   Examining results and output from the scan tools

Run Nmap as sudo, scans in general

Ports and Protocols. Between the protocols User Datagram Protocol (UDP) and Transmission Control Protocol (TCP), there are 65,535 ports available for communication between devices.

Ports below 1024, need to be root to access that port, well known

Port 10000 = PHP myAdmin

Once identified networks during recon, enumerator live hosts is the next step

ICMP doesn't have a port, just types

-   ICMP - Internet Control Messaging Protocol

-   Layer 4 Protocol - carried over IP to layer 3

An ephemeral port is a communications endpoint of a transport layer protocol of the Internet protocol suite that is used for only a short period of time for the duration of a communication session.

Source port doesn't matter much, more destination port

Port 339 = Remote desktop

Ping Sweep

Scanning method using ICMP to look for live hosts across entire networks

-   Pros

-   Simple and can be an effective first pass to enumerate live hosts

-   Cons

-   Noisy and can be obvious to system defenders

-   Many Network Security Devices block ICMP

-   Not all systems respond to an echo

NMAP

-   Nmap is the "King of Scanners" according to Kali

-   Nmap can:

-   See computers active on target network

-   Listening ports

-   Etc.

NMAP has many options - Scanning options, timing, targets, formatting options

Nmap does discovery with

-   An ICMP echo request

-   A TCP SYN packet to port 443

-   A TCP ACK packet to port 80

-   And an ICMP timestamp request

Then performs a 1000 port scan (most popular)

Nmap options:

-   -sS = Syn Scan

-   -T3 = Normal timing

-   -p = allows to be able scan ranges

Two goals of recon stage

-   Find Live hosts

-   Figure what ports/services are running on those hosts

ARP Ping-host discover

-   On the local subnet - nmap will do arp pings

-   ARP converts IP addresses to MAC addresses with layer 2 broadcasts

-   So if system responds - IP is up

For efficiency - separate host discovery and port scans

Don't use t5

Identifying that is a port is open is useful - but understanding what service is running on that port is more beneficial

OS fingerprinting is not great in NMAP

Hugo cms

New England Air Systems LLC

For Variable in sequence 2:50 do echo 10.0.5.$variable done

Only have good pings come back