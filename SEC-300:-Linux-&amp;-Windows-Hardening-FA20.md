# Linux & Windows Hardening

***

The techniques you will learn will be applicable across all versions of Linux and will apply to other Unix based systems.  The Windows controls will be discussed in context to home and enterprise-level security best practices. You will also explore implementing controls to lock down user accounts to help limit the spread of an attack to their entire OS when a security breach occurs.


***
## [[Tools]]

***
## Week 1 - Linux User Accounts
Whenever you apply a security setting, check to make sure that it worked as expected and that changes were made.

### Creating Users with Directories and Additional Features.
* View the skeleton directory, files or folders to be setup by default: `ls -la /etc/skel`
* Create multiple directories to be added to the default user directory: `mkdir /etc/skel/{Downloads,Documents,Pictures}`
* Check that the directories were added successfully: `ls -la /etc/skel`
* Create a new user with the default user directory: `useradd -m -d /home/jared -k /etc/skel/ -s /bin/bash jared`
* Check that the user directory was created successfully: `ls -ld /home/jared`


### Tighten Directory Permissions.
* Look at the permissions of the users directory: `ls -l /home/jared`
* Look at the permissions of the home directory: `ls -ld /home/jared`
* **Important to note that rwxr-xr-x is too open. For a permissions "cheat sheet" check out Isabel Castillo's [blog](https://isabelcastillo.com/linux-chmod-permissions-cheat-sheet).**
* Tighten the permissions: `chmod 700 /home/jared/`


### Create Stronger Password Policies
* Lookup the password policies: `chage -l jared`
> * Edit the file used to manage the last three password policy settings: `nano /etc/login.defs`
> > * Scroll down and change the variables for `PASS_MAX_DAYS` to `90`, amd `PASS_MIN_DAYS` to `14`
> > * After this update the system needs to be rebooted: `reboot`
* Create a new test user: `useradd -m -d /home/testuser -k /etc/skel/ -s /bin/bash testuser`
* Check that the user directory was created successfully: `ls -ld /home/testuser`
* Login as your user: `su - jared`
* Test your user: `id`
* Then look at your testuser, notice how visible their directories are: `ls /home/testuser/`
* Logout of your regular user account: `logout`
* Increase the permissions for your testuser: `chmod 700 /home/testuser/`
* Since a security change was made, check to ensure that permissions were updated: `ls -ld /home/testuser` the results should indicate rwx------ permissions
* Log back in to your regular user: `su jared`
* Check their home directory, it should be more secure now: `ls /home/testuser/`
* Logout of your regular user: `logout`
* Check if the password policies were updated for this user: `chage -l testuser`


### Update useradd Config File
Make changes in the useradd config file that enables certain features without extra specification
> * Edit the useradd file: `nano /etc/default/useradd
> > Create users with a more advanced shell, the basic is sh, this will give new users bash.
> > > * Scroll down and change the variables for `SHELL=/bin/sh` to `SHELL=/bin/bash`
> > Set that the day the password expires, the user can no longer login to the system.
> > > * Scroll down and uncomment variable `#INACTIVE=-1` and set it to zero `#INACTIVE=0`
> > Make the Skel default file and default function of useradd.
> > > * Scroll down and uncomment variable `SKEL=/etc/skel` 
* Test the change by creating a new user (Make sure to use the -m flag which creates the users home directory): `useradd -m -d /home/temp temp`
  * If you forget to use the -m flag the first time, create it like so: `useradd -m /temp`
* View the users default shell: `tail etc/passwd`
* Check that the users home directory exists: `ls -ls /home/temp`
* Increase the permissions for your temp: `chmod 700 /home/temp/`
* Since a security change was made, check to ensure that permissions were updated: `ls -ld /home/temp` the results should indicate rwx------ permissions
* Check to see if the account will eventually become inactive: `chage -l temp`
* If you do the same to the tempuser you will note that the account will not go inactive because it was created before the update to the useradd file:`chage -l tempuser`
* Create an inactive date based on the 90 day default that has already been established using the -I flag: `chage -I 0 testuser`
* Check to see that the account will eventually become inactive: `chage -l testuser`


### Extra Useful Tricks
**Download nano for easier text editing.**
* `apt install nano`

**Simple way to delete a user.**
* First, check your users: `ls /home`
* Then delete the chosen user: `deluser --remove-home jared`