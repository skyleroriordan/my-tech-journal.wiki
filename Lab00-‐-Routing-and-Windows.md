For this lab I started setting up my environment. I set up my pfsense firewall, my DNS server, a management server, and joined my workstation to a new domain. 

things to remember: 

To add a server to server manager go to manage then add server. 

In PowerShell when getting PTR records make sure specify the right zone.

To install AD with management tools on Windows Core use the command: Install-WindowsFeature AD-Domain-Services -includeManagmentTools

To install a new forest on Windows Core use: Install-ADDSForest -DomainName <domain name> 
