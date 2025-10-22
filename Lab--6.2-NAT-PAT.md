In this lab, I configured PAT. 

First, I configured the router interfaces and configured routing on router one using `0.0.0.0 0.0.0.0 30.0.0.2` 

To configure PA,T I defined the inside and outside interfaces and then used the commands `ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0` `access-list 1 permit 192.168.0.0 0.0.0.255` `ip nat inside source list 1 pool test overload` 