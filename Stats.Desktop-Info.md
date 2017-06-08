### Stats.Desktop How To

* In order for this to function properly the `stats` file needs to be located in the `/usr/local/bin/` folder. This file must be executable via the `chmod +x` command. This file is seen on the `Exec` line of the `stats.desktop` content below, it has it's file path written out as well. [Here is a link to my stats file.](https://github.com/michelisondaniel/ITC136/blob/master/opening)

* The `stats.desktop` file needs to be located in the `/usr/share/applications/` folder. Putting it in this folder will allow for the desktop icon to be an option. This file also most have executable permissions as well. Below is the content of the `stats.desktop`. [Here is a link to the content below.](https://github.com/michelisondaniel/ITC136/blob/master/stats.desktop)

```
[Desktop Entry]
Version=0.1
Name=Stats
Comment=generated program
Exec=/usr/bin/gnome-terminal -e "bash -c '/usr/local/bin/opening; bash'"
Icon=/home/taco643/ITC136/Images/Sonic-icon.png
Terminal=false
Type=Application
Categories=Utility;Application;
```

* The above is the actual `stats.desktop` contents. The icon tag has the path and location of the icon that I am using. Which is this handy little image here. 
[And the link to my icon below. ](https://github.com/michelisondaniel/ITC136/blob/master/Images/Sonic-icon.png)

![Icon.Stats](https://github.com/michelisondaniel/ITC136/blob/master/Images/Sonic-icon.png)



