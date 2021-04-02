[[Tools]]
### Description

***
### Installation
* Comes pre-installed on Kali

### Resources 
*

### How to use
* Open the console based menu
  * msfconsole
* Open the Metasploit help menu, done while in the console.
  * help
* How to search the Metasploit database for modules, a title or description keyword can be used
  * search (keyword)
* Run a NMap scan using metasploit
  * db_nmap (target address, or network/24)

* banner
  * Shows a banner and lists the number of exploits published
* search (Keyword: ms08-067)
  * searches exploits by index and returns some basic details about an exploit.
* info (Module Name: exploit/windows/smb/ms08_067_api)
  * Brings up the details of the exploit
* show options

#### Setting a payload

* Example of setting a payload: ` set PAYLOAD windows/shell/bind_tcp `
  * staged payload, meaning the shell will execute first and trigger the bind_tcp from the victim. Staged payloads are traditionally smaller then regular payloads. Example: ` windows/shell/bind_tcp `
  * Regular Payload, larger then a staged payload. Example: ` windows/shell_bind_tcp `

#### Workspaces
Workspaces act as a save file for the recon and exploits preformed during a session.
* View the list of workspaces
  * workspaces
* Open the workspace help menu
  * help workspace
* Create a new workspace
  * workspace -a (Workspace name)

### Command Line Input Examples
* 

## Use Cases
1. 