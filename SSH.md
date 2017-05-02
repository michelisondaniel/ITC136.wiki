## SSH Config Stuff

```
apt-get install vim
apt-get install openssh-server
ls -ltra
cd /etc/ssh
vim sshd_config 
  cp sshd_config sshd_config.orig
  vim sshd_config
   pwd
   ls -l
 
  diff sshd_config sshd_config.orig

  ls -ltra
```

* This is in system d... the command ``` systemctl restart sshd ``` will restart the ssh with the changes made tot he system config file

* ``` systemctl status ``` \<appname\> ``` sshd ``` which in this case is sshd.

* ``` ifconfig | less ``` Describes what network interfaces are running. 