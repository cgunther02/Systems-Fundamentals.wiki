# Network Configuration
- Local Ethernet Parameter from ipconfig:
  - Unsure what this is asking for
- IPv4 Address (aka IP Address):
  - 172.16.0.28
- Subnet Mask:
  - 255.255.255.0
- Calculate Your Network Address (aka Subnet ID):
  - 172.16.0.1 - 172.16.0.254

- If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.1.32/27, what is the "Host Address Range" you are allowed to scan?
- Allowed Network Address Range:
  - 192.168.1.33 - 192.168.1.62
- If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.4.0/255.255.255.0, what is the "Host Address Range" you are allowed to scan?
- Allowed Network Address Range:
  - 192.168.4.1 - 192.168.4.254
# Host Discovery
## 1
- What is the nmap command displayed in the Command window? (1 point)
  - nmap -sn 192.168.4.1-254
- Look at the Nmap Options Summary Page. What does the option –sn specify? (1 point)
  - "Ping Scan - disable port scan"
- Synopsis
  - number of hosts scanned
    - 254
  - number that are up
    - 40
  - how long the scan took
    - 10.94 seconds
## 2
- What is the nmap command displayed in the Command window?
  - nmap -TF -F 192.168.4.1-254
- Look at the Nmap Options Summary Page. What do the options –T4 and -F specify?
  - "-F: Fast mode - Scan fewer ports than the default scan"
  - There is no option T4 listed on said page
- Synopsis
  - number of hosts scanned
     - 254
  - number up
     - 40
  - how long the scan took
     - 16.46 seconds
  - explain which are results different from the Ping scan. 
     - The ping scan only states whether or not a host is up, whereas his scan gives much more information on each host
  - Include a screenshot and annotate what is different.
     - ![](https://i.imgur.com/jOf6Vgj.jpg)
     - As shown in the boxes it is now listed whether or not certain ports are open or not
## 3
- What is the nmap command displayed in the Command window?
  - nmap 192.168.4.1-254
- Synopsis
  - number of hosts scanned
     - 254
  - number up
     - 40
  - how long the scan took
     - 39.98 seconds
  - Include a screenshot and annotate what is different
     - ![](https://i.imgur.com/BUKe9ij.png)
     -  I see no differences from quick scan other than the fact that this one took longer
# Service and OS Detection
The Intensive Scan Profile and Quick Scan Plus profile each do both Service and OS detection although in different ways. Choose each of these profiles and record the nmap commands. Use the Options Summary Page to compare the options used by each.
- Intense Scan
  - nmap -T4 -A -v 192.186.4.1-254
  -A
    - "Enable OS detection, version detection, script scanning, and traceroute"
  -v
    - "Increase verbosity level (use -vv or more for greater effect)"
- Quick Scan Plus
  - nmap -sV -T4 -O -F --version-light 192.168.4.1-254
  -sV
    - "Probe open ports to determine service/version info"
  -O
    - "Enable OS detection"
  -version-light
    - "Limit to most likely probes (intensity 2)"
## Questions
- Can you determine the IP Address of the Server used for logging in to 
the Cyber.local domain (which IP is responsible for you being able to 
login to the workstation in Skiff 100 - which is on the Cyber.local 
domain)? What information did you use to determine this information? 
  - The IP Address of the server to login to cyber.local is 192.168.4.6. I know this because it is the only host with cyber.local listed in the hosts menu of Zenmap.