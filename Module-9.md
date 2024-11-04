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

Used searchsploit and found 4 possible exploits

![image](https://github.com/user-attachments/assets/152355d8-9789-4ea4-b29a-7ecc1e8a7dd5)

### How you achieved a foothold
Decided to try out [exploit 50390](https://www.exploit-db.com/exploits/50390)
![image](https://github.com/user-attachments/assets/ac18ada5-289a-4bbb-9e44-b53f83356b2b)

Going to `https://10.0.5.31/entance_exam/admin/login.php` gives the option to login as admin. If `admin' or '1'='1` is entered as the username then it logs in as admin.
![image](https://github.com/user-attachments/assets/64500228-592e-468b-8134-ac1fcd0541ef)
![image](https://github.com/user-attachments/assets/be7c4f66-148c-45af-a5ea-83ea2ac80d7d)

This got me into the system but I still didn't have the root password

### How you achieved root/Administrative level compromise
Exploit [50398](https://www.exploit-db.com/exploits/50398) should give out the admin password
![image](https://github.com/user-attachments/assets/496c6a3f-50c9-4b2c-b062-e0962210f8ff)


Using the SQL injection `https://10.0.5.31/entrance_exam/admin/view_enrollee.php?id=1'+UNION+SELECT+1,2,3,4,5,6,password,username,9,10,11,12,13,14,15+FROM+admin_list;` displayed the hashed admin password
![Screenshot 2024-10-31 000123](https://github.com/user-attachments/assets/1938584e-8b70-49fc-a87a-f3b2dda77dcc)

The hash looked like md5. Ran hash-identifier to check.
![image](https://github.com/user-attachments/assets/bbd28a69-db46-415a-879b-3a35e167c283)

used hashcat to decrypt the password using -m 0 to indicate md5
![image](https://github.com/user-attachments/assets/653ae653-f601-400d-8a19-fa53b289a493)

the output showed the password was Moria2Featon6'

![image](https://github.com/user-attachments/assets/725e60d0-7f40-496c-ac49-c3516471529c)


### User Flag
![image](h
![image](https://github.com/user-attachments/assets/278ded6a-bd98-4210-9b0c-4f86b90ce19d)

### Root Flag
![image](https://github.com/user-attachments/assets/de250bc1-a240-4bb0-81c9-2ac1fe14edfa)

### How might the vulnerabilities be mitigated by the systems administrator and developer?
First, the admin password should be much more complex and not an easily crackable default one. The site should also make use of prepared statements.

### Reflection
The biggest trouble I encountered was figuring out where to start after doing the Nmap scan. After I got rolling and searching for exploits I didn't have too much trouble