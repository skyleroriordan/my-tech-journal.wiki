Add firewall rule on edge01 to let rdp through

`set firewall name DMZ-to-LAN rule 7 action accept`

`set firewall name DMZ-to-LAN rule 7 description RDP`

`set firewall name DMZ-to-LAN rule 7 destiantion address 172.16.200.11`

`set firewall name DMZ-to-LAN rule 7 destintion port 3389,13389`

`set firewall name DMZ-to-LAN rule 7 protocol tcp`

add firewall rule on LAN-to-MGMT on fw-mgmt

`set firewall name LAN-to-MGMT rule 4 action accept`

`set firewall name LAN-to-MGMT rule 4 description rdp`

`set firewall name LAN-to-MGMT rule 4 destination address 172.16.200.11`

`set firewall name LAN-to-MGMT rule 4 destination port 3389`

`set firewall name LAN-to-MGMT rule 4 protocol tcp`

To open tunnel on traveler use

`ssh -N -L 13389:172.16.200.11:3389 skyler-jump@10.0.17.161 -i .\.ssh\jump-skyler -v`

then open rdp and type 127.0.0.1:13389 to get into mgmt02

