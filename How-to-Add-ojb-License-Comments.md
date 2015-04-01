To **add** an ojb license comment to the top of your project files from the ojb-main root directory, run:

`mvn license:format -Dlicense.header=shared/ojb-common/src/main/config/build/ojb-license.txt`

To **check** the existence of the license in your files:

`mvn license:check -Dlicense.header=shared/ojb-common/src/main/config/build/ojb-license.txt`

To **remove** the ojb license from your project files:

`mvn license:remove -Dlicense.header=shared/ojb-common/src/main/config/build/ojb-license.txt`

***

When committing a new file(or project) to ojb main - **please check the ci server "license checker" build project has passed with your new files:**  [https://ci.ojbc.org/jenkins/job/ojb-license_check/](https://ci.ojbc.org/jenkins/job/ojb-license_check/)


_Note:  running commands from the root main repo directory will add the license comment to any source files in the repo that needs the license added(should be zero places).  If you just want to add the license to source files in a certain project - then replace the property:  -Dlicense.header with the correct value which references the official license file_

The details of the license plugin can be seen in the ojb main root parent/aggregate pom:
[https://github.com/ojbc/main/blob/master/pom.xml](https://github.com/ojbc/main/blob/master/pom.xml)
