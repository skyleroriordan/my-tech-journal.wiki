## Notes

### vyos

To set vyos hostname: `configure` `set system host-name fw1-skyler` `commit` `save` `exit`

To set interface description: `set interfaces ethernet eth0 description SEC350-WAN`

To set interface ip: `set interfaces ethernet ethX address IP/MASK`

to set gateway: `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`

to set dns: `set system name-server 10.0.17.2`