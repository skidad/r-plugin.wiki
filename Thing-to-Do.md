

* build r package from  scratch
* install R package on jenkins
* make sure it works on windows. 
* make a jenkins windows client
Install R in an odd place
* make a jenkins linux client
Install R in an odd place
* get a jenkins server running
jenkins-master username jenkins, pw Timjm101 - This is my jenkins master 101
ssh jenkins@40.122.204.254
ssh jenkins@jenkins-master.jenkins-test-bed.cloudapp.net
http://jenkins-master.jenkins-test-bed.cloudapp.net:8080


jenkins-linux-slave jenkins/Timjls101 = This is my jenkins linux slave 101
ssh jenkins@jenkins-linux.jenkins-test-bed.cloudapp.net
Host name jenkins-linux
Public virtual IP (VIP) address 40.122.204.254
Internal IP address    10.142.80.64
SSH details jenkins-test-bed.cloudapp.net : 54383

jenkins-w1012 jenkins/Timjws101 = This is my jenkins windows slave 101
rdp  jenkins@jenkins-w2012.jenkins-test-bed.cloudapp.net
