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


