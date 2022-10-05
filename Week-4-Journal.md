Storage Methods:

Contiguous Allocation: Determines what would be the files maximum size so that it can monitor that it does not go over this. The allocation table keeps track of its starting block??? And length.

Linked-List Allocation: each block has a pointer that points to the next block. For example (FAT).
A benefit is that files can be dynamic. This method is unreliable since if you are missing a file you could lose your file.

Segment-based Allocation: Uses a table to fit multiple regions with blocks. 
Provides flexibility which allows you to reduce disk seek time. On the other hand this fragments data. This makes RAM slower. 

Indexed Allocation: Uses an index to track blocks. User declares max size. Also uses pointers. Faster RAM apparently, but needs additional mechanisms 

Multilevel  Indexed Allocation: Linux uses this, It forms a sort of tree. Provides the maximum file size of all other methods. 

Inverted Allocation: Storage capacity is a concern. Hashes file content so they are easier to store. 

Secondary Storage: 

Main memory would be nice to keep all our memory in, but this is not possible because the space is too small and memory is lost when power is off. 

Disk Structure: 
-Divided into several tracks
-These have several sectors
-Each platter has two surfaces
-A cylinder 
-Number of bytes, tracks, and sectors vary.
-One must know drive #, Track, Surface, and Sector
-Sector is the smallest data section that can be read/written on

Disk Performance Parameters: 
OS is responsible for efficiency and fast access. Bandwidth is bytes transferred divided by total times between first request and completion of last.

Access= 
-Seek time
-Electronically switched to the correct surface
-Latency time
-No seek time needed for access to same cylinder 

Calculating Access Time: 
-Seek time 5-10ms
-Latency time 3ms
-Transfer time 

Disk Space Management: 

Allocating disk space with blocks will always lead to fragmentation. 
There is 2 concerns: Speed, and Efficiency within sorting disk space

Free Space List:

The list that is in charge of checking what is free and what is not.

This can be implemented with Bitmap or Bit vector 1 means occupied 0 is free. Linked list where a pointer would point to what is free and what is not. There is also a free sequence list where a pointer points at the first block and then a sequence is counted. This is efficient for contiguous allocation. 

Disk Space Allocation Methods:
Contiguous Allocation: 
What is considered:
-First fit - Allocate the first hole that fits the file
-Best fit - Allocate the smallest hole that fits the file
-Worst fit - Allocate the biggest hole available 

All of these methods can be fragmented.
However, chained Allocation is not like this. Access is hard though… you must start somewhere and follow a path. 

Indexed allocation Access is easy because you musn't follow a path. Also there is no external fragmentation. 

Disk Scheduling:
Algorithms exist to increase efficiency that being... 
(FCFS) - First come first service - Just what it sounds like
(SSTF) - Shortest seek time first - ???
SCAN Scheduling - Going back and forth continuously
(C-Scan) - Circular Scan - same as scan but skips requests on the way back
(C-Look) - Circular Look - Same as Scan but doesn't reach the end if it is updated after it sets off???

Storage Device Overview: 

They hold data. From flash drives to hard drives. Apart from this data can be in the cloud. 

Keep in mind the cloud is physical devices like servers in a remote location.
 
Hard Drive Overview: 

Can store up to Terabytes. Can be external or internal and come in different sizes. 

Special enclosures can be attached with hard drives within via. Usb and eSata 
eSata I have not heard of therefore I will include an image: 
 This is the cord the port is pretty much the opposite. 

Solid State Drive (SSD) Overview: 

Are devices that use DRAM or nonvolatile flash memory ( type of memory that doesn’t disappear when device is off. ) 

The SSD+ doesn’t have moving parts which could mess up memory. 
This makes them less prone to overheating. 

Just like with hard drives these could be installed internally or externally. 

When it comes to writing and erasing, overall performance is increased. 

SSD Manufacturers use software to track usage, a reserve of memory blocks, or both techniques to erase and write. 

It uses a NAND structure ( very complicated 3D grid ) where 1 indicates no data and 0 is yes data. This is nonvolatile as well. 

SSD uses 2 types of technology one being SLC - single-level memory and the other being MLC so multi-level memory. Both have their differences, for example SLC is more expensive. 

SSD is expensive compared to hard drives. 

Hybrid SSD also exist; these sometimes use the acronym SSHD. As the name suggests these have a bit of mechanical memory and flash memory as well. They are not combined; there is a controller in between that sends memory to where it sees fit.

Hard Drive Interfaces Overview:  

Interface is a set of rules that the hard drive uses to operate.
There is 2 main ones: 
IDE - integrated drive electronics - ATA EIDE - which is common in house and office computers.
SCSI - small computer system interface - which is common in network servers

Both of these started as parallel architectures meaning multiple bits can be sent over multiple paths.

PATA (IDE) only supports two devices  whereas SCSI supports more. 
They have to wait their turn to access the bus 

Serial transfer is point to point. One way to think of this is like the train station at Burlington… 1 track Whereas Freiburg would have around 8.  

Modern laptops are switching from SATA to something called M.2 which allows more versatility.

Hard Drive Preparation Overview:

First steps are high level formatting & partitioning the drive (easier to back up like this).

Partitioning ???

Formatting prepares our drives for a specific file system. 

Definitions -
Cluster: Smallest amount of space reserved for a single file which is made up of a certain number of sectors.
Sector: Small pieces that store 512 Bytes 
Cylinder: wall of the track essentially… Same tracks on all platters.???
Fault tolerance: The ability to continue operations after either software or hardware failure.
 
Guiding Questions: 

Have you used cloud storage in the past? Do you prefer local or cloud storage of your data? Explain your answer: 
	Certainly I actually would say that most of my storage is in the cloud. This is due to the use of A. school work, B. google in general, C. social media, and D. other general things or accounts that I have online. For example these journals that I write each week are using Google Documents which are stored on cloud storage. Yes then sometimes they are downloaded to allow ease of access when previewing offline and or sharing purposes. The cloud is very convenient because I do not have a lot of space on my devices and this is relatively usually up. There are times where servers can go down and while it can be annoying it’s understandable. I’ve heard that data could be lost in the cloud but that has never happened to me. I am someone who doesn't like to rely or even buy internet plans sometimes and I am very well adapted to this. I have what maps or music I enjoy downloaded to my device and could go for a while without the internet. That is of course if I did not have school at that moment. I like the best from both and consume them both.

Based on the storage management handout, do you think contiguous, chained, or indexed allocation is the best method for allocating hard drive space? 
	Indexed seems to be the best because it is faster in terms of RAM. It also gets rid of the possibility to lose files as in the chained or linked allocation method. Also unlike contiguous allocation there is more of a grid within indexed making more space available ???
	


