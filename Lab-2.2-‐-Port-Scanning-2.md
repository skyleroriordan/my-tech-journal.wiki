ICMP and Windows 10

1. Windows icmp

Observe and repeat the following interaction between kali and your win10 system (substitute your IP addresses).  Provide screenshot(s) similar to the one below that show:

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
Figure out how to enable Remote Desktop Services on your windows 10 system using powershell or the command prompt and conduct an nmap scan against the rdp tcp port from your kali system. Show the nmap command and results similar to the one below.

to enable remote desktop go to settings, system, remote desktop, and then turn on enable remote desktop. The TCP port associated with RDP is 3389.

![image](https://github.com/user-attachments/assets/fb2a29ef-fd89-417b-88c9-46de032b1c4f)

3. remmina

On Kali, make sure remmina is installed and figure out how to initiate an RDP session to your windows box. Provide a screenshot similar to the one below.

![image](https://github.com/user-attachments/assets/7ad47bc1-9f77-4410-9e7b-036fa114eba8)

4. -sV

Add the -sV flag to your previous nmap scan against rdp on windows 10(include your nmap command). You will note a bit more verbiage than seen without the flag

![image](https://github.com/user-attachments/assets/a847ad99-d61e-4929-9bfa-9bffc6e56cce)

5. -A

Replace -sV with -A to attempt to derive more information on the host and exposed service. You will notice that the rdp-ntlm-info script provides a good deal of information (1) and that the OS detection output is not very accurate at all

![image](https://github.com/user-attachments/assets/02acb723-7d9b-4b01-be66-ce0c547651c5)

![image](https://github.com/user-attachments/assets/937b49c7-2fb9-4800-8596-2bed7f8914ae)

6. nmap 1000-6000

Run an nmap scan against your windows 10 system. Only target tcp ports 1-6000. Provide a screenshot showing your command and output.

![image](https://github.com/user-attachments/assets/38a68d29-2a61-4df3-9877-906d00c4b4b6)


7. New Ports

Rescan ports 1-6000. Provide a screenshot similar to the one below that shows your command and results. You will note that 3 new ports have been exposed

![image](https://github.com/user-attachments/assets/d4c74e31-4181-4c64-9d6b-017c19b35840)


8. Version against select ports

Figure out how to run a version scan against only the ports exposed above. Provide a screenshot showing your nmap command and the output.

![image](https://github.com/user-attachments/assets/2b02d9cf-b42f-4203-b414-6108de381196)


9. -A against select ports

Increase the output by running OS Detection, Version Detection, Script Scanning and traceroute against your windows 10 target. Provide a screenshot showing your command and output. You will notice we have smb and netbios related information.

![image](https://github.com/user-attachments/assets/f26176af-2306-4611-88f6-0f0cb15e87c8)

![image](https://github.com/user-attachments/assets/e64fc20a-b709-4d86-9be4-798c1676a2e4)

10. Nmap command reference: [Link](https://github.com/skyleroriordan/my-tech-journal/wiki/NMAP-Commands)

11. Reflection: I found this lab to be fairly straightforward other than I couldn't get xfreerdp to work at first. It turned out to just be a simple syntax error but it did take up like two hours. 

