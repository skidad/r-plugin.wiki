

* done: build r package from  scratch
* done: install R package on jenkins
* make sure it works on windows. 
* make a jenkins windows client
Install R in an odd place
* make a jenkins linux client
Install R in an odd place
* done: get running jenkins-master username jenkins,   
ssh jenkins@40.122.204.254  
ssh jenkins@jenkins-master.jenkins-test-bed.cloudapp.net  
http://jenkins-master.jenkins-test-bed.cloudapp.net:8080  


* jenkins-linux jenkins  
ssh jenkins@jenkins-linux.jenkins-test-bed.cloudapp.net  
Host name jenkins-linux  
Public virtual IP (VIP) address 40.122.204.254  
Internal IP address    10.142.80.64  
SSH details jenkins-test-bed.cloudapp.net : 54383  

* jenkins-w1012 jenkins/  
rdp  jenkins@jenkins-w2012.jenkins-test-bed.cloudapp.net  

*
** Status 2015-09-27
Have --default-packages= hard coded into BuildCommand
Need to pick its value up from  the config page where I have a field, but no connection to BuildCommand
