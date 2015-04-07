
Fedora 64bit OS

jdk-6u45-linux-x64-rpm.bin was executed to install java

apache-maven-3.2.5-bin.tar.gz was extracted to /opt/

apache-tomcat-7.0.53.tar.gz was extracted to /opt/
A symlink was created for /opt/tomcat/
The default webapps included with tomcat were deleted
No tomcat admin user was enabled

A fedora low privileged user "tomcat" was created - having the home directory of: /opt/tomcat/temp/.  The password was not set.

Tomcat is started via the command:  `sudo -u tomcat /opt/tomcat/catalina.sh start`

jenkins.war was deployed to tomcat

yum package manager was used to install svn and git

