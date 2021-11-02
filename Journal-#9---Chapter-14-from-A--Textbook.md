# Networking Overview
- Network
  - Two or more devices that have the capability to communicate with one another and share resources
  - Can be divided into major categories based on the size and type of network
# Network Topologies
- Physical Network Topology
  - How the network is wired
- Ethernet Star Topology
  - Each network device connects to a hub or a switch
  - Hub is not as intelligent as a switch
  - In star topology, each device has a cable that connects between the device and the hub/switch
    - If one fails all fail
# The OSI Model (Open Systems Interconnect)
- Is a standard for information transfer across the network
- Sets a number of guidelines
- Divides networking into different layers so that it is easier to understand
- Layers are (starting top-down):
  - Application
  - Presentation
  - Session
  - Transport
  - Network
  - Data Link
  - Physical
- Each layer uses the layer below it and adds information to the data being sent
- Each layer performs a unique function
# The TCP/IP Model
- Network Protocol
  - Data communication language
- TCP/IP
  - Protocol Suite used today
  - Most common
# Network Addressing
- Usually have a MAC and IP address
- MAC Address
  - 48-bit unique number burned into a chip and is unique to each computer
  - Has no scheme, the first 24 bits represent the manufacturer
- IP Address
  - IPv4
    - Most common IP USD on LANs
    - 32 bit
  - IPv6
    - 128 bits in hex
  - Computers now have both kinds of IP addresses
  - Private IP Address
    - Not allowed to be transmitted across the Internet
  - Public
    - Seen on the internet 
# IP Addressing
- Network Number
  - Portion of an IP address that represents which network the computer is on
  - All computers on the same network have the same network number
- Host Address
  - Represents the specific Computer on the network
- Broadcast Address
  - IP address used to communicate with all devices on a particular network
- Subnet Mask
  - Number that a computer uses to determine which part of the IP address represents the network and which portion represents the host
# Network Troubleshooting
- If one computer cannont communicate on a network, it is handled differently than if multiple could not
- Ping
  - Used to check connectivity
- IPconfig
  - Shows current IP configuration
- Tracert
  - Display the path a packet takes through the network
- Nslookup
  - Helps with DNS server troubleshooting
  - Shows domain names and their associated IP addresses
- Net
  - Used to manage everything on a network from a command prompt
- Detdom
  - Used in a domain environment
# Guiding Questions
- How would you classify Champlain's Network?
  - If I had to guess I would classify Champlain's Network as a LAN. A LAN is defined as a group of devices that share resources in a single are such as a room, home, or building. I believe this describes Champlain's set up very accurately. In each building devices are able to share network resources either wired or wirelessly. The example given backs this claim up, giving the example of a networked classroom.
- Suppose a colleague came to you and said that they could not connect to a website. How might you use some or all of the network tools from this chapter to diagnose the problem?
  - The first thing I would do in this scenario would be to simply ping the website in the command prompt to determine whether or not a connection is being made. If there is a connection being made, I would try the tracert command, and possibly try to determine where the connection is hung up, to see if it is something if I could solve.
- Suppose Champlain College was given a Class A network ID for its network. Give one reason why this would be a good thing, and one reason why this might be a bad thing.
  - One reason Champlain having a Class A network ID would be a good thing is that there would be 16,777,216 addresses available to assign to computers, meaning that it would be able to handle the amount of devices required for the network. This might be a bad thing however for the person who manages the network, as depending on the previous class type, the network manager might have to configure the network accordingly (?).