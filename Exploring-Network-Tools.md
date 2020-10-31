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
C:\Users\joemi>ping x.x.x.x
Ping request could not find host x.x.x.x. Please check the name and try again.

C:\Users\joemi>ping 208.115.107.132

Pinging **208.115.107.132 with 32 bytes of data:
Reply from **208.115.107.132: bytes=32 time=266ms TTL=42
Reply from **208.115.107.132: bytes=32 time=265ms TTL=42
Reply from **208.115.107.132: bytes=32 time=265ms TTL=42
Reply from **208.115.107.132: bytes=32 time=264ms TTL=42

Ping statistics for **208.115.107.132:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 264ms, Maximum = 266ms, Average = 265ms
</pre>

NOTE: By default, ping will send four packets (ICMP packets) and stop. If you need to run ping continuously on Windows, then run:
<pre>
ping -t x.x.x.x
</pre>
The -t will continuously run until you type Ctrl+c.

### Tracert (Where in the world in Champlain’s web server?)

Now, type

tracert -d www.champlain.edu

in your command prompt. The switch -d will not resolve hostnames so it runs faster. Let the program run to completion, and copy the output into your GitHub lab submission
<pre>
C:\Users\joemi>tracert -d www.champlain.edu

Tracing route to www.champlain.edu [208.115.107.132]
over a maximum of 30 hops:

  1     1 ms     1 ms     1 ms  192.168.100.1
  2     6 ms     5 ms     4 ms  89.211.6.6
  3     6 ms     5 ms     5 ms  89.211.3.145
  4   126 ms   126 ms   125 ms  89.211.5.198
  5   126 ms   126 ms   125 ms  62.115.147.148
  6   282 ms   276 ms   276 ms  62.115.121.28
  7   262 ms   263 ms   262 ms  62.115.112.244
  8     *        *      214 ms  80.91.246.162
  9   253 ms   253 ms   254 ms  62.115.117.48
 10   257 ms   255 ms   262 ms  62.115.161.3
 11   263 ms   268 ms   263 ms  216.244.88.47
 12   274 ms   274 ms   274 ms  216.244.88.49
 13   266 ms   267 ms   266 ms  216.244.88.10
 14   262 ms   261 ms   261 ms  216.176.176.116
 15   264 ms   265 ms   265 ms  208.115.107.132

Trace complete.
</pre>
Tracert shows you the path your network traffic takes from your machine to champlain.edu. Analyze the path that tracert returned (take note of the names/IPs returned from each hop in the route!)
How many hops did it take to get to the web server hosting www.champlain.edu? 15
