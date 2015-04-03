To **Add** ojb license comment to source files:

`mvn license:format`

To **Check** all files are licensed:

`mvn license:check`

To **Remove** ojb license from source files:

`mvn license:remove`

***

_Note the license operations will run from the directory where the command is executed.  Running the command in a higher up directory will apply to more files, which belong to child directories._

File types accounted for: java, xml, xslt, xsd, wsdl, xsl, xslt, vm, html, js

Functionality provided by "maven license plugin" [http://code.mycila.com/license-maven-plugin/](http://code.mycila.com/license-maven-plugin/)

Plugin primary configuration:
[https://github.com/ojbc/main/blob/master/pom.xml](https://github.com/ojbc/main/blob/master/pom.xml)

Plugin secondary configuration(duplicated to avoid cyclic dependency):  
[https://github.com/ojbc/main/blob/master/shared/ojb-build-common/pom.xml](https://github.com/ojbc/main/blob/master/shared/ojb-build-common/pom.xml)

Official license comment location:
[https://github.com/ojbc/main/blob/master/shared/ojb-build-common/src/main/resources/ojb-license.txt](https://github.com/ojbc/main/blob/master/shared/ojb-build-common/src/main/resources/ojb-license.txt)


