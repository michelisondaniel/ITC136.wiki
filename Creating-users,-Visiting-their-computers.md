## The SSH login and install information

In order to create users it's rather simple, after using the `sudo su` command you can use the  ` adduser <username> ` and it will prompt you through creating passwords and their given name and what not. 

In order to gain remote access to another computers user profiles you need an SSH client PuTTY is a free windows based SSH client. Which looks like this initially. 
![Putty](https://github.com/michelisondaniel/ITC136/blob/master/Images/putty.PNG)

You can also login via ssh using the terminal in linux with the `#ssh <username>@<remote IP address> #ssh myusername@172.33.67.123 `

**For installing the ssh server and configuring it, as well as finding your IP address for your personal machine that information can be found here on my [[SSH]] Page.**

In order to find your IP address on a linux system which is necessary for allowing others to gain access to your computer. the `ifconfig` command in terminal is what is necessary you can find the IP address under the `eth0` portion of the `ifconfig` view. 
![ifconfig](https://github.com/michelisondaniel/ITC136/blob/master/Images/ifconfig.PNG)

* Success!

![Inside](https://github.com/michelisondaniel/ITC136/blob/master/Images/Bobadam.PNG)

* Success!

![inside again](https://github.com/michelisondaniel/ITC136/blob/master/Images/jcarrol.PNG)

* I was denied... I could ping... But I was denied...

![denied](https://github.com/michelisondaniel/ITC136/blob/master/Images/yourstruly.PNG)


* Superman successfully logged in to my computer via the SSH!

![They made it](https://github.com/michelisondaniel/ITC136/blob/master/Images/they%20made%20it.PNG)