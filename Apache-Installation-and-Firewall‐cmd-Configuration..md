use nmtui to change the network settings and to change the hostname. Make a new named sudo user and then disable ssh root user access by editing the /etc/ssh/sshd_config file. 

Using yum install the httpd package. 

To add ports 80/tcp and 443/tcp to your firewall, use the commands: _sudo firewall-cmd --permanent --add-port=80/tcp_ and _sudo firewall-cmd --permanent --add-port=443/tcp _

Then use: _systemctl enable httpd _ and _systemctl start httpd_

