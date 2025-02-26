### Updating LAN Config on FW01
Created NAT rule from MGMT to WAN
`set nat source rule 30 description "NAT FROM MGMT to WAN"`

`set nat source rule 30 outbound-interface eth0`

`set nat source rule 30 source address 172.16.200.0/28`

`set nat source rule 30 translation address masquerade`

`set service dns forwarding listen-address 172.16.200.2`

### Fw-mgmt
set up interfaces (eth0: LAN-172.16.250.3/47 eth1: MGMT-172.16.200.2/28)

Set static routes and dns

`set protocols static route 0.0.0.0/0 next-hop 172.16.150.2`

`set system name-server 172.16.150.2`

`set service dns forwarding listen-address 172.16.200.2 `

`set service dns forwarding allow-from 172.16.200.0/28`

`set service dns forwarding system`

### RIP
on fw01 enabled rip on eth2(LAN) and advertised DMZ

`set protocols rip interface eth2`

`set protocols rip network 172.16.50.0/29`

on fw-mgmt enabled rip on eth0(LAN) and advertised MGMT

`set protocols rip interface eth0`

`set protocols rip network '172.16.200.0/28`

### Allow NAT
To allow NAT traffic on fw-mgmt

`set nat source rule 30 description "MGMT-LAN"`

`set nat source rule 30 outbound-interface eth0`

`set nat source rule 30 source address 172.16.200.0/28`

`set nat source rule 30 translation address masquerade`

`set service dns forwarding allow-from 172.16.200.0/28`

`set system name-server 172.16.150.2`

### exporting configs
use this command to get configs into a txt file

`show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" >> output.txt`





