### Description
Metagoofil is an information gathering tool that extracts potentially valuable pieces of metadata from a variety of public files such as pdf,doc,xls,ppt,docx,pptx,xlsx. 

***
### Installation
* Adam’s [Tutorial](https://docs.google.com/document/d/1pJ_2EzVwYsManMDPdf51jLZ4pbaqCtpINurKTLRdXIo/edit?usp=sharing) on metagoofil- This method didn’t work for me. 
* Github Clone
  * Git clone https://github.com/laramies/metagoofil.git
  * cd metagoofil
  * python metagoofil.py
    * Issue commands with this prefix.


### Command Line Input Examples
* python metagoofil.py -d owasp.org -t pdf,doc,ppt, -l 200 -n 5 -o /root/Desktop/metagoofil/ -f /root/Desktop/metagoofil/result.html