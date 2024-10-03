to get the most recent shadow entries I used `tail -n 3 /etc/shadow`

unshadow is used to create a file that jtr can use. The command I used in the lab was `unshadow etc_passwd.txt etc_shadow.txt > hash.txt`

To crack with jtr I used `john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt`

[jtr](https://manpages.ubuntu.com/manpages/focal/en/man8/john.8.html)

To crack with hashcat use `hashcat -m 1800 -a 0 -o cracked.txt [hashpasswords] [worlist]`

[hashcat](https://manpages.org/hashcat)

**reflection** This lab was pretty tricky for me. Wrapping my head around salts and the makeup of hashes is a bit confusing but I think I'm getting a grasp on it.