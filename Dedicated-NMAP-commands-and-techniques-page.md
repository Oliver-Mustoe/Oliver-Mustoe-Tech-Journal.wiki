Below is a collected page of nmap commands, flags, and techniques:

### Flags
* -p {port} - Specific port for nmap to scan, can run on a range, for example 1-6000, with "-p 1-6000"
* -Pn - Tells nmap to skip ping test and scan every target host provided
* -sn - Tells nmap to not scan ports after host discovery, default host discover "consists of an ICMP echo request, TCP SYN to port 443, TCP ACK to port 80" [nmap.org](https://nmap.org/book/man-host-discovery.html)
* -n - Tells nmap not to do reverse DNS resolution
* -sV - Tells nmap to do service/version detection
* -A - Tells nmap to do OS detection, version detection, script tracing, and traceroute 

### One-liners
* ```sudo nmap -n -sn 10.0.5.2-50 | awk '/Nmap scan report for/ {print $5}' >> sweep.txt```
* * Runs nmap for host discovery on a range (10.0.5.2-50 is an example), uses awk to find specific lines that appear when nmap finds results, deliminates on whitespace and prints IP, appends to file (sweep.txt is an example.)
* ```sudo nmap 10.0.17.135 -p 3389```
* * Runs nmap to scan a specific port (in this case the port for RDP) (IP and port can be changed)
* ```sudo nmap 10.0.17.135 -p 1-6000 -sV```
* * Runs nmap to scan a range of ports (IP and port can be changed), then performs version control on those ports (could be swapped for "-A" for more verbose output, happens AFTER ports have been found. According to nmap.org's page on "Service and Version Detection": "After TCP and/or UDP ports are discovered using one of the other scan methods, version detection interrogates those ports to determine more about what is actually running.")
### SOURCES:
* https://nmap.org/book/port-scanning-options.html
* https://nmap.org/book/man-host-discovery.html
* https://linux.die.net/man/1/nmap
* https://nmap.org/book/man-version-detection.html
* https://www.cisecurity.org/insights/white-papers/security-primer-remote-desktop-protocol#:~:text=Remote%20Desktop%20Protocol%20(RDP)%20is,typically%20over%20TCP%20port%203389.