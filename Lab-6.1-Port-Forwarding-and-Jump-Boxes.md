### note
Finished this lab after the assessment so some workarounds had to be done.

## nat port forwarding
NAT destination rule on edge01 that allows HTTP traffic to nginx01 via edge01's WAN address

![image](https://github.com/user-attachments/assets/382fbdc1-c6f3-4855-adc8-4d73d5a9b65e)

NAT destination rule on edge01 that allows SSH traffic to jump through edge01's WAN address

![image](https://github.com/user-attachments/assets/4bb508bb-0a45-472d-91d2-edac89636a77)

### passwordless ssh
On jump01, I ran the following commands

`sudo useradd skyler`
`sudo usemod -aG skyler wheel`
`sudo passwd skyler`
`sudo useradd skyler-jump`
`sudo mkdir /home/skyler-jump/.shh`
`sudo passwd skyler-jump`

Then in a PowerShell terminal on traveler, I ran the following:

`ssh-keygen -f .\.ssh\jump-skyler`
`type C:\Users\skyler\.ssh\jump-skyler.pub | ssh skyler@10.0.17.161 "cat >> key"`
`ssh 10.0.17.161`
`sudo -i`
`cat /home/skyler/key >> /home/skyler-jump/.ssh/authorized_keys`
`chown -R skyler-jump:skyler-jump /home/skyler-jump/.ssh`
`chmod 600 /home/skyler-jump/.ssh/authorized_keys`
`chmod 700 /home/skyler-jump/.ssh/`
`sudo passwd -d skyler-jump`

### Wazuh Agent on Jump



### Reflection
I had many issues with this lab, particularly with the SSH part. I was able to set up the port forwarding and the NAT rules, but I couldn't get it to be passwordless, so I put the lab off. Then, due to the decommissioning of boxes during the assessment, I had to redo a good amount of the lab. 



