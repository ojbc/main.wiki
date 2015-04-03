To **add** an ojb license comment to source files:

`mvn license:format`

To **check** the existence of the license in your files:

`mvn license:check`

To **remove** the ojb license from your project files:

`mvn license:remove`

***

When committing a new file(or project) to ojb main - **please check the ci server "license checker" build project has passed with your new files:**  [https://ci.ojbc.org/jenkins/job/ojb-license_check/](https://ci.ojbc.org/jenkins/job/ojb-license_check/)


The details of the license plugin can be seen in the ojb main root parent/aggregate pom:
[https://github.com/ojbc/main/blob/master/pom.xml](https://github.com/ojbc/main/blob/master/pom.xml)
