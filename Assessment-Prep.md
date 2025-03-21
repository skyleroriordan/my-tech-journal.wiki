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
`set protocols rip interface eth2`

`set protocols rip network '172.16.150.0/29'`

`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`

`set service dns forwarding allow-from '172.16.150.0/24'`

`set service dns forwarding allow-from '172.16.50.0/29'`

`set service dns forwarding listen-address '172.16.150.2'`

`set service dns forwarding listen-address '172.16.50.2'`

`set service dns forwarding system`

`set service ssh listen-address '172.16.150.2'`

### NAT
`set nat source rule 20 description 'NAT from DMZ to WAN'`

`set nat source rule 20 outbound-interface 'eth0'`

`set nat source rule 20 source address '172.16.50.0/29'`

`set nat source rule 20 translation address 'masquerade'`

`set nat source rule 10 description 'NAT from LAN to WAN'`

`set nat source rule 10 outbound-interface 'eth0'`

`set nat source rule 10 source address '172.16.150.0/24'`

`set nat source rule 10 translation address 'masquerade'`

`set nat source rule 30 description 'NAT from MGMT to WAN'`

`set nat source rule 30 outbound-interface 'eth0'`

`set nat source rule 30 source address '172.16.200.0/28'`

`set nat source rule 30 translation address 'masquerade'`

`set nat destination rule 22 description 'SSH to jump'`

`set nat destination rule 22 destination port '22'`

`set nat destination rule 22 inbound-interface 'eth0'`

`set nat destination rule 22 protocol 'tcp'`

`set nat destination rule 22 translation address '172.16.50.4'`

`set nat destination rule 22 translation port '22'`

`set nat destination rule 80 description 'HTTP to nginx'`

`set nat destination rule 80 destination port '80'`

`set nat destination rule 80 inbound-interface 'eth0'`

`set nat destination rule 80 protocol 'tcp'`

`set nat destination rule 80 translation address '172.16.50.3'`

`set nat destination rule 80 translation port '80'`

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

`sudo vi /var/www/html/index.html`

should look like this:

`sudo systemctl enable nginx`

`sudo systemctl start nginx`

`sudo systemctl status nginx`

## DHCP

``

``






