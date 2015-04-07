
## Fedora 64bit OS

### jdk
jdk-6u45-linux-x64-rpm.bin was executed to install java

### maven
* apache-maven-3.2.5-bin.tar.gz was extracted to /opt/
* An m2_home environment variable was set.

### tomcat
apache-tomcat-7.0.53.tar.gz was extracted to /opt/
A symlink was created for /opt/tomcat/
A fedora low privileged user "tomcat" was created - having the home directory of: /opt/tomcat/temp/.  The password was not set.
The default webapps included with tomcat were deleted
No tomcat admin user was enabled
The /opt/tomcat directory was owned by the tomcat user via chown
A setenv.sh file was added to /opt/tomcat/bin/ This file se
Tomcat is started via the command:  `sudo -u tomcat /opt/tomcat/catalina.sh start`

### jenkins
jenkins.war was deployed to tomcat.
A Jenkins Home environment variable was not set, so Jenkins is using the home directory of the tomcat user(/opt/tomcat/)
Jenkins was configured to launch maven with 1GB max ram

### svn/git
yum package manager was used to install svn and git

### security
An apache proxy plugin was used to hide the tomcat 8080 port from being exposed.
SSL was enabled on tomcat with a self-signed openssl certificate