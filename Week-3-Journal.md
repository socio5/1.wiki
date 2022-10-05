`Antonio Socinski - 9/14/22 - Sys140 

Memory Management handout:
Basic Memory management is what it sounds like it manages the memory within a computer. This being said it allocates memory into places where there is vacancy, and keeps track of it.

One of the methods of doing this is called partitioning. Where you basically split up the memory into sections which are called partitions. This can be especially useful for multitasking. 

Of course partitioning has subcategories fixed partitioning means…
The physical memory is split into parts which are each assigned a specific task.

And then there is variable partitioning. This allows you to resize the sections even after they were created.

Virtual memory, Is a very useful technique that overflows memory and combines the use of RAM and other memory devices to make it more efficient.

Paging divides memory into equal sizes which then can be fit into exact page frames.

Moving onto memory management requirements …

Relocation 
protection 
sharing 
contiguous organization 
non-contiguous organization

Segmentation protects your memory. ???

Process Management Handout:

An important thing to know is that a process means a program in execution. 
Process needs resources to run like memory or I/O devices.

There seems to be two types of processes one being user processes and the other one being operating system processes. 

OS is responsible for: 
-Creating and deleting processes 
-Suspension???
-Provision of mechanics for process sync and for deadlock handling???

This handout also has definitions to explain the concept of a process: 
“The “dispatchable” unit” is probably my favorite

The difference between a program and a process is that a program is a set of instructions and the process is the actual activity taking place.

In terms of an operating system the process management functions may include: 
-Creation of processes along with the termination.
-Controlling its progress
-Scheduling and dispatching
-Exceptional handling 
-Switching between them
-Synchronizing
-Communication within processes
-And management of them 

Processes have their states those of which include:
-Executing, meaning it's currently running 
-Waiting, meaning it's currently waiting
-Blocked, it’s waiting on an input or output specifically 
-Suspended, able to run but the operating system isn't letting it.
-Ready, ready to run but not running yet 

To implement such things there is something called a process control block or a switch frame. So what information is stored in this process control block well I'll tell you… 
-The state of it… if it's running already or halted so on…
-It's number or ID 
-A counter… preparing the next instruction.
-CPU registers which depends on the architecture of the microprocessor 
-Memory management information ???
-Input output status information this lists the devices that are binded with this process
-Scheduling information including priority and queues.
-And a general list of all the open files 

Notes from the A++ Textbook: 

Memory overview: Memory is needed for software 
There is two types of memory ROM and RAM
The most major difference is that RAM can be changed whereas ROM can't be changed.

RAM also has two subcategories being Dynamic RAM and Static RAM

Dynamic is called DRAM - Less expensive less fast 
-less fast because of refresh processes
-most of what motherboard memory is

Static is generally called SRAM - Expensive & fast
-small amount of motherboard memory usually
-aka cache memory

An important thing to note is that DRAM, SRAM and a hard drive must all work together to run an optimal system speed. 

Planning A Memory Installation - Memory Module Types:

There are many types of RAM the book lists: Synchronous RAM, double data rate RAM, DDR2, DDR3, DDR4, DDR4L, and Rambus RAM. Each one has different features and speeds.  

As noted before in this journal the chipset controls compatibility.
Under normal conditions the chipset is one of 5 chips on the motherboard.

DDR1-4 all look pretty much the same but they each have a different amount of pins:
DDR(1)-184
DDR2-240
DDR3-240
DDR4-288

In this reading there is also another table or chart that lists memory types.
While I'm not going to list every single one because that is somewhat tedious here is some information about them as a general:
Data rate (transfers per second) ranges between 800M-3.2G
Clock speed ranges between 400MHz-1600MHz
The faster ones are mostly DDR4 and the slower ones are DDR1.

Planning A Memory Installation - Memory Features

Some features include: 
Parity - Pretty much like error checking built into RAM.
ECC - Also error-checking but it actually tries to fix them.
Unbuffered memory - which is utilized in low powered computers faster than fully buffered.
Buffered memory - Includes an extra chip called registers. It delays outputting to increase in accurate data. Usually utilized within high-end computers.
Serial presence detect - Has extra storage called EEPROM This stores refresh rates, voltage, capacity, and more.
Single-sided memory - Also known as single banked memory 
Double sided memory -  contains two memory modules within one container. So uses 2 banks.
Dual voltage memory - Can use a lower voltage level which is good for less heat. 
Extreme memory profile -  XMP This one allows BIOS to control vital settings which allows it to overclock the memory.

It's important to know what your motherboard supports and requires. 
To check this information you can find it within the motherboard documentation.
Windows Disk Caching:

Virtual memory - This basically uses the hard drive as RAM. The benefit to this is that you can run larger programs and manage them at the same time. 

It's ideal to use the fastest hard drive to assure that swap file operations can run quickly. Also swap file is kind of what it sounds like it swaps files back and forth between memories. 

The 32 bit Windows has a limit of 4 GB in physical memory 
This can be expanded to 128 GB of physical memory if PAE is utilized.

Monitoring Memory Usage in Windows:

For this you would use a performance utility which is located within the task manager.
If you click on Performance you get detailed graphs.

Our textbook mentions how our computer currently would have a more updated version. I took a look at it and it is true it looks different than the first foto. I used a task manager before but I haven't used it with this type of analysis, and now thanks to the charts I know what every specific field means. 

Flash memory: 

This is a solid-state memory. Like you can literally grasp onto it.

This can be used by smartphones, cameras, computers, network devices, and tablets.

USB flash drives are probably the most common; they are also known as thumb drives and they can store up to 256 GB of space. They should be properly removed or else all the files could disappear or get corrupted. 

Some of these USB flash drives include password protection and even data encryption they're inexpensive and easy to use!

This isn't really noted in the book but there's also MicroSD and SD cards I think are very useful. I definitely like the size of the micro SD cards since they can basically go into anything.
I enjoy these types of devices and they have been very useful to me in my day-to-day life. Many of them store emulators and some photos, but they have unique uses. One sad thing I have heard about flash drives is that after many years they can just stop working because of old age I guess probably more than nothing being in heat or wrong exposure to something.

Guiding Questions:

Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem?
Of course, I think we all have and most of the time that is simply the Chrome browser usually on my mac.  Other times It is a heavy game that my computer can't really run properly. I identified my problem by opening task manager Mac OS also has this interestingly enough. You can identify it pretty easily because Mac and Windows show the most consumptious apps at the top of the data chart. Then they usually give you options to force quit.

Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision? (We'll be discussing drives like this in more detail in a couple of weeks!)
I've used USB flash drives quite often. I have a lot of them and they have a bunch of mixed media embedded into them. And no I don't think it would be a good decision to replace hard drive disks with flash drives. This is because of what I have read about flash drives being able to be corrupted quite quickly whereas with hard drives that doesn't seem to be quite the case.

 
`