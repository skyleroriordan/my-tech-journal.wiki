To change Vyos password use: `set system login user [username] authentication plaintext-password [password]`

To log authpriv messages on Linux systems, edit the sec350.conf file to include the line `authpriv.* @172.16.50.5` Then on fw01-skyler use `set system syslog host 172.16.5 facility authpiv level info`






