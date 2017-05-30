# Class Notes   

![MJ](http://cdn.niketalk.com/9/97/50x50px-ZC-9782db8f_10yl8qe.gif) 

![Hah Sudo](https://github.com/michelisondaniel/ITC136/blob/master/Images/sudo-sudoers-make-me-sandwich.png)
 
## Week 3

**Tuesday, April 18, 2017**

Freeware and OpenSource information generally falls under a specific type of licensing.

When under the General Public Licensing there are certain requirements that need to be met. [Guide Lines for Gpl](https://tldrlegal.com/license/gnu-general-public-license-v3-(gpl-3))

A Creative Commons license is generally for artistic types of material and holds restraints on intellectual property. 

[Licensing](https://choosealicense.com/)

**Thursday, April 20, 2017**

### Linux Command Line
* ps - running processes
* ps aux - all running system process 
* ps aux | more - displays PID info and usage for % for all process
    * VSZ - Virtual Size in kilobytes
    * TTY - what console it's being displayed on
    * RSS - real memory size
* | allows  you too tie multiple utilities together
* cron - scheduled tasks running things constantly in the background type stuff
* | grep(space)\<search term\>
* kill \<pid\>
* top - displays resources used by a program
    * swap displays ram memory that is being used by hard drive
* lsof - list of open files - root is suggested for this taks.
* man(space)\<command\> - brings up the manual page of a command
* lsof | less > more - less gives you search options with / and better navigation
* pstree | less - displays the operations tree 
* To open a file:
   * locate it's bin file e.g. whereis libreoffice
   * /usr/bin/libreoffice& - the ampersand allows terminal use once the file is executed

### Permissions

* Read, Write, Execute d rwx rwx rwx directory, owner, group, everyone.
* Chmod (new permissions) to change file permission find the right number

## Week 4

**Tuesday, April 25, 2017**

* SSH - Secure Login Shell - a secure remote access tool.
   * Good for Linux and Mac, but not as secure when it comes to Windows.
* Daemon - Server Side Service Tools
* SCP - Secure Copy - Very similar to SFTP; Creates a secure connection for encrypted file transfers. SCP is generally easier to use on Linux. 

**Review Chapter 4**

* Productivity software
   * LibreOffice forked from OpenOffice and Oracle to maintain the OpenSourced mentality. [LibreOffice](https://www.libreoffice.org/)
   * Gimp OpenSourced photoshop and illustrator. [Gimp Site](https://www.gimp.org/)

* Programming Languages
    * Perl - The Utopian Anarchist language.
    * Python - Object oriented programming with an emphasis on syntax and symantics
    * C++ - is the object oriented version of C. 
        * Both are compiling languages like Java, which are now all low level languages, compared to Python and such.
    * Java - OS independent, "Write once, run anywhere." Runs off of a JVM, Java Virtual Machine, and does it's own internal processing.
    

* Git commands [The GitCheatSheet](https://github.com/oscarwanless/gitcheatsheet)
 
**Thursday, April 27, 2017**

* Git is not the same thing as GitHub... Mind Blown!


![Mind Blown](https://s-media-cache-ak0.pinimg.com/originals/47/fc/f0/47fcf050192a3669988cc79ef5215950.gif)
* Github for noobs makes me wanna ^^^^^

* The gitignore tells the repository what to ignore in the operating system files. [GitIgnore Constructor](https://www.gitignore.io/)

* The Git Desktop app... if you like it use it. 
* The pull request allows you to freeze time and merge a branch to the master. Pull requests show all the changes that are being made with the merge. The freeze time aspect gives you the ability to go back to before the merge took place. The same is applicable to commits, because GitHub has a full history of all repositories. 


### GitHub on the command line con Linux
```
git config --global user.name "IamThatIam"
git config --global user.email "IamThatIam@Iam.com"
```

**May 23, 2017** 

### Linux command prompts 
* Disk Free `df -h` displays the usage of your free disks
* Disk usage `du -h` displays the file systems disk usage
* `env | less` displays system information about the current environment
* Creating a variable in linux is totally possibly `myvar = $(command can be anything, it will store the output as a variable known as myvar)` 

**May 30, 2017**
### Writing Scripts

* Two types of scripts ones that _gather user input_ and those _which get info from the environment_ around them.
    * Machine info scripts - Those which gather info from the environment
    
 * Example of bash `if/else` script.

```
if [test]; then
    (true clause)
elif [test]; then
    (elif clause)
else 
    (false clause)
fi
```
* Nested `if` then statements exist using `elif` prior to `else`.

* For Loops!! 

``` 
for user in $(cat/etc/passwd |awk {print$1}); do
    usermod -L $user
done
```