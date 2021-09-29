# Storage Devices Overview
- Optical Media
- Flash Media
- Magnetic Media
# Hard Drive Overview
- Store more data than flash drives
- Come in different form factors
- Can be placed in an external enclosure
# Solid State Drive Overview
- Use DRAM or nonvolatile flash memory
- Eliminate the use of moving parts
- Data is written differently than as is with a HDD
- Write Amplification
  - The minimum amount of memory storage space affected by a write request
- Wear Leveling
  - Technique used to erase and write data using all of the memory blocks instead of the same memory blocks repeatedly
- NAND Flash Memory
  - Retains data even when the device is powered off
- SLCs
  - Store 1 bit in each more cell and last longer - more expensive
- MLCs
  - Store more than 1 bit in each cell and are cheaper - slower transfer speeds
- Hybrid SSD
  - Uses both mechanical and flash technology
# Hard Drive Interfaces Overview
- Hard drive system must have a set of rules to operate
- IDE
  - Common in home/office computers
- EIDE
  - Common in network servers
  - Both started out as parallel architectures
# Hard Drive Preparation Overview
- Cluster
  - The smallest amount of space reserved for one file and is made up of a specific number of sectors
# Fault Tolerance
- Drive Array
  - Using two or more hard drives configured for speed, redundancy, or both
- Fault tolerance
  - Ability to continue functioning after a hardware or software failure
- RAID
  - Redundant array of independent disks
  - Comes in many different levels
  - RAID drives are usually able to be hot swapped
# Disk Structure
- Each platter is divided into tracks and each track has several sectors
- Each plater has two surfaces
- A cylinder is the set of tracks which are at the same track position on all disk surfaces
# Calculating Access Time
- Seek Time
  - Time taken to move the read/write head to required track/cylinder
- Transfer Time
  - Time taken to perform the data transfer between disk and main memory
# Disk Space Management
- Free Space List
  - The disk manager needs to keep track of the disk space that is occupied or freed. There are three ways to do this:
    - Bit Map/Bit Vector
    - Linked List
    - Free Sequence List
# Guiding Questions
- Have you ever used cloud storage in the past? Do you prefer local or cloud storage of your data?
  - I have used cloud storage a number of times time in the past for a number of my devices. About a year ago when I built my newest PC I had a ton of files that I needed to transfer from my laptop to the new PC, and had no easy physical way of doing so. I decided to buy a Microsoft OneDrive subscription to backup my laptops data onto the cloud so I could copy said files onto my new computer. While this was very convenient, I wasn’t a fan of the subscription price, and cancelled my subscription soon after. I have also backed up my iPhone to iCloud in the past. However, unless it is a specific case like mass file transfer, I prefer local storage at the moment. The cost of cloud storage is too much for me, and I haven’t found a company that I really trust with my data yet. I have more piece of mind when my iPhone is backed up on my computer itself, as opposed to the cloud, as I know the file on my computer isn’t going anywhere. For some reason I don’t have that same confidence with cloud storage.
- Do you think adding more platters to a hard drive increases or decreases its mean time between failures?
  - I would have to imagine adding more platters to a hard drive would decrease its mean time between failures. Logically it would make sense that the more moving parts in a HDD there are, the more chances are that hardware failure would occur. This would mean the mean time between failures would decrease as more failures would occur, or be more likely to occur.
