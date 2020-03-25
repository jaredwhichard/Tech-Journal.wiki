### Class: Ethical Hacking & Penetration Testing
### Week: 11
### Day: Wednesday
## Class Activities / Labs

# Topic: Password "Cracking" -Linux
* RSmagler, medusa are tools used for password guessing
* In Password cracking, data is pulled from the machine and manipulated to recreate a password
* When we connect to Linux we use a Username/Password combo, the device has to have a copy of the password
  * Typically the password is Hashed, a mathematical formula or fixed length encoded strings.
  * Not use for Encryption, used for integrity
  * Simple changes cause total changes to the hash
* How does this matter on Linux? /etc/passwd
  * /etc/passwd is also the user directory
  * Shadowing- strips the password from /etc/passwd and moves them to /etc/shadow
    * An "x" in /ect/passwd indicates that there is a password for the account and that the password has been placed in the /etc/shadow file
    * File structure is important to note. username:$1$Etg2ExUZ$F9NTP&omafhKilqaBMqng1
      * First $1 indicates the hashing algorithm used $1= MD5, $2= Blowfish, $2a= eksblowfish, $5= SHA-256, $6= SHA-512
    * "Salt" is extra data added on by the device to make a unique hash, makes passwords unique on each system
      * Rainbow Tables are hashes of different passwords to read the password backwards
      * Salting defeats rainbow tables, rainbow tables consist of millions of possibilities, making systems unique with salt would require a different rainbow table for each salt possibility
    * What can you do with the /etc/shadow file?
    * Put it in the program, John the Ripper
      * "shadow" command combined /etc/passwd and /etc/shadow and can run it against a dictionary file.

### Tools Used
JohnTheRipper
***

## Notes