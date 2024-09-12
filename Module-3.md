Class Activity 3.1 DNS Enumeration

DNS Enumeration Using Bash
DNS can be a treasure trove of information for penetration testers.  Hostnames, naming conventions, hierarchical namespaces and of course IP resolution can focus your attack efforts.  A misconfigured DNS server can also provide a great deal of information.

1. screenshot of /24 port scan against 10.0.5.0/24 

![image](https://github.com/user-attachments/assets/293194b7-c1a6-43d3-80b7-8e6963e6f57c)

2. shows directory structure and the source code of your /24 port scanner. 

![image](https://github.com/user-attachments/assets/d6575d2b-ed88-485c-8359-ac05a9956963)

[Script](https://github.com/skyleroriordan/my-tech-journal/blob/f05efb0627e9af2bf9531effae756b10b702b264/sec335/portscanner2.sh)

3. script that takes a network prefix and a specific dns server in which to perform a lookup.  Assume a /24 network. 

![image](https://github.com/user-attachments/assets/edf68375-ada9-4d92-b1ae-0c795eee9bdf)

4. shows your directory structure and the source code of your dns resolver.

![image](https://github.com/user-attachments/assets/0f14d762-b6e2-4da7-9db2-152d36c84b41)

[Script](https://github.com/skyleroriordan/my-tech-journal/blob/f05efb0627e9af2bf9531effae756b10b702b264/sec335/dnslookup.sh)

5. shows the nmap run and output as well as the parsing of dns-servers2.txt 

![image](https://github.com/user-attachments/assets/36287f31-faa2-466c-bdfb-d6adccbe8397)

6. modified nmap run.

![image](https://github.com/user-attachments/assets/e7042694-89c9-4cc9-ab06-06fd5703e875)

7. zt.txt should have some useful information, see what you can do to parse it in a manner that we have a hostname and associated ip address. 

![image](https://github.com/user-attachments/assets/a6f0cc02-2a9a-4887-af1f-111bb596b28f)


Reflection: In this lab, I explored DNS enumeration. I implemented a script that uses a network prefix to person lookups via a specified DNS server. I learned more about how DNS queries and zone transfers work.