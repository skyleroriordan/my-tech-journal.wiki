For this lab I set up a windows server core and configured it to act as a file server.

***

Use command _sconfig_ to get to the configuration menu. set the ip address and server name then join your domain. 

add file server resource manager to server manager on domain system.

Use command: _netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes_ on the server core to opening firewall so you can see server core in server manager. then click new share in server manager

to map drive go to gpo and create new policy go to edit the policy and then add a new drive. Make sure that you add authenticated users in the security filters


