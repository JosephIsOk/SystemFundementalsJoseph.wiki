## Networking

### TCP View

TCP View allows you to look at the TCP and UDP connections or streams that have been run on your system. It also allows you to look at the process name and ID associated with the connection on your end. The application is different from Wireshark because it shows more low-level information such as which process is using the open socket. That is very, very valuable information. For every open port and process on your computer, you want to know the process that has it open and the path to the process (where the executable exists on the disk).

### Preparation

Download TCP View from the Sysinternals website

Run TCP-View with administrative rights and answer these questions.

Find the connection which has sent the most bytes and identify the following:

Process Name: firefox.exe

Path to where the executable exists (include the path and explain what tools were used to find it): C:\Program Files\Mozilla Firefox\firefox.exe

I right clicked the process and selected "process properties". From there, it showed me the path.

Process ID: 15488
 
Protocol: TCP

Remote Address: laptop-v6akf0li

Remote Port: https

Approximate Bytes Sent: 30,420

Approximate Bytes received: 5,317

Include all of this information in your lab submission.

### WhoIs

### Preparation

Download Whois from the Sysinternals website

WhoIs is a mature Internet program (typically Unix) that uses the DNS to lookup information about a domain name.

Open cmd.exe as an administrator and run whois64 champlain.edu.

SUBMISSION: Find the following in your Champlain whois query:

Name of Administrative Contact: Chris North

Email of Administrative Contact: cnorth@champlain.edu

Name of Technical Contact: buttles@champlain.edu

Phone number of Technical Contact: +1 (802)860-2710

Primary Name Server: NS.CHAMPLAIN.EDU

When the Domain Name expires: 31-JUL-2021

SUBMISSION: Run whois on a site you frequently use. Submit the same information as above.

Name of Administrative Contact: Registration Private

Email of Administrative Contact: hypixel.net@domainsbyproxy.com

Name of Technical Contact: Registration Private

Phone number of Technical Contact: +1 (480) 624-2599

Primary Name Server: EDNA.NS.CLOUDFLARE.COM

When the Domain Name expires: Not stated.
