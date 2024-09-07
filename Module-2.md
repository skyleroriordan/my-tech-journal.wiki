**Notes**

Ping sweep: scanning method that uses ICMP to search for live hosts on entire networks. Noisy and can be obvious. A lot of Network Security Devices block ICMP. 

If ICMP is blocked do scanning using TCP or UDP. NMAP is the most used tool for this.

Nmap can find: Active devices, listening ports, what service on those ports, user creds. NMAP discovery has 4 steps, ICMP request, TCP SYN to port 443, TCP ACK to port 80, and an ICMP timestamp request. Then does a 1,000 port scan. can use -sn to only send pings a couple of TCP packets. 

-sS is a simple SYN scan that starts a TCP connection but never finishes the handshake. -sT is a TCP connect scan which establishes a full TCP connection. 

-sU is a UDP scan (must be root) 

-p species the port


**Active Discovery Lab**

In this activity you are going to enumerate the hosts in our target network 10.0.5.0/24 using various techniques beginning with "living-off-the-land techniques" and then by adding tools to the mix. 

There are live systems on 10.0.5.2,21,22,23 (there may be some more as well).

Use Wireshark on Kali to begin capture on the eth0 Go ahead and manually ping 10.0.5.21 and make sure to capture the ICMP echo request and reply.

1. Screenshot of a Wireshark capture that shows ICMP requests and replies to and from 10.0.5.2 




