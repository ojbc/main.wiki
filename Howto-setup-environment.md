`git clone https://github.com/ojbc/main.git`

then running from the top directory of ojb main:

`mvn clean install -DskipTests`

In eclipse you can then select:  
* File
* import project 
* maven project 
* select the pom.xml at the top root dir of your ojb main repo.  
This will import all the projects.

Some manual steps are:
* Entity Resolution Resources being built first
* Putting the ojb-certs/ in the user.home/ directory, for running tests.
* Setting mvn_opts variable to alot 1.5GB max ram
