# Class Activity 11.1 - The Metasploit Framework

### notes

to start Metasploit use `msfconsole`

to load payload use: `use exploit/pathtoexploit`

use `options` to see the possible params to set

to set parameters use `set`

possible params: PASSWORD, RHOST, USER, USERNAME, LHOST. (example: `set RHOSTS 10.0.5.28`)

use `exploit` to execute payload

use `shell` to get a shell after exploiting

use `python3 -c 'import pty; pty.spawn("/bin/bash")` to get an interactive shell

### reflection

I liked using Metasploit, which I had done in a previous class. Metasploit lets you exploit a payload much faster than doing it by hand but it's still good to know how to do it by hand and not fully rely on Metasploit.  

