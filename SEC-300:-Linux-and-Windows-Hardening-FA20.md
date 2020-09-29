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
* Check that the users home directory exists: `ls -ld /home/temp`
* Increase the permissions for your temp: `chmod 700 /home/temp/`
* Since a security change was made, check to ensure that permissions were updated: `ls -ld /home/temp` the results should indicate rwx------ permissions
* Check to see if the account will eventually become inactive: `chage -l temp`
* If you do the same to the tempuser you will note that the account will not go inactive because it was created before the update to the useradd file:`chage -l tempuser`
* Create an inactive date based on the 90 day default that has already been established using the -I flag: ` chage -I 0 testuser `
* Check to see that the account will eventually become inactive: `chage -l testuser`

## Password Hardening and SSH

### Creating a Sign-in Alert
* As a sudo user use a text editor to create an alert in the issue.net file: ` vi /etc/issue.net `
* Then edit the sshd cofig file: ` vi /etc/issue.net `
* And change the Banner variable to the newly created alert: ` Banner /etc/issue.net `
* Now reload ssh because the config has been modified: ` /etc/init.d/ssh reload `
* Test by logging into the regular user on the same computer ` ssh jared@localhost `

### Configure Password Complexities
* Download useful files, PAM plug-able authentication modals, cracklib tests password strength  ` sudo apt-get -y install libpam-pwquality cracklib-runtime `
* Make a backup before messing about with PAM: ` cp /etc/pam.d/common-password /root/common-password.orig `
* Edit this file: ` vi /etc/pam.d/common-password `
* Create a new lines require extra complexities below the Password Requisite line:
> 1. Minimum password length ` minlen=8 \ ` 
> 2. Maximum login attempts ` maxrepeat=3 \ ` 
> 3. Require at least one uppercase character ` ucredit=-1 \ ` 
> 4. Require at least one lowercase character ` lcredit=1 \ ` 
> 5. Require at least one digit ` dcredit=-1 ` 
> 6. Require at least one special character ` ocredit=-1 \ `
> 7. Look at password file for user and ensure that they have appropriate permissions: ` gecoscheck=1 \ `
> 8. Ensure that the username isn't your password ` reject_username \ `
> 9. Require root to follow the same password policy ` enforce_for_root \`
* To check the complexities have been applied, try changing roots password to 1234: ` passwd `
* Then change roots password to champlain's 2020 password
* Further evidence can be found in these logs: ` tail /var/log/auth.log ` 
* Now reload ssh because the password settings have been modified: ` /etc/init.d/ssh reload `
* Test by logging into the regular user on the same computer ` ssh jared@localhost `

### Create Timed Lockout after Multiple Failed Login Attempts
* Make a copy of the common-auth file as it is important and we will be editing it: ` cp /etc/pam.d/common-auth common-auth.orig `
* Open the common-auth file in your preferred text editor: ` vi /etc/pam.d/common-auth `
* Add a line with the following fields: ` auth required pam_tally2.so onerr=fail deny=5 unlock_time=600 audit `
> Line Comment: PAM Tally for account lockouts- pam_tally2.so keeps track of the number of login attempts, onerr=fail mean to track failed attempts, deny=5 means deny login after 5 times, unlock_time indicates the time in seconds to block login, audit records the incident in logs
* Since a security change was made, test by attempting to log in with the wron password 5 times: ` ssh jared@localhost ` 
* Check the logs for a tally report: ` grep tally tail /var/log/auth.log `
* Check the user for audited failed login: ` pam_tally2 -u jared `
* Reset the users failed logins: ` pam_tally2 -u jared --reset `
* Check out the pam_tally options with: ~ pam_tally2 -h `

### TCP Wrappers
* Restricts access to some TCP connections
* To preform a check, install the binutils module: ` apt install binutils `
* Check that the program in question uses (ssh) libwrap: ` strings -a /usr/sbin/sshd | grep libwrap `
* Open the hosts.allow file in your preferred text editor: ` vi /etc/hosts.allow `
* Add the hosts that are allowed to access the system, include your IP: ` sshd: 192.168.1.2 192.168.100. 10.237.237.10 [::1] `
* Open the hosts.deny file in your preferred text editor: ` vi /etc/hosts.deny `
* Add the hosts that are not allowed to access the system, include your IP: ` ALL : ALL `
* Search the logs for failed attempts: ` egrep -i "tally|broken|refused connect from" /var/log/auth.log `

***

## Linux Hardening

### Customized the sudoers File
* In order to edit this file you must elevate to root: ` sudo -i `
* Then open the sudo file: ` visudo `
* Check out the manual page: ` man sudoers `

## Uncomplicated Firewall
* Install the uncomplicated firewall: ` install apt ufw -y `
* Check that it is inactive: ` ufw status `
* Set the ufw to deny all incoming packets: ` ufw default deny incoming `
* Since we're connecting remotely with ssh, we need to allow it before we turn the ufw on: ` ufw allow 22 `
* Now that we won't be instantly kicked out, turn on the firewall: ` ufw enable `
* Check to make sure that it is now active and the rule should be added: ` ufw status `  
* Add a rule to allow incoming from port 80: ` ufw allow 80 `
* Deny a specific IP address from accessing the host: ` ufw deny from 192.168.6.70 to any `
* Check to make sure that the new rules are added: ` ufw status ` 

## Fail2Ban
* Install Fail2Ban, a program that helps to reduce the risk of brute force attacks: ` apt install fail2ban ` 
* Edit the fail2ban jail configuration file using the prefered text editor: ` vi /etc/fail2ban/jail.d/defaults-debian.conf `
* Add the following lines to include new default rules to ban users with too many failed login attempts for 10 minutes, and add an IP to a whitelist that won't be banned (your IP):
> [DEFAULT]
> bantime = 10m
> ignoreip = 10.237.237.118
> [apache-auth]
* Then reload the service: ` systemctl reload fail2ban `

## Ensure Users are Properly Secured
* Check the /ect/Shadow file for an overview of accounts and hashed passwords. * means no password, ! means login is restricted: ` less /etc/shadow `
* Use awk to read through the /etc/shadow file, and print accounts that don't have a second field where the password should be: ` awk -F: '( $2 == "" ) { print } ' /etc/shadow ` <br>
💡 This command should **NOT** return anything, this means that a user can login to the system without a password, a good sign of a breach.
* Check for users with a user ID of zero, root should be the only user: ` awk -F: '( $3 == "0" ) { print } ' /etc/shadow `
* Show the enabled services on your system: ` systemctl list-unit-files --type=service |grep enabled `
* List all open tcp and udp sockets: ` ss -tulpn `
* ` lsof -i -n `
* These commands can be included in a simple script [secCheck](https://github.com/jaredwhichard/Tech-Journal/blob/master/secCheck.bash)

### Install & Configure Logwatch
Logwatch is a log management tool that parses and analyzes event logs, categorizing them into a more readable format.
* Install logwatch: ` apt install -y logwatch `
* When logwatch is installing a scary pink interface will open for Postfix Configuration, for this use select Satellite system
* System mail name: jared-whichard-cont
* SMTP relay host: dime.champlain.edu
* The configuration file can be found at /etc/postfix/main.cf


***


# Week 3 Windows Hardening
### Change a user password in command line
* Open an administrative command prompt and replace sys140 with the user you want to change: ` net user sys140 * ` 

### Harden Password Policies
* Open in an admin command prompt.
* View the current password policies: ` net accounts `
* Open a security policy GUI editor from the search bar: ` local security policy `
* Go to "Account Policies > Password Policy" to edit the password policies.
* Some more secure settings would be:
> Enforce Password History: 24
> Maximum Password Age: 180
> Minimum Password Age: 14
> Minimum Password Length: 12
> Password must meet complexity requirements: Enabled
> Store Password using reversible encryption: Disable
💡 To encourage the use of passphrasses, you could disable complexity requirements but increase the minimum password lenght!
* Check the changes: ` net accounts `

### Harden the Lockout Policies
* Open a security policy GUI editor from the search bar: ` local security policy `
* Go to "Account Policies > Account Lockout Policy" 
* In order to begin making changes, first enable an Account Lockout Threshold, perhaps 5 failed attempts
* Some more secure settings would be:
> Account Lockout Duration: 15 Minutes
> Account Lockout Threshold: 5 invalid logon attempts
> Reset Account Counter After: 15 Minutes
* Check the changes: ` net accounts `

### Improve the Audit Policy
* Open a security policy GUI editor from the search bar: ` local security policy `
* Go to "Local Policies > Audit Policy" 
* Some more secure settings would be:
> Audit logon events: Success, Failure
> Audit account logon events: Success, Failure
> Audit account management: Success, Failure
> Audit privilege use: Success, Failure
> Audit policy use: Success, Failure
* You might want to create SEM (Security Event Monitor) alerts if many events are audited 
💡 To learn more about policy details, select the policy then Explain

## Set some Security Options
* Open a security policy GUI editor from the search bar: ` local security policy `
* Go to "Local Policies > Security Options" 
* Some more secure settings would be:
> Interactive logon: Do not require CTRL+ALT+DEL: undefined
> Interactive Logon: Don't display username at sign-in: Enabled
> Interactive Logon: Prompt user to change password before expiration: 7
> Interactive Logon: Message title for users attempting to logon: !!!SECURITY WARNING!!!
> Interactive Logon: Message text for users attempting to logon: You are accessing a secure system
> Accounts: Rename administrator account: Captain
> Accounts: Rename guest account: Crew
* After these changes, restart the system 
💡 Read the Explain section to understand the changes made

### Manage anti-virus
* Go to the start bar and search: "windows security"
* Then virus & threat protection > Manage settings
* Ensure default settings are enabled
* You might want to disable Automatic sample submission

### Set-up Ransomware Protection on Windows 10 Enterprise
* Go to virus & threat protection > Manage settings
* Then manage "Controlled folder access"
* Turn the service on
* Open the protected folders, this shows which folders are protected, you can also add more protected files from here


***
 
** Week 4- Windows Application Whitelisting
This week we are configuring a type of Application policy called application whitelisting. Application whitelisting allows the network administrator to restrict which applications can run on the network. Certain versions of Windows ship with a whitelisting program called AppLocker

*** Start Auditing Applications with AppLocker
* We have an enterprise version of Windows in our test environment and we will use that device.
* AppLocker is configured as a local security policy in this case, but it also makes sence to configure it for an Active Directory setup.
* Go to ` Start ` and search: _ Local Security Policy _ 
* Once in the Local Security Policy menu, select: ` Application Control Policies > AppLocker `
* We are going to Audit all application downloads or executions, whitelist restriction requires thorough planning. Select: ` Configure Rule Enforcement `
* Then check ` Configured ` of the following rule collections:
> Executable Rules
  > Audit Only
> Windows Installer Rules
  > Audit Only
> Script Rules
  > Audit Only
> Packaged app Rules
  > Audit Only
> Advanced
  > Enable the DLL rule collection
* Then ` Apply `

*** Create Control Rules
* Under AppLocker, select: ` Executable Rules `
* The defaults provide a good starting point, they allow most critical executables to function, allow admins to make changes, and allow Windows files to run. Right click and select: ` Create Default Rules `
* Got to Windows installer Rules, right click and select: ` Create Default Rules `
* Got to Script Rules, right click and select: ` Create Default Rules `
* Got to DLL Rules, right click and select: ` Create Default Rules `

*** Enable the Application Identity Service
In order for AppLocker to function properly, there needs to be a way to identify App execution, to do this we need to use the Application Identity Service.
* Go to ` Start ` and search: _ Services _ run as administrator
* Find the Application Identity Service, right click and select: ` Start `
* Now we need to force the service to run automatically, open a command prompt as an administrator and enter: ` sc config appidsvc start=auto `

*** Check Logged Events
AppLocker is now configured to log application events, and is creating them in Event Logger
* Go to ` Start ` and search: _ Event Viewer _
* To see AppLocker events go to: ` Applications and Services > Microsoft > Windows > AppLocker `
* We are collecting way too many DLL logs, so lets stop monitoring them
* Go to ` Start ` and search: _ Local Security Policy _ 
* Once in the Local Security Policy menu, select: ` Application Control Policies > AppLocker > DLL Rules `
* Delete all o the default rules that we created: _ctrl + a,  del_
* Back at the Event Viewer: ` Applications and Services > Microsoft > Windows > AppLocker EXE and DLL `
* Clear the over loaded logs by right clicking and selecting: ` clear logs `

*** Start Enforce Application Restrictions
* Go to ` Start ` and search: _ Local Security Policy _ 
* Once in the Local Security Policy menu, select: ` Application Control Policies > AppLocker `
* We are going to Audit all application downloads or executions, whitelist restriction requires thorough planning. Select: ` Configure Rule Enforcement `
* Then change Audit to Enforce Rules on the following rule collections:
> Executable Rules
  > Enforce Rules
> Windows Installer Rules
  > Enforce Rules
> Script Rules
  > Enforce Rules
> Packaged app Rules
  > Enforce Rules
> Disable DLL
* Then ` Apply `
* Got to Packaged app Rules, right click and create deafults. Without this, users won't even be able to use the start menu.
* Restart the device to enable the policy change

*** Create a basic/regular Windows User
* Open a command prompt with admin zone and enter: ` net user newuser * /ADD `

*** Create a Less Restricted Zone
With the current policies, regular users are unable to download and execute applications. We are going to test this, then create a designated area where that can execute applications.
* Log in as a regular User and download a program
* Attempt to launch the program, you should be restricted
* Create a new file in the Downloads called ` Apps `
* Move the recently downloaded program here
* Log back into the administrator account
* Go to ` Start ` and search: _ Local Security Policy _ 
* Once in the Local Security Policy menu, select: ` Application Control Policies > AppLocker `
* Create a new Executable Rule by right-clicking ` Executable Rules ` and selecting Create New Rule...
Rule Aspects:
> Permissions
  > Allow - Everyone
> Conditions
  > Path
    > C:\Users\*\Downloads\Apps\* (The * allow all users to apply, and all sub folders)
  > Exceptions - None
> Name
  > Allow users to execute Programs from Designated location
* Then ` Create ` the Rule
* Logging into the regular user account again, you should be able to execute the program from the designated location



 


### Extra Useful Tricks
** Download nano on linux for "easier" text editing.**
* `apt install nano`

**Simple way to delete a user.**
* First, check your users: `ls /home`
* Then delete the chosen user: `deluser --remove-home jared`

