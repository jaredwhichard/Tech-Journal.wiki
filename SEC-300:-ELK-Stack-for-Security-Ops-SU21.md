# ELK Stack for Security Ops
_The ELK Stack, which includes Elasticsearch, Logstash, and Kibana, is an open-source data intelligence solution. The ELK Stack has become many organizations' tool of choice for log aggregation and monitoring in their security operations center (SOC).  In this course, students will design, build, configure, and manage their own ELK Stack to model designs used in SOC implementations.  In addition, students will explore how ELK can be used for threat hunting and incident response._

## Lab Journal
### **Module 1** Intro to ELK
* #### Lab 1-1 - Building Your Server
This lab is extremely simple if you are comfortable with virtual machines. For my implementation, I was able to utilize VMware Workstation Pro to begin hosting systems. The first sever can be built on a desktop or server version of Ubuntu. I used the desktop with ubuntu version 20.04.4 since it can allow for easier interaction later.

***

* #### Lab 1-2 - Installing ELK
This lab has us installing the pieces that comprise the Elastic Stack on the Ubuntu desktop version that I configured previously.
* ##### Installing Elasticsearch
Elasticsearch is used to search through data; it can analyze the full text of data and index search terms.    
* When the config file is created, you need to include your system's IP address. Make sure to be cognizant of this if you redesign your network design later. It can feel like every system allows you to check your network configurations differently; as a reminder, Ubuntu 20.04 utilizes: ` ip addr show `
* When it comes to creating the Elasticsearch config you might be reminded that your text editor of voice is not included in Ubuntu. I am more comfortable using vi, but decided to practice with vim which can be installed like so: ` sudo apt-get install vim `
* ##### Installing Logstash
Logstash runs on java and needs version 8-11. My system was already running version 11.0.11
* ##### Installing Kibana
Make sure to include your private IP for the Kibana file which can be found after install at: ` /etc/kibana/kibana.yml `  
After starting Kibana it can take a moment for the server to start but browsing to your http://<YourPrivateIP>:5601/status should open the Kibana dashboard.
* ##### Installing Beats
Super simple with little configuration, for this lab we are utilizing MetricBeat.
* ##### Utilize Sample Data
Stalled my system
***

### **Module 2** Working with Elasticsearch
* #### Lab 2-1 - Elasticsearch Queries

### **Module 3** - Working with Beats
* #### Lab 3-1 Configuring Metricbeat
* Throughout the installation we haven't enabled the services in the stack. If the server is shut down without enabling the service they will need to be restarted. 
  * Eleastisearch: `sudo service elasticsearch status` & `sudo service elasticsearch start` & `sudo systemctl enable elasticsearch`
  * Kibana: `sudo service kibana status` & `sudo service kibana start` & `sudo systemctl enable kibana`
  * Metricbeat: `sudo service metricbeat status` & `sudo service metricbeat start` & `sudo systemctl enable metricbeat`
  * Logstash: `sudo service logstash status` & `sudo service logstash start` & `sudo systemctl enable logstash`

* #### Lab 3-2 Configuring Filebeat

### **Module 4** Working with Logstash
* #### Lab 4-1 Configuring Logstash
* #### Lab 4-2 Auditbeat with Logstash

Kibana shines as a graphical interface for the Eleasticsearch data, allowing for customized visualization and data analysis. 
There are multiple types of searches that Kibana supports:
* Free Text- easy to utilize, will search everything if not narrowed down. Use "" around an exact term you want to find.
* Field Level-
* Logical Statements- Allows for the use of boolean logic, case sensitive
* Proximity- Use ~2 to look for something within 2 characters of your query. Useful for finding slight variations in usernames or URLs.  
Kibana also includes an autofill for common searches and incorporates your data into the fill for added convenience. 
You can create your own filters for common searches and pin them to your Discover page.
Visualizations can be used as much as your imagination allows. Heat maps can be useful, gauges allow you to monitor system usage.
Audit Beat doesn't seems to work with LXC, Linux Containers as it requires a full kernel to possess logs.