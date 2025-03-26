## Network Diagram
![{1CBA459C-EB7C-4F4B-A73D-22B42F7B0164}](https://github.com/user-attachments/assets/9320fbea-fb6a-4af4-9167-686f450c761d)

## Edge01
Vmware adapter 1: WAN, adapter 2: DMZ, adapter 3: LAN

### start

`set system host-name 'edge01-skyler'`

`set system name-server '10.0.17.2'`

`set system login user vyos authentication plaintext-password [PASSWORD]`

### set interfaces

`set interfaces ethernet eth0 address '10.0.17.161/24'`

`set interfaces ethernet eth0 description 'SEC350-WAN`

`set interfaces ethernet eth1 address '172.16.50.2/29'`

`set interfaces ethernet eth1 description 'SKYLER-DMZ'`

`set interfaces ethernet eth2 address '172.16.150.2/24'`

`set interfaces ethernet eth2 description 'SKYKER-LAN'`

### Routing, DNS and SSH

`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`

`set service dns forwarding allow-from '172.16.150.0/24'`

`set service dns forwarding allow-from '172.16.50.0/29'`

`set service dns forwarding listen-address '172.16.150.2'`

`set service dns forwarding listen-address '172.16.50.2'`

`set service dns forwarding system`

`set service ssh listen-address '172.16.150.2'`

### NAT
`set nat source rule 10 description 'NAT from DMZ to WAN'`

`set nat source rule 10 outbound-interface 'eth0'`

`set nat source rule 10 source address '172.16.50.0/29'`

`set nat source rule 10 translation address 'masquerade'`

`set nat source rule 20 description 'NAT from LAN to WAN'`

`set nat source rule 20 outbound-interface 'eth0'`

`set nat source rule 20 source address '172.16.150.0/24'`

`set nat source rule 20 translation address 'masquerade'`

`set nat source rule 30 description 'NAT from MGMT to WAN'`

`set nat source rule 30 outbound-interface 'eth0'`

`set nat source rule 30 source address '172.16.200.0/28'`

`set nat source rule 30 translation address 'masquerade'`

`set nat destination rule 2 description 'SSH to jump'`

`set nat destination rule 2 inbound-interface 'eth0'`

`set nat destination rule 2 destination port '22'`

`set nat destination rule 2 protocol 'tcp'`

`set nat destination rule 2 translation address '172.16.50.4'`

`set nat destination rule 2 translation port '22`

`set nat destination rule 8 description 'HTTP to nginx'`

`set nat destination rule 8 destination port '80'`

`set nat destination rule 8 inbound-interface 'eth0'`

`set nat destination rule 8 protocol 'tcp'`

`set nat destination rule 8 translation address '172.16.50.3'`

`set nat destination rule 8 translation port '80'`

## Nginx
vmwareAdapter on DMZ

### start
`sudo hostname set-hostname ngnix01-skyler`

`sudo useradd skyler -m -G sudo`

`sudo passwd skyler`

`sudo nano /etc/netplan/00-installer-config.yaml`

Netplan should look like:

![{8FE313EC-3A93-43D4-9FEA-E674486BD591}](https://github.com/user-attachments/assets/314a9200-7254-4042-8e46-0e6c57e1c9bf)

`sudo natplan apply`

### Install Nginx
`sudo apt update`

`sudo apt install nginx`

`sudo vi /var/www/html/index.nginx-debian.html`

should look like this:

![{A2088ED5-7836-4334-A0F7-C85442D411F8}](https://github.com/user-attachments/assets/fb47c90b-2d60-4c3e-836a-56a28523bcd6)


`sudo systemctl enable nginx`

`sudo systemctl start nginx`

`sudo systemctl status nginx`


## Traveler

ip: 10.0.17.61/24

gateway and dns: 10.0.17.2

set hostname and add a local admin user

### ssh
`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`

`Start-Service sshd`

`Set-Service -Name sshd -StartupType Automatic`

`ssh-keygen`

`type C:\Users\skyler\.ssh\id_rsa.pub | ssh skyler@10.0.17.161 "cat >> key"`

`ssh 10.0.17.161`

`sudo -i`

`cat /home/skyler/key >> /home/skyler/.ssh/authorized_keys`

`chown -R skyler:skyler /home/skyler/.ssh`

`chmod 600 /home/skyler/.ssh/authorized_keys`

`chmod 700 /home/skyler/.ssh`

## DHCP
vmware adapter on LAN

`sudo hostnamectl set-hostname dhcp01-skyler`

`sudo useradd skyler -m -G sudo -s /bin/bash`

`sudo passwd skyler`

`sudo vi /etc/netplan/00-installer-config.yaml`

config should look like:

![{A95E144E-6169-4677-88BE-F729E7191EBD}](https://github.com/user-attachments/assets/bf23a74b-fa68-43f8-a629-4b49f71982cc)


`sudo apt update`

`sudo apt install isc-dhcp-server`

`sudo vi /etc/dhcp/dhcpd.conf`

config should look like:

![{0E9A3A29-D4A1-4FCD-8CA1-4629C51FD0C0}](https://github.com/user-attachments/assets/7d47752c-1240-429a-a6cd-1bbcfbfb5345)

`sudo systemctl enable isc-dhcp-server`

`sudo systemctl start isc-dhcp-server`

### Wazuh-Agents

to make dhcp01-skyler and nginx01-skyler into wazuh agents, run this command on the agent.

`curl -so wazuh-agent-4.3.11.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazug-agent_4.3.11-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' dpkg -i ./wazuh-agent-4.3.11.deb`

`sudo systemctl daemon-reload`

`sudo systemctl enable wazuh-agent`

`sudo systemctl start wazuh-agent`




