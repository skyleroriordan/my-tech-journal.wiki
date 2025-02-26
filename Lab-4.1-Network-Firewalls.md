### Config fw01
Created firewall zones, made drop and log rules and assigned firewalls to zones

`set zone-policy zone WAN interface eth0`

`set zone-policy zone DMZ interface eth1`

`set zone-policy zone LAN interface eth2`

`set firewall name WAN-to-DMZ default-action drop`

`set firewall name WAN-to-DMZ enable-default-log`

`set firewall name DMZ-to-WAN default-action drop`

`set firewall name DMZ-to-WAN enable-default-log`

`set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN`

`set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ`

### Allow incoming http rule
Made a rule on fw01 letting http traffic from WAN to DMZ
``
