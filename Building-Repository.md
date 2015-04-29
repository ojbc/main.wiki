### Pre-build steps:
* Ensure using jdk6
* Set environment variable:  `MAVEN_OPTS=-Xms1024m -Xmx1536m -XX:PermSize=512m`
* Build separate projects:  [Entity_Resolution_Resources](https://github.com/entityresolution/Entity_Resolution_Resources), [Entity_Resolution_Service_Intermediary] (https://github.com/entityresolution/Entity_Resolution_Service_Intermediary), [Entity_Resolution_Service_Intermediary_OSGi] (https://github.com/entityresolution/Entity_Resolution_Service_Intermediary_OSGi)
* Copy [ojb-certs/](https://github.com/ojbc/main/tree/master/shared/ojb-certs) to developer user.home/ directory(required to run tests)
* Edit operating system _hosts_ file to include entry:  `127.0.0.1       demo-adapter`

### Clone Repository:
`git clone https://github.com/ojbc/main.git`

### Build from root [directory](https://github.com/ojbc/main):
`mvn clean install -DskipTests`

### Import eclipse projects
select: File - Import Project - Maven Project - pom.xml(from ojb main repo root dir)  This will import all the projects.

