# I/O Control Methods
- Cannot connect IO devices directly to the system bus
- Instead use dedicated modules that serve as interfaces between the CPU and its peripherals
- Methods include:
   - Programmed IO
      - Simplest way for a CPU to communicate with an IO device
      - Programmatic control over the behavior of each device
      - Best suited for special-purpose systems like automated teller machines and embedded systems that control or monitor environmental events
   - Interrupt-driven IO
      - More common and efficient
   - Memory-mapped IO
      - IO devices and main memory share the same address space
      - Each IO device has its own reserved block of memory
   - Direct memory access
      - CPU offloads execution of tedious IO instructions
   - Channel-attached IO
      - Intelligent type of DMA interface
      - Common on file servers and storage networks
      - One or more IO processors control various IO pathways called channel paths
# Difference between Serial and Parallel Transmission
- Serial Transmission
  - Data-bit flows from one computer to another computer in bi-direction
  - One bit flows at one clock pulse
  - 8 bits are transferred at a time having a start and stop bit
- Parallel Transmission
  - Many bits flow together simultaneously from one computer to another computer
  - Is faster than serial transmission in transmitting bits
  - Is used for short distances
# Character I/O Versus Block I/O
- Scan Code
- Keyboards can only have on keyboard stroke be processed at a time
  - Best handled by interrupt-drive IO processing
- Magnetic disks/tapes store data in blocks
  - Makes sense to manage their IO in block units
- More powerful systems process larger blocks more efficiently than small blocks
# Guiding Questions
- Pick an I/O device. Describe what I/O control method would be best for the device, and whether it should use character or block I/O
  - 
- Based on the “Difference between Serial and Parallel Transmission” table in the web link, give an example of an I/O scenario where serial transmission would be better than parallel transmission. Justify your answer.
  - Ethernet is a good example of an I/O scenario where serial transmission would be better than parallel transmission. Given that Parallel transmission is better suited for shorter distances, it seems obvious that serial transmission would be superior in this case given that ethernet cables can be hundreds of feet long.
