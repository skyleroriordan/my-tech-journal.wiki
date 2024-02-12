For this lab, I configured an ubuntu system to run docker.

***

First I added a named sudo user. `adduser skyler` This prompted me to create a password which I did. To add the user to the sudo group I used: `usermod -aG sudo skyler`

To set up a static IP I did the following. I edited the file `/etc/netplan/00-installer-config.yaml` to look like this: 
![image](https://github.com/skyleroriordan/my-tech-journal/assets/113953398/16a65b9b-570e-4979-acef-0f66db027622)

Then I ran `netplan apply`

To change the hostname I used `hostnamectl` to check the hostname. Then ran `set-hostname docker01-skyler`. I then edited the file `/etc/hosts` to: 
![image](https://github.com/skyleroriordan/my-tech-journal/assets/113953398/b99d5b34-f9fe-4ac1-8182-bcc2274b62a3)

Then I edited the following line in `/etc/cloud/cloud.cfg`

![image](https://github.com/skyleroriordan/my-tech-journal/assets/113953398/589cc0c2-eb0d-4c49-9ab6-e8f5134ed980)

***

Then I used these commands to install docker:
`sudo apt update` 

`sudo apt install apt-transport-https ca-certificates curl software-properties-common`

 `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

 `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

 `apt-cache policy docker-ce`

 `sudo apt install docker-ce`

***
Helpful docker commands to remember

`docker-compose --version`

`docker run` 

`docker version`

`docker images`

`docker run -d -p training/webapp pyhton app.py` (pulls a simple pyhton web app)

`docker ps`

`docker stop`




