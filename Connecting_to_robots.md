Install initial pkgs
=================
    sudo apt-get install ssh

Generate ssh keys
=================
    
```
    ssh-keygen -t rsa -b 4096 -C "username@mail.com"
    cat ~/.ssh/id_rsa.pub
```


Copy your ssh keys to the remote pc
=================

In a different terminal edit the file
 
`~/.ssh/authorized_keys`

add your ssh key to the last line of the file