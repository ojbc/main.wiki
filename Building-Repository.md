Pre-build manual steps:
* Setting environment variable:  MAVEN_OPTS=-Xms1024m -Xmx1536m -XX:PermSize=512m
* Build separate project:  Entity_Resolution_Resources
* Copy [ojb-certs/](https://github.com/ojbc/main/tree/master/shared/ojb-certs) to developer user.home/ directory(required to run tests).
* Edit hosts file to include entry:  `127.0.0.1       demo-adapter`

`git clone https://github.com/ojbc/main.git`

then running from the top directory of ojb main:

`mvn clean install -DskipTests`

In eclipse you can then select: File - Import Project - Maven Project - pom.xml(from ojb main repo root dir)
This will import all the projects.

