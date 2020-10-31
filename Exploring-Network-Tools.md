### nslookup

1. Click on the magnifying glass in the Windows taskbar and type ‘cmd’. Open the Command Prompt application that pops up.

2. Type into the command prompt window

nslookup champlain.edu

The IP address shown in the ‘Non-authoritative answer’ portion is Champlain’s web server next to “Addresses”

Copy the output to your GitHub submission and put asterisks next to the IP Address(es).

<pre>
C:\Users\joemi>nslookup champlain.edu
Server:  UnKnown
Address:  192.168.100.1

Non-authoritative answer:
Name:    champlain.edu
**Address:  208.115.107.132
</pre>

### Ping

3. Type 
<pre>
ping x.x.x.x
</pre>
into your command prompt, replacing x.x.x.x with the Champlain.edu IP address you found in Part 1. Let the program run to completion.

Copy the output to your GitHub submission and put asterisks next to the IP Address(es).

<pre>

</pre>

NOTE: By default, ping will send four packets (ICMP packets) and stop. If you need to run ping continuously on Windows, then run:
<pre>
ping -t x.x.x.x
</pre>
The -t will continuously run until you type Ctrl+c.

Part 3: Tracert (Where in the world in Champlain’s web server?)

Now, type

tracert -d www.champlain.edu

in your command prompt. The switch -d will not resolve hostnames so it runs faster. Let the program run to completion, and copy the output into your GitHub lab submission
 mentioned in class today Tracert shows you the path your network traffic takes from your machine to champlain.edu. Analyze the path that tracert returned (take note of the names/IPs returned from each hop in the route!)
How many hops did it take to get to the web server hosting www.champlain.edu?
