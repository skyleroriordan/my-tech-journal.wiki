# Lab 9.2 - Exploiting Gloin

### Target IP Address
To find the IP I used the script [dnslookup.sh](https://github.com/skyleroriordan/my-tech-journal/blob/f05efb0627e9af2bf9531effae756b10b702b264/sec335/dnslookup.sh) which I created in a previous lab. 

![image](https://github.com/user-attachments/assets/fcfd57a1-c4dc-4e27-a141-b92816c2a5bd)

This showed that the IP of gloin.shire.org is `10.0.5.31`

### Open Ports
Doing an nmap scan revealed that ports `22` (ssh), `433` (https), and `3389`(ms-wbt-server) are open.

![image](https://github.com/user-attachments/assets/0e65f26f-887a-4d0d-a7d1-1d2e186f2aee)

### Discovered Vulnerability

Went to `https://10.0.5.31` and found this webpage with a box to enter a reference code
![image](https://github.com/user-attachments/assets/08fb55b0-0915-48b8-84e4-21db919c24ca)

### How you achieved a foothold

### How you achieved root/Administrative level compromise

### User Flag

### Root Flag

### How might the vulnerabilities be mitigated by the systems administrator and developer?