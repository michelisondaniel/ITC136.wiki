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
After the `vim sshd_config` command is entered and the vim editor is brought up, scrolling down the page until `#Password Authentication yes` is displayed. Remove the `#` to uncomment this line of code which will enable password authentication for others users to gain access to your computer remotely. 
![ssh config](https://github.com/michelisondaniel/ITC136/blob/master/Images/ssh%20config.PNG)

the `cp sshd_config sshd_config.orig ` is used to create a copy of the original config file for those just in case moments. 

* This is in system d... the command ``` systemctl restart sshd ``` will restart the ssh with the changes made tot he system config file

* ``` systemctl status ``` \<appname\> ``` sshd ``` which in this case is sshd.

* ``` ifconfig | less ``` Describes what network interfaces are running, and displays the IP address as well via the lo and eth0 described below.

* lo - is the local server or your local ip address

* eth0 - is our ethernet connection on campus the IP address from the internet connection will allow you to gain access to a CPU through PuTTy.