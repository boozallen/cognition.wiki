The instructions below will guide you through everything you need to get your platform up and running. If you have existing big data infrastructure and want to integrate Cognition<sup>TM</sup> capabilities, please contact us on the Cognition<sup>TM</sup> forum (Coming Soon!).  

These instructions allow you to run a Cognition<sup>TM</sup> development environment in a local virtual machine. Upon successful installation, you will have a CentOS (or Redhat) 6.4 64-bit virtual machine loaded with: Python, NTP, Ansible, Java, Scala, Apache Zookeeper, Apache Hadoop, Apache Accumulo, Apache Storm, Apache Spark, Apache Tomcat, Elasticsearch, Kibana, nginx, iptables with services up and running.  

##Downloads
Cognition<sup>TM</sup> utilizes GitHub Releases and the Cognition<sup>TM</sup> forum (Coming Soon!) to publicize and organize releases. Each release contains a virtual box image ready for download. 

###Install Virtual Box
1. Download appropriate package from https://www.virtualbox.org/wiki/Download_Old_Builds_4_3, e.g. VirtualBox-4.3.16-96516-Win.exe
2. Open package and follow the wizard, taking all default options to finish.
3. Locate directory for the 'VBoxManage' binary and add it to the PATH environment variable if not there yet.
Path...;C:\Program Files\Oracle\VirtualBox

4. To verify your install, create and start a VM with default options. 

If you cannot create or start a VM, try Virtual Box 4.3.16 

###Load Cognition<sup>TM</sup> Image into Virtual Box  
###Start Cognition<sup>TM</sup> VM  
###Verify Cognition<sup>TM</sup> VM install
####Via SSH to the VM
