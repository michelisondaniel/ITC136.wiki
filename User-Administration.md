# Linux User Administration

* To see who is logged into your computer whether it's through the terminal or a remote SSH client such as puTTY, the `w`, `users` and the `who` commands will display all users currently logged into this machine.

* In order to log a user out and kill all the processes ran by them the `pkill -KILL -u <username>` you must be root in order to do this

* To remove a user the `deluser <username> will get rid of the user. To get rid of the user and the corresponding home directory the `deluser --remove-home <username>` does the job.

* In order to put a file in the home directory of every user you create first you should become root. This will put the `Welcome.txt` into every new users home directory. Use this set of commands:
 ```
cd /etc/skel
     ls -la
        echo "Hello World" >> Welcome.txt
   ``` 
* To display a script or have it execute each time a user logs in putting it into the `.profile` file with vim in the `/etc/skel` directory it will then display with each login of a new user in the terminal. Or by editing the `.bashrc` file. 