### configure DHCP server

Go to Services, then DHCP on. For serverPool, change the last octet of the start address. 
For each pool, set the gateway and adjust the start address. Set the subnet mask to match the VLAN and the maximum users to the requirements. 

To configure DHCP relay, go to the router/switch and type `interface vlan xxx` then `ip-helper-address` _DHCP server address_