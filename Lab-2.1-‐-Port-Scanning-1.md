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


