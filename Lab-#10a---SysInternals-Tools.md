# Process Explorer
1. Which process (other than System Idle) is using the most CPU? How 
much is it using?
- Other than System Idle Process Explorer is using the most CPU, going between 3.25 and 3.5
2. Which Process is using the most memory (Private Bytes and Working 
Set combined)? How much of each?
- The process using the most memory is server.exe, which uses 933,708K Private Bytes, and 426,460K Working Set. Combined this totals 1,360,169K
3. What are “Private Bytes” and “Working Set?”  How are those 
relevant to the question in this assignment?
- "Private Bytes is the current size, in bytes, of memory that [a] process has allocated that cannot be shared with other processes."
- "Working Set is the current size, in bytes, of the Working Set of [a] process. The Working Set is the set of memory pages touched recently by the threads in the process."
- (https://stackoverflow.com/questions/1984186/what-is-private-bytes-virtual-bytes-working-set)
4. What options does Process Explorer offer that Task Manager does 
not?
- Process Explorer (PE) offers many options that Task Manager (TM). In PE you are given a more detailed breakdown of memory, showing you the number of private bytes and working set, as opposed to lumping them together in one category. PE also gives a description of each program and a company name if possible. You are also able to Verify Image Signatures, Show the Process Tree, etc. in PE, along with all of the options that TM offers.
# Autoruns
3. Look through all of the entries that startup at Logon. Find three to do some research on. What information can you find out about those processes after performing an online search? (3 points)
- Google Chrome
  - A cross-platform internet browser by Google
- Eraser
  - An open-source secure file erasure tool
- iTunesHelper
  - iTunesHelper "is installed by the Apple iTunes music player, and is used to support the operation of iTunes"
- (https://en.wikipedia.org/wiki/Google_Chrome)
- (https://en.wikipedia.org/wiki/Eraser_(software))
- (https://www.neuber.com/taskmanager/process/ituneshelper.exe.html#:~:text=This%20"helper"%20application%20is%20installed,by%20preloading%20certain%20necessary%20files.)
5. Export the results of autoruns into a CSV file. Upload the CSV file as a separate file along with your submission of this document (1 point).
- I do not know how to do this.
6. Why is it important to save the data to a CSV file? (1 point)
- Most likely to have a record of programs that autorun on your computer, this would be especially important to have a record of especially if you were unaware of certain programs running on your computer.
# Disk Utilities
3. What information does this give you? How useful is this? Only handwritten submissions are required here. (1 point)
- I'm having trouble trying to figure out what information this command gives me. I believe each Phrase on the top correlates to the value below it, although this is hard to decode as they are unaligned. For example, DirectorySizeOnDisk is listed, I believe 32429942608 is the value associated with this.
5. Is this more useful? How would you use this tool to track down where your disk is filling up? (1 point)
- This command was not more useful. This time no corresponding numbers were given at all. Quite frankly I don't think this tool would be very useful for disk management as I understand it.