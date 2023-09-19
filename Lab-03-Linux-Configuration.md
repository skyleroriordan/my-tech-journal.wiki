For this lab I configured the dhcp workstation and then accessed it through a shell on wk01.

Things/ commands to remember:

use nmtui: because its much easier

to add a user to the wheel group use: usermod -aG wheel username

to get a shell use: ssh then skyler@dhcp01-skyker

to install tree use: yum install -y tree (might have to use sudo)

Sudo -i keeps user as sudo for a longer period

to see first 10 commands use: history | head -n 10

[How to set up static IP in CentOS](https://github.com/skyleroriordan/my-tech-journal/wiki/How-to-to-set-up-static-IP-on-CentOS:)

How to to set up static IP on CentOS: first login as root. type nmtui. Click edit a connection and then the ethernet connection displayed. Change it from automatic to manual. Enter in the IP, the gateway, the DNS server and the search domain. Click ok and back and then quit and restart the network.




