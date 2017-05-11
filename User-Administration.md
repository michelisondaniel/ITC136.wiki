# Linux User Administration

1. & 2. To see who is logged into your computer whether it's through the terminal or a remote SSH client such as puTTY, the `w`, `users` and the `who` commands will display all users currently logged into this machine.

3. In order to disable a user following this set of commands will accomplish the task:
    * vipw - this will prompt you for a text editor to choose from and allow you to edit the `/etc/passwd` file
    * Once in the editor you can find the user name you'd like to edit. 
        * Most users names will look like `<username>:x:500:500:User Name:/home/username:/bin/bash`
        * Changing the end of the user name file in the `/etc/passwd` from `/bin/bash` to `/bin/nologin` will accomplish the diasble.

4. & 6. In order to log a user out and kill all the processes ran by them the `pkill -KILL -u <username>` you must be root in order to do this

5. To remove a user the `deluser <username> will get rid of the user. To get rid of the user and the corresponding home directory the `deluser --remove-home <username>` does the job.

7. In order to put a file in the home directory of every user you create first you should become root. This will put the `Welcome.txt` into every new users home directory. Use this set of commands:
 ```
cd /etc/skel
     ls -la
        echo "Hello World" >> Welcome.txt
   ``` 
8. To display a script or have it execute each time a user logs in editing the `.profile` file with vim editor in the `/etc/skel` directory. After editing the `.profile' the script will then display when a user logs in. To have this display in the terminal you would need to edit the `.bashrc` file. 