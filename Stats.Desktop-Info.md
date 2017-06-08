### Stats.Desktop How To

* In order for this to function properly the `stats` file needs to be located in the `/usr/local/bin/` folder.

* The `stats.desktop` file needs to be located in the `/usr/share/applications/` folder. 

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


