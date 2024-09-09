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

![image](https://github.com/user-attachments/assets/586573b2-6b41-4db3-8684-97d356fafccf)



2. bash script that pings IP’s in the range of 10.0.5.2-10.0.5.50

![image](https://github.com/user-attachments/assets/2d20f7d4-32f1-4371-aecd-7908b34e99f9)

[Script](https://github.com/skyleroriordan/my-tech-journal/blob/a869aed0e0b173fcf2b32baca9efa92891237f67/sec335/pingdel2.bash)

Cat of sweep.txt

![image](https://github.com/user-attachments/assets/676d5b49-aeb2-4f96-b78d-4290f8716aa2)


3. bash script that uses fping and shows an output of what hosts are up within that same range

![image](https://github.com/user-attachments/assets/9a63047c-320d-41d0-b25e-d519768c4edc)


[Script](https://github.com/skyleroriordan/my-tech-journal/blob/a869aed0e0b173fcf2b32baca9efa92891237f67/sec335/fpingdel3.bash)

Cat of sweep2.txt

![image](https://github.com/user-attachments/assets/a3cf49bb-cd42-432f-895e-36a12136c8da)

4. Nmap scan of the IP 10.0.5.21 and a related Wireshark capture

![image](https://github.com/user-attachments/assets/ba2734ef-2765-40e6-8272-111f016438a8)

5. Closely examine What destination ports and protocols were used in the use case?  What observations do you have when comparing this to the ping and fping tests? 

The ping and fping just used ICMP protocol whereas Nmap used TCP as well. 
The description ports used were 443 for the SYN and 80 for the ACK

6. bash script that conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of IP addresses to sweep3.txt 

![image](https://github.com/user-attachments/assets/fedd0752-5e4e-49de-86b6-ddcb536d68ac)

[Script](https://github.com/skyleroriordan/my-tech-journal/blob/a869aed0e0b173fcf2b32baca9efa92891237f67/sec335/nmapscript.bash)

Output of sweep3.txt

![image](https://github.com/user-attachments/assets/96bf4110-bd41-4bf1-9c26-264fbca61583)

**Lab 2.1 - Port Scanning 1**

1. screenshot of a wireshark capture of a TCP handshake after executing the bash echo

![image](https://github.com/user-attachments/assets/80235281-518d-4177-9dc3-618d8bc4f466)

![image](https://github.com/user-attachments/assets/1d8f3349-0b72-49fa-8f4a-04b90b6033d6)

2.  a bash script that provides CSV output with the enhancement of showing whether the port is open or closed.

![image](https://github.com/user-attachments/assets/0bcf1c34-a3e2-4ac8-9838-108321aa58fa)

[Script](https://github.com/skyleroriordan/my-tech-journal/blob/5de275c364390b7420ed88237f82d4fc48eed844/sec335/portscanner.sh)

output

![image](https://github.com/user-attachments/assets/158a527e-554e-4c86-99b4-45eadfb752a7)

3. I could not find the file in Kali as the directory /dev/tcp does not exist. However, after researching I discovered that it's not a physical file but a feature in Bash that tells the shell to open a TCP connection to the specified host and port. 

4.  Screenshot of the output of a default Nmap scan ran against 10.0.5.31

![image](https://github.com/user-attachments/assets/d8b65128-e1bf-4647-816b-bd9afa223da3)

5. Screenshot of a Wireshark capture of a default Nmap scan with a syn/ack of the open TCP port 22

![image](https://github.com/user-attachments/assets/9c294958-5ec4-40ed-a52e-dbb78138c713)

Wireshark capture of the start of the Nmap scan

![image](https://github.com/user-attachments/assets/564cec9b-6f68-42b6-9782-1e813a0907be)

6. Wireshark capture of a Nmap scan of 10.0.5.31 with port 3389 specified

![image](https://github.com/user-attachments/assets/6fc0776e-e349-49e9-9db7-c1f9b7b4f1e2)

The same scan ran without sudo

![image](https://github.com/user-attachments/assets/16086a7e-8f41-469c-a8ea-1e76a747439f)

When run without sudo the icmp ping request and the timestamp request are not captured. 

7. Wireshark capture of the Nmap scan with the -Pn flag added

![image](https://github.com/user-attachments/assets/ffcf4366-0ac5-4f79-893a-93807e7406f0)



