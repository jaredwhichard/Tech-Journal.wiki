# Linux & Windows Hardening

***

The techniques you will learn will be applicable across all versions of Linux and will apply to other Unix based systems.  The Windows controls will be discussed in context to home and enterprise-level security best practices. You will also explore implementing controls to lock down user accounts to help limit the spread of an attack to their entire OS when a security breach occurs.


***
## [[Tools]]

***
### Securing User Accounts
* View the skeleton directory, files or folders to be setup by default: `ls -la /etc/skel`
* Create multiple directories to be added to the default user directory: `mkdir /etc/skel/{Downloads,Documents,Pictures}`
* Check that the directories were added successfully: `ls -la /etc/skel`
* Create a new user with the default user directory: `useradd -m -d /home/jared -k /etc/skel/ -s /bin/bash jared`
* Check that the user directory was created successfully: `ls -ld /home/jared`

### Check the directory permissions.
* Look at the permissions of the users directory: `ls -l /home/jared`
* Look at the permissions of the home directory: `ls -ld /home/jared`
* **Important to note that rwxr-xr-x is too open. For a permissions "cheat sheet" check out Isabel Castillo's [blog](https://isabelcastillo.com/linux-chmod-permissions-cheat-sheet).**
* Tighten the permissions: `chmod 700 /home/jared/`

### Download nano for easier text editing.
* `apt install nano`

### Tighten the password policies.
* Lookup the password policies: `chage -l jared`
> * Edit the file used to manage the last three password policy settings: `nano /etc/login.defs`
> > * Scroll down and change the variables for `PASS_MAX_DAYS` to `90`, amd `PASS_MIN_DAYS` to `14`
> > * After this update the system needs to be rebooted: `reboot`
* Create a new test user: `useradd -m -d /home/testuser -k /etc/skel/ -s /bin/bash testuser`
* Check that the user directory was created successfully: `ls -ld /home/testuser`


**Simple way to delete a user.**
* First, check your users: `ls /home`
* Then delete the chosen user: `deluser --remove-home jared`