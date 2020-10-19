## Objective

In this lab you run some of the Windows Sysinternal tools dealing with processes, files and disks. Before running the tools you should read the pertinent sections in the Windows Sysinternals Administrators Reference Book (You will be prompted to enter your Champlain credentials to access the e-book).

# Processes
## Process Explorer
 
DISCUSSION: Sometimes it is necessary to look at what is happening with processes that are running on Windows.  Viewing the CPU processes and determining which ones are using the most memory is a very common task.  Some rogue malware may use a lot of CPU but those are the aggressive Fake AV and ransomware.  The malware written by professionals may not be so easily detected or use hardly any CPU.  Spambots can send dozens of emails in a few seconds without any noticeable performance problems.

There have been times when an svchost.exe process was using 99% of the CPU at startup, but there were about 30 svchost processes running. How do you tell what is really going on? Process Explorer is a great tool to use.


**1. Which process (other than System Idle) is using the most CPU? (Click on the CPU tab to sort by the most used)  How much is it using?**
**NOTE: This will change in real-time so use whatever is showing up the most often.**
**NOTE: System Idle Process is **not** a real process.  It is how idle your Processor is on the system.**

Audiodg.exe 0.79

**2. Which Process is using the most memory (Private Bytes and Working Set combined)? How much of each?**

Firefox.exe 
Private bytes: 420.752k
Working Set: 442.328k

**3. What are “Private Bytes” and “Working Set?”  How are those relevant to the question in this assignment?**

A Working Set is the size of pages belonging to the process, which is stored in the main memory.

Private Bytes are the amount of page file space that is allocated to the process (not always used) in the event that the process's private memory gets switched.

Both of these are relevant as they have a huge role/function in processes, disks and files. With a Working Station determining the size of pages that belong to the process and Private bytes focusing more on the space of page files that can be used in the process.

** Citations: **

Mcleanbyron. “Working Set - Win32 Apps.” Win32 Apps | Microsoft Docs, docs.microsoft.com/en-us/windows/win32/memory/working-set?redirectedfrom=MSDN.

Domars. “Using Performance Monitor to Find a User-Mode Memory Leak - Windows Drivers.” Windows Drivers | Microsoft Docs, docs.microsoft.com/en-us/windows-hardware/drivers/debugger/using-performance-monitor-to-find-a-user-mode-memory-leak. 


**4. What options does Process Explorer offer that Task Manager does not?**

Process Explorer goes more in depth with the information compared to Task Manager (specifically speaking CPU and Network Information) but some things that it offers that task manager doesn’t is the following: You can check to see if there’s a virus within an app/software via virustotal, you can trace an application and it’s specific file and the amount of Private Bytes and Working Set the specific process has.

# Autoruns
 
**DISCUSSION:** There are a lot of programs that auto start when you load Windows.  Some are required, but others are loaded by the manufacturer that you didn’t even know existed.

Malware, the garden variety kind, will put itself into the startup folder so it can be reactivated on a reboot so this tool is useful for capturing that information..

**Autoruns**
**1. Look through the entries.**
**2. Click the Logon Tab. How many “Auto Entry” results do you see?**
8

**3. Look through all of the entries that startup at Logon. Find three to do some research on. What information can you find out about those processes after performing an online search?**
NOTE: This is to help you start the process of learning to find out how to analyze your computer system.

**First entry:** HKLM\SYSTEM\CurrentControlSet\Control\SafeBoot\AlternateShell                3/18/2019 9:53 PM    

**Answer:** It essentially lists the alternative environment used when the Safe mode with Command Prompt option is selected. The timestamp shown below is when the process first started.

**Citation:** 

Archiveddocs. “AlternateShell.” Microsoft Docs, docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-2000-server/cc976124(v=technet.10)?redirectedfrom=MSDN.

**Second entry:** HKLM\SOFTWARE\Wow6432Node\Microsoft\Active Setup\Installed Components                11/6/2019 6:47 AM    

**Answer:** Wow6432Node means that I’m using Windows 64 Bit and that I can accept 32bit related apps, Active setup is used typically when I first boot up my PC and allows me to execute commands. Installed components lets me know that this entry is the root key containing all things Active Setup.

**Citation:** 

JeGX. “What Is Wow6432Node.” Geeks3D, 16 Feb. 2010, www.geeks3d.com/20100216/tips-what-is-wow6432node/.
Helge Klein. “Active Setup Explained • Helge Klein.” Helge Klein, helgeklein.com/blog/2010/04/active-setup-explained/.

**Third entry:** HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run                10/8/2020 6:00 AM    

**Answer:** Everything stored below within this line is a software that can be run on windows. Example of this would be: Realtek Audio (used for setting up audio devices), Firefox (browsing app), Skype (Communication software). The first registry of this was on 8 of October, 2020 at 6:00AM. If there were to be any viruses on your operating system, it would most likely be found within one of the softwares below this specific entry.

**Citation:** 

Levinec. “Microsoft Safety Scanner Download - Windows Security.” Download - Windows Security | Microsoft Docs, docs.microsoft.com/en-us/windows/security/threat-protection/intelligence/safety-scanner-download.

**4. Right-click on a startup entry. What options are available to you? What do they mean?  In the screenshot below, I did a right-click on the entry “Java” the question “What do they mean?” is asking what the options in the context menu mean (“Delete”, “Copy”, etc.)**

The options available are: 

Delete : Delete startup entry.

Copy : Make a copy of the startup entry.

Jump to Entry : Go to actual file entry within file explorer.

Jump to Image : Go to actual image within file explorer.

Verify Image : Verifies if entry is an image or not.

Check VirusTotal : Checks if entry contains any viruses.

Process Explorer : Shows you which processes have particular handles opened or DLLs loaded.

Search Online…   : Find out information about the startup entry online

Find…   : Find a particular entry

Properties… : Shows specs/properties of that specific entry.

 **5. Export the results of autoruns into a CSV file (you will need to download the commandline version of autoruns). Upload the CSV file as a separate file when you submit your link for this assignment**

To save the output, the > will be needed.  Be very careful using the > when saving to a file.

First, run the autorunsc command:

autorunsc -c

Note how it prints to the screen.

Run:

autorunsc -c  >  autruns.csv

The > is called the “redirect” and it will redirect the results into the file called “autoruns.csv.”  The redirector > will overwrite a file that currently exists so you have to be careful when running it so you don’t destroy files.

NOTE: Why is it important to save the data to a CSV file?  Comma-separated Values (CSV) provides a format that makes it easy to view the data in a spreadsheet so it can be sorted and searched.  CSV also provides a unified format to make it easy to parse using scripting and programming languages.  NOTE: Even though it is called “Comma-separated Values,” you can have the data separated by other values besides a comma.

Take a moment to look inside the file to see the formatting.

# Disk Utilities
 
DISCUSSION: Have you ever found that your hard drive is running out of space and you can’t figure out which directory is using the most data?  Du can come to your rescue, but you need to run it from the command prompt.

**DU **
**Preparation:**

**1. Download DU from the sysinternals website**

**2. Open the folder where you extracted the du program.  In the URL bar, type:

cmd

This is just one of the best CPUs on the market right now. And that will open the command prompt in the current directory to complete this lab.

Paste the following line into the command prompt:**
 
    du –c “c:\Program Files\*”
 
**3. What information does this give you? How useful is this? Only handwritten submissions are required here. (1 point)**

It’s not really specific but it lets us know the amount in File count, the File size, File count (again), directory count, directory size, and directory size on disk. All of which are located in program files.

**4. Add a 2 level search by adding “–L 2” to the command line after the command you typed in #2**
 
**5. Is this more useful? How would you use this tool to track down where your disk is filling up?**

Yes because it provides an options-like menu as to what you’d like to find out/do with program files. You can use this menu by adding -v after the previous command that you typed prior (after “-L 2” in which it can show you the size of all subdirectories (in KB). With that information, you can determine which specific subdirectory is taking up space within that subdirectory.




