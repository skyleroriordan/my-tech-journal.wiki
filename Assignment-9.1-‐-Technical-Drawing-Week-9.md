![sec350 drawio](https://github.com/user-attachments/assets/9982c2cf-ff99-4591-8647-184f8d3ec4d4)

|Description|Addresses|
|-----------|---------|
|SEC350-WAN|10.0.17.0/24|
|DMZ|172.16.50.0/29|
|LAN|172.16.150.0/24|
|MGMT|172.16.200.0/28|

|Host|IP|
|----|--|
|traveler-skyler|10.0.17.161|
|edge01-skyler|10.0.17.161(eth0) 172.16.50.2(eth1) 172.16.150.2(eth2)|
|nginx-skyler|172.16.50.3|
|jump-skyler|172.16.50.4|
|mgmt01-skyler|172.16.150.10|
|DHCP-skyler|172.16.150.99|
|wks01-skyler|172.16.150.xx|
|fw-mgmt|172.16.150.3(eth0) 172.16.200.2(eth1)|
|wazuh-skyler|172.16.200.10|
|mgmt02-skyler|172.16.200.11|