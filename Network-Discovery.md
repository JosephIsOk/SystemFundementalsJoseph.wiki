## Exercise 1 Network Information

Open a command prompt and run the command

ipconfig /all

and put the output for **ONLY** your LAN IP address in your GitHub submission and put two asterisks next to your IP address, Physical Address, Subnet Mask, and Default Gateway.

IP ADDRESS:

**192.168.100.55

Physical Address:

**BC-54-2F-70-7E-20

Subnet Mask:

**255.255.255.0

Default Gateway:

**fe80::1%14    192.168.100.1
                                       
NOTE: When you are performing a port scan, it is imperative you only scan IP addresses that are within the "SCOPE" of your assessment. Port scans are not illegal, UNLESS it causes a disruption of service. A simple port scan can disrupt some types of network services. It is best to double-check to ensure you are typing the proper IP addresses or address ranges before you run the scan.

SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.1.32/27, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "27" as the "Mask Bits."  List the range of IP addresses you can scan.

Range: 192.168.1.33 - 192.168.1.62

SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.4.0/255.255.255.0, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "255.255.255.0" as the "Subnet Mask." List the range of IP addresses you can scan.

Range: 192.168.4.1 - 192.168.4.254

## Using ZenMap

Start Zenmap and set the Target to the range of your network and set the “Profile” to Ping Scan.  In the first submission, type in your IP and subnet mask into the website:  http://www.subnet-calculator.com/ to complete the rest of the lab.

### What is the nmap command displayed in the Command window?

nmap -sn 192.168.100.1 - 192.168.100.254

### Look at the Nmap Options Summary Page. What does the option –sn specify?

Ping Scan - disable port scan

Click Scan and wait for your scan to complete. Provide a synopsis of your results including:

1) the number of hosts scanned

2

2) the number that are up

2

3) how long the scan took.

2.53 seconds

## Quick Scan

Change the Profile to Quick Scan.

What is the nmap command displayed in the Command window?

nmap -T4 -F 192.168.100.1 - 192.168.100.254 - 192.168.100.254

Look at the Nmap Options Summary Page. What do the options –T4 and -F mean?

-T<0-5>: Sets timing template to 4 (higher is faster)

-F: Fast mode - Scan fewer ports than the default scan

Click Scan and wait for your scan to complete. Provide a synopsis of your results (use the table below) including:

1) the number of hosts scanned

2

2) the number that are up

2

3) how long the scan took

4.45 seconds

4) explain what is different about these results versus the ping scan.  Provide details in your response.  What specifically is different?

This scan took just under double the amount of time to load. It shows additional information such as Port, State, and Service.

## Regular Scan

Click the Scan menu and open a new Window. Set your target to the same range used above and set the Profile to Regular Scan.

What is the nmap command displayed in the Command window? 

nmap 192.168.100.1 - 192.168.100.254 - 192.168.100.254

Click Scan and wait for your scan to complete. Provide a synopsis of your results including:

1) the number of hosts scanned

2

2) the number that are up

2

3) how long the scan took

7.23 seconds

4) The synopsis for this section must compare the results with the results from above and emphasize any differences. (What differences are there between this scan and the “Quick Scan.”) 

The only major difference that I can find is the time it took for it to scan compared to "Quick Scan" (again, almost double the amount of time).

## Service and OS Detection

The Intensive Scan Profile and Quick Scan Plus profile each do both Service and OS detection although in different ways. 

Choose each of these profiles and record the nmap commands. Use the Options Summary Page to compare the options used by each.

Intense Scan

Command: nmap -T4 -A -v 192.168.100.1 - 192.168.100.254 - 192.168.100.254


-A option

Enable OS detection, version detection, script scanning, and traceroute

-v option

Increase verbosity level (use -vv or more for greater effect)

Quick Scan Plus 

Command:

nmap -sV -T4 -O -F --version-light 192.168.100.1

-sV option:

Probe open ports to determine service/version info

-O option

Enable OS detection

--version-light

Limit to most likely probes (intensity 2)

Click the Scan menu and open a new Window. Set your target to the same range used above and set the Profile to Quick Scan Plus


Click Scan and wait for your scan to complete.

Which host on your network has the most network ports open?  (You may see more on your own hosts because you are scanning from it so exclude your system).

Quick Scan Plus (3 network ports open as opposed to Quick Scan with only 1 port open)

Why did we start this assignment with a ping scan first?

Because it seem to contain not as much information as opposed to all the other ones (maybe so that way we don't get overwhelmed or that we can understand a bit better on what's going on?).


