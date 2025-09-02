`enable` then  `conf t` to get to terminal

Interface config use `interface f0/x` or `g0/x` etc

Interface range `interface range f0/x-y`

**create vlans:**

`Switch(config)# vlan 10`

`Switch(config-vlan)# name USERS`

`Switch(config-vlan)# exit`

`Switch(config)# vlan 20`

`Switch(config-vlan)# name VOICE`

**Trunk port**

`(config)#interface FastEthernet0/1`

`(config-if)#switchportmode trunk`

`(config-if)#switchport trunk allowed vlan add 100`

`(config-if)#switchport trunk allowed vlan add 110`

`(config-if)#switchport trunk allowed vlan add 140`
