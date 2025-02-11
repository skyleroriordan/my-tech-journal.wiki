### steps taken to install wazuh

ran the command `curl -sO https://packages.wazu.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install -a -i` on the wuzuh server to install wazuh.

Make sure to record password

Accessed the web interafce it on mgmt01 by searching the ip.

added a group called linux

added an agent with the following settings: redhat/centos, centos6 or higher, x86_64, 172.16.200.10, and linux. 

Then ran the commands displayed on web01

To find security logs go to modules then security events