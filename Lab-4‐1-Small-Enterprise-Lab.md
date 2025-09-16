## Network Setup
<img width="963" height="612" alt="image" src="https://github.com/user-attachments/assets/48f9602d-341a-4e0a-af73-dbd40af7aa1c" />

***

## Commands Used On West (used same commands on central and east but changed vlan number, ip, etc)
### West MLS
```vlan 100 
name west-clinic 
vlan 110
name west-admin
interface vlan 100
ip address 192.168.10.1 255.255.255.0 
no shutdown
interface vlan 110 
ip address 192.168.11.1 255.255.255.0 
no shutdown
interface gig1/0/1
switchport mode trunk 
switchport trunk native vlan 100
switchport nonegotiate
switchport trunk allowed vlan 100,110  
interface gig1/0/2
switchport mode trunk 
switchport trunk native vlan 110 
switchport nonegotiate 
swtichport trunk allowed vlan 100,110

```

### North-West-Wing Switch
```vlan 100 
name west-clinic
vlan 110 
name west-admin 
interface fastethernet0/1
switchport mode acesss 
switchport access vlan 100 
interface gig0/1
switchport mode trunk
switchport nonegotiate
switchport trunk native vlan 100
switchport trunk allowed vlan 100,110

```


### South-West-Wing-Switch
```vlan 100 
name west-clinic
vlan 110 
name west-admin 
interface fastethernet0/1
switchport mode acess 
switchport access vlan 110 
interface gig0/1
switchport mode trunk
switchport nonegotiate
switchport trunk native vlan 110
switchport trunk allowed vlan 100,110```