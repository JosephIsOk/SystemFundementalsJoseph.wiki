## Memory Overview

There are two main types of memories. Random Access Memories (RAM) and Read-Only Memories (ROM).

RAM has two major types: dynamic RAM (DRAM) and static RAM (SRAM). DRAM is cheaper and slower than SRAM. With DRAM, the 1s and 0s inside the chip must be refreshed. Over time, the charge, which represents information inside a DRAM chip, leaks out. The information, which is stored in 1s and 0s, is periodically rewritten to the memory chip through the refresh process.

Cache memory holds the most frequently used data so the CPU does not return to the slower DRAM chips to obtain the data.

Data that processors need are either found in the cache, DRAM, or the hard drive.

## Memory Physical Packaging

The memory chip used on motherboards nowadays is a dual in-line memory module (DIMM), which has 168, 184, 240, or 288 pins.

## Planning a Memory Installation

A chipset (which performs most functions along with the processor) determines whether or not a motherboard can or cannot support a faster memory chip. A chipset contains the circuitry to control the local bus, DMA, memory, interrupts and cache memory.

When installing a memory card, it's imporant to make sure that you buy the right model as a DDR3 does not fit in a DDR2 or a DDR4 memory slot. This is either due to the number of pins a memory card has or because of the motherboard design.

Along with determining what memory chips are going to be used, something else to keep in mine are the features that that memory chip provides. Here's a list of some of the memory features that are well known:

* Parity

A method for checking data accuracy.

* Non-parity

Chips that do not use any error checking

* Error correcting code (ECC)

An alternative to parity checking that uses a mathematical algorithm to verify data accuracy. ECC can detect up to 4-bit memory errors and correct 1-bit memory errors. ECC is used in higher-end computers and network servers. Non-ECC memory modules are simply modules that do not support ECC.

* Unbuffered memory

The opposite of registered memory, typically used in low to medium powered computers. Unbuffered memory is faster than registered of fully buffered memory.

* Buffered memory (registered memory)

Memory module that has extra chips (registers) near the bottom of the module that delay all data transfers by one clock tick to ensure accuracy. Buffered memory is used in servers and high-end computers. If you install a registered memory module into a system that allows both registered and unbuffered memory, all memory must be registered modules. These modules are sometimes advertised as fully buffered DIMMs (FBDIMM).

* Serial presence detect (SPD)

A module that has an extra EEPROM that holds information about the DIMM (capacity, voltage, refresh rates, and so on). The BIOS/UEFI reads and uses this data for best performance. Some modules have thermal sensors (sometimes listed as TS in an advertisement) used to monitor and report memory heat conditions.

* Single-sided memory

A memory module that has one “bank” of memory, with 64 bits transferred out of the memory module to the CPU. A better term for single-sided memory is single-banked memory. The module might or might not have all of its “chips” on one side.

* Double-sided memory

A single memory module developed in such a way that it actually contains two memory modules in one container (two banks). If the motherboard slot has been designed to accept this type of memory module, data is still sent to the CPU 64 bits at a time. This is a way to have more banks of memory on the motherboard without requiring more memory slots. These modules normally have memory chips on both sides, but all modules with chips on both sides are not double-sided memory.

* Dual-voltage memory

A module that can operate at a lower voltage level (thus with less heat) if the motherboard supports this feature. Note that all installed modules must also support the lower voltage for the system to operate in this mode.

* Extreme memory profile (XMP)

A type of memory module that allows the BIOS to configure voltage and timing settings in order to overclock the memory.

Adding memory is common when improving ones computer performance. The amount of memory that is needed typically depends on the type of computer, how many applications you have running, and the operating system.

Older operating systems require less RAM as opposed to newer OS.

## Installing Memory Overview

* Make sure that the part is compatible with the motherboard. 

* Make sure it's alligned correctly

* Determine how much memory is needed

* Determine the capacity of each chip that goes into each bank.

### Removing Memory

There should be tabs on the side of the memory stick. Push down on it but not too much. You should be able to simply take it out once it's "unlocked".

## Adding more Cache/Ram

Motherboard determines whether or not more cache can be installed. If your computer takes awhile to open things/load certain softwares, adding more RAM can quicken the process it takes.

## Windows Disk Caching

* Virtual Memory

Virtual memory allows the operating system to run larger applications and manage multiple applications that are loaded simultaneously.

* Paging File

A Page File is a block of hard drive space that applications use like RAM. 

## Monitoring Memory Usage in Windows

You can monitor the memory usage on a windows by searching and opening up task manager. From there, it'll show you which application seems to be using the most memory on your computer. If your memory surpasses 100%, chances are that opening up applications and loading things will slow down significantly.

## Older Applications in Windows

Some dated applications do not operate in the newer Windows versions because these programs frequently make direct calls to hardware, which Windows 7, 8, and 10 do not allow. These programs might also require that you change the color depth and resolution settings through the Display Control Panel.

## Troubleshooting Memory Problems

When troubleshooting memory related problems, some things that you should do (regardless of the OS), check the amount of available memory and free hard drive space. Try to close all applications, reboot the computer, and open only the application that was running when the out of memory error occurred because some applications do not release the memory space they hold.

* Add more RAM.

* If you just installed new memory and an error appears, this is normal. Enter Setup because the system BIOS/UEFI knows something has changed. (?)

* Make sure that the RAM is properly connected to the motherboard.

Windows has a tool known as "Windows Diagnostic Tool" which can help troubleshooting the issues you might be occuring.

## Flash Memory

Data is stored on a PC as a series of 1's and 0's. Lots of 1's and 0's, literally billions on a common flash drive. 1 gigabyte is about 8 billion bits (a bit is a 1 or 0).

1's and 0's are stored on the flash drive by opening or closing "gates". A signal can be used to open or close the gate to "write" the data onto the drive. When reading, a current is passed through, and it knows which gates are opened or closed by whether the current can get through the circuit or not. It translates these open and closed gates into 1's and 0's, and when put together, you have a complete file.

There is a gate for each bit (a 1 or 0) stored. They are very small, and there are millions to billions of them in a chip. Multiple chips are used to make higher capacity storage. Making single chips with as many gates, without defects, is hard to do. Many small ones is much easier. (Credit to reddit user "MyNameIsRay" as I found this explanation really helpful when understanding what Flash Memory is).

* USB Flash Drives

So far allow up to 256gb of storage (however this is most likely going to change in the future).

Being knowledgable about Memory is important as not only is it one of the most important components of a computer, it also tends to be a common upgrade making it really important when it comes to checking compatibility.

