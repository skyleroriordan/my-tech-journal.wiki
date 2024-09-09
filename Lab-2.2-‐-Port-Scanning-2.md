ICMP and Windows 10

Deliverable 1.  Observe and repeat the following interaction between kali and your win10 system (substitute your IP addresses).  Provide screenshot(s) similar to the one below that show:

1. Determine your Windows 10 IP address (.131 in the example)
2. Ping Windows 10 from Kali (it should fail)
3. Ping Kali from Windows 10 (it should work) Use the 10.0.17.x address!
4. Wireshark on eth0 (not wg0) using a capture filter for your windows host ip address
5. nmap against tcp/9999
6. results indicate filtered
7. display your wireshark capture, there should be an ARP request (this is how the host was found, not ICMP!)

![image](https://github.com/user-attachments/assets/f3579dce-17d2-4288-8d62-7b7824265522)

![image](https://github.com/user-attachments/assets/0697d544-4464-41d8-af5a-6470b0461476)

2. nmap rdp
Deliverable 2. Figure out how to enable Remote Desktop Services on your windows 10 system using powershell or the command prompt and conduct an nmap scan against the rdp tcp port from your kali system. Show the nmap command and results similar to the one below.

to enable remote desktop go to settings, system, remote desktop, and then turn on enable remote desktop. The TCP port associated with RDP is 3389.

![image](https://github.com/user-attachments/assets/fb2a29ef-fd89-417b-88c9-46de032b1c4f)

3. remmina
Deliverable 3. On Kali, make sure remmina is installed and figure out how to initiate an RDP session to your windows box. Provide a screenshot similar to the one below.

