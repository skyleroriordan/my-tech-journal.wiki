For this lab I worked with git commands and used public and private keys to harden ssh. 

***
First I used `git clone` to clone my repo to docker01-skyler

I made a read me file using `echo "docker01 configuration` >> README.md

I then used `git add .` and `git commit` followed by `git config user.email` and `git config user.name`

I used `git push` to add it to github

***
I deleted README.md and the used `git checkout .` to retrieve the deleted file.

***
I cloned my repo to mgmt01-skyler by first downloading git and then using `git clone`. I also added a read me file.

***

Then on docker01-skyler I used `git pull` to update the changes made on mgmt01-skyler

***
I created a public key using `ssh-keygen -t rsa -C "sys265"` then copied the public key to the local repo using `cp ~/.ssh/id_rsa.pub .`

I then created the following script which creates a new ssh user and adds the public key from the local repo. 

![2333333333](https://github.com/skyleroriordan/my-tech-journal/assets/113953398/f08bd7ce-0c6b-4746-a287-5f9a12e8ad65)

