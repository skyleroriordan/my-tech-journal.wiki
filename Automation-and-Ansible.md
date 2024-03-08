For this lab I used ansible to automate. 

***
Started out with a ubuntu box to work as the controller and two centos boxes called ansible1 and ansible2. 

Installed ansible on the controller using the command: `sudo apt install ansible sshpass python3-paramiko` Then I used `ansible --version `to check it was installed.

created a file /etc/sudoers.d/sys265

![image](https://github.com/skyleroriordan/my-tech-journal/assets/113953398/e777ba6b-78ae-4dec-bc0a-22bf5c685953)

Created an RSA key pair and used `ssh-add -t 14400` to decrypt the key for 4 hours. 

I used the ad-hoc command `ansible all -a hostname -i inventory.txt`

![image](https://github.com/skyleroriordan/my-tech-journal/assets/113953398/ba307f43-b571-47e5-978b-374d555976c8)

Created an inventroy.txt file for ansible:

![image](https://github.com/skyleroriordan/my-tech-journal/assets/113953398/528506de-ef0c-4ed9-bf52-b931932541c9)

Used `ansible-galaxy install mariuszczyz.centos_apcahe -p roles` to install get the playbook to install an apache webserver on ansible1. 

created a apache.yml file then used `ansible-playbook -i inventoty.txt roles/apache.yml` to implement the playbook.  

![image](https://github.com/skyleroriordan/my-tech-journal/assets/113953398/df6ec973-e3fb-4b24-a5e7-3e516833ac7d)

Created an html page in /var/www/html on ansible1:

![image](https://github.com/skyleroriordan/my-tech-journal/assets/113953398/cf4db481-ef37-4871-ab5c-7a424f407142)

I used the command `ansible windows -i inventory.txt -m win_ping -u skyler.oriordan-adm@skyler.local --ask-pass` to ping mgmt01 using ansible. 







