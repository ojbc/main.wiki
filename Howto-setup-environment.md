`git clone https://github.com/ojbc/main.git`

then running from the top directory of ojb main:

`mvn clean install -DskipTests`

In eclipse you can then select: File - Import Project - Maven Project - pom.xml(from ojb main repo root dir)
This will import all the projects.

Some manual steps are:
* Entity Resolution Resources being built first
* Putting the ojb-certs/ in the user.home/ directory, for running tests.
* Setting env var:  MAVEN_OPTS=-Xms1024m -Xmx1536m -XX:PermSize=512m
