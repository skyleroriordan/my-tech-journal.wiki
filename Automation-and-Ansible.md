For this lab I used ansible to automate. 

***
Started out with a ubuntu box to work as the controller and two centos boxes called ansible1 and ansible2. 

Installed ansible on the controller using the command: `sudo apt install ansible sshpass python3-paramiko` Then I used `ansible --version `to check it was installed.

created a file /etc/sudoers.d/sys265

![image](https://github.com/skyleroriordan/my-tech-journal/assets/113953398/e777ba6b-78ae-4dec-bc0a-22bf5c685953)

Created an RSA key pair and used `ssh-add -t 14400` to decrypt the key for 4 hours. 

I used the ad-hoc command `ansible all -a hostname -i inventory.txt`

![image](https://github.com/skyleroriordan/my-tech-journal/assets/113953398/ba307f43-b571-47e5-978b-374d555976c8)



