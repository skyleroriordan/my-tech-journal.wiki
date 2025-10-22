### Commands used for Border router:
`hostname skyler-BorderRouter`
`interface GigabitEthernet 0/0`
`no shutdown`
`ip address 10.12.1.1 255.255.255.248`
`router ospf 1`
`network 10.22.1.0 0.0.0.7 area 0`


### Commands used for DataCenter router:
`hostname Skyler-DatacenterRouter`
`interface GigabitEthernet 0/2`
`no shutdown`
`ip address 10.12.1.2 255.255.255.248`
`interface GigabitEthernet 0/0`
`no shutdown`
`ip address 10.22.1.22 255.255.255.252`
`interface GigabitEthernet 0/1`
`no shutdown`
`ip address 10.22.1.33 255.255.255.252`
`router ospf 1`
`network 10.22.1.32 0.0.0.3 area 0`
`network 10.22.1.20 0.0.0.3 area 0`
`network 10.22.1.0 0.0.0.7 area 0`

### Commands used for West router:
hostname Skyler-WestRouter
interface GigabitEthernet 0/0
no shutdown
ip address 10.22.1.34 255.255.255.252
interface GigabitEthernet 0/1
no shutdown
ip address 10.22.40.1 255.255.255.0
router ospf 1
network 10.22.40.0 0.0.0.255 area 0
network 10.22.1.32 0.0.0.3 area 0



### Commands used for East router:
`hostname Skyler-EastRouter`
`interface GigabitEthernet 0/0`
`no shutdown`
`ip address 10.22.1.21 255.255.255.252`
`interface GigabitEthernet 0/1`
`no shutdown`
`ip address 10.22.20.1 255.255.255.0`
`router ospf 1`
`network 10.22.20.0 0.0.0.255 area 0`
`network 10.22.1.20 0.0.0.3 area 0`
