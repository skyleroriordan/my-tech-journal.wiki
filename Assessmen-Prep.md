### Network Diagram
![{1CBA459C-EB7C-4F4B-A73D-22B42F7B0164}](https://github.com/user-attachments/assets/9320fbea-fb6a-4af4-9167-686f450c761d)

### Edge01
Vmware adapter 1: WAN, adapter 2: DMZ, adapter 3: LAN

`set system host-name 'edg01-skyler'`

`set system name-server '10.0.17.2'`

`set system login user vyos authentication plaintext-password [PASSWORD]`

`set interfaces ethernet eth0 address '10.0.17.161/24'`

`set interfaces ethernet eth0 description 'SEC350-WAN`

`set interfaces ethernet eth1 address '172.16.50.2/29'`

`set interfaces ethernet eth1 description 'SKYLER-DMZ'`

`set interfaces ethernet eth2 address '172.16.150.2/24'`

`set interfaces ethernet eth2 description 'SKYKER-LAN'`






