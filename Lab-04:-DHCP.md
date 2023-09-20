For this lab I configured the Linux DHCP service on dhcp01 through putty on wks01. I edited to dhcp config file and configured the firewall to allow dhcp requests.

**Things to remember:**

use command: sudo yum install dhcp to install dhcp

to edit config file: use vi or nano /etc/dhcp/dhcpd/conf

In nano use ^o then enter to save and ^x to exit

In vi use :wq to save and quit

To start dhcp use: systemctl start dhcpd

To enable at boot use: systemctl enable dhcpd

To config firewall to allow dhcp use: firewall-cmd --add-service=dhcp --permanent.
Then use firewall-cmd --reload to reload it and firewall-cmd --list all to make sure it worked

On client go to IPv4 properties and change to get IP and DNS server automatically.
Then use ipconfig /release and ipconfig /renew





