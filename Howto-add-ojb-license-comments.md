To **Add** ojb license comment to source files:

`mvn license:format`

To **Check** all files are licensed:

`mvn license:check`

To **Remove** ojb license from source files:

`mvn license:remove`

***

_Note the license plugin goal, license:check, is bound in the ojb plugin configuration to run with its default mvn phase "validate" - which allows the licenses to be checked automatically when running mvn install._

**To disable** automatic license checking when running mvn install - you may set a license.skip property:

`mvn install -Dlicense.skip=true`

_Note the license operations will run from the directory where the command is executed.  Running the command in a higher up directory will apply to more files, which belong to child directories._

File types accounted for: java, xml, xslt, xsd, wsdl, xsl, xslt, vm, html, js

Functionality provided by "maven license plugin" [http://code.mycila.com/license-maven-plugin/](http://code.mycila.com/license-maven-plugin/)

Plugin primary configuration:
[https://github.com/ojbc/main/blob/master/pom.xml](https://github.com/ojbc/main/blob/master/pom.xml)

Plugin secondary configuration(duplicated to avoid cyclic dependency):  
[https://github.com/ojbc/main/blob/master/shared/ojb-build-common/pom.xml](https://github.com/ojbc/main/blob/master/shared/ojb-build-common/pom.xml)

Official ojb license comment location:
[https://github.com/ojbc/main/blob/master/shared/ojb-build-common/src/main/resources/ojb-license.txt](https://github.com/ojbc/main/blob/master/shared/ojb-build-common/src/main/resources/ojb-license.txt)

_Ojb project poms reference a parent pom - which eventually resolves to the root parent pom at the root of the repository.  This allows the plugin declaration/configuration to happen at the top single pom - and to be inherited by child projects below, so the child projects don't have to specify the plugin declaration again.  One exception is the jar project which contains the actual ojb-license txt file itself.  This jar project "ojb build common" is a dependency of the license plugin in the ojb main root pom - so the [ojb-build-common](https://github.com/ojbc/main/tree/master/shared/ojb-build-common) project needs to avoid inheriting the main parent pom - to avoid creating a mvn cyclic dependency._
