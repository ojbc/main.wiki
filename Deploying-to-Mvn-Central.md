
## Deploy   
    mvn clean deploy -P release --fail-never -Dmaven.test.failure.ignore=false -DskipLocalStaging=true  

## Requirements  

* Have [gpg2](https://www.gnupg.org/) installed with ojb public/private key available(obtained elsewhere)  
  
* Configure local maven file:   ~/.m2/[settings.xml](https://raw.githubusercontent.com/ojbc/main/Java8/shared/ojb-build-common/src/main/config/mvn/settings.xml)  
-Create Sonatype account  
-Specify Sonatype account credentials  
-Specify gpg2 passphrase for artifact signatures  

## Details  
  
Initially - a jira issue was created with Sonatype:  reqesting the org.ojbc group id be created - they did this.  
  
The ojb root pom configures mvn plugins(inherited by all projects) for deploying artifacts to Maven Central.  Deployment can be run from ojb root or from  an individual project.  
  
Sonatype governs the Maven Central Repo.  The plugin settings ensure that artifact deployments will conform with Sonatype quality-control rules.  
* a javadoc jar is generated(currently empty)  
* a source jar is generated with ojb java source files  
  
For each file deployed ex:  jar, pom, war:  an .asc signature file must be provided.  
The .asc signature file is created with a "Gnu Privacy Guard" cmd line utility (GPG) which is called by the "maven-gpg-plugin"  
  
The public key was published to the keyserver hkp://pool.sks-keyservers.net  
  
The plugins for:  javadoc jar, source jar and gpg2 signature - are associated with a maven profile "release".  These plugins are only run when the release profile is specified as a mvn command parameter.  

There is one ojb project that has to duplicate all plugin configurations:  ojb-build-common.  This is to avoid a cyclic dependency.  

Note there are three levels an artifact must pass though.  The ojb mvn plugins handle this for the developer.  
1. Staging area - quality control not enforced  
2. Release area - quality control enforced before arrival  
3. Mvn Central Repo - auto mirrored from release area within 10 minutes  
  
The public key can be seen from below  
    gpg2 --list-keys  
/Users/?/.gnupg/pubring.kbx  
pub   rsa2048/708573A6 2015-12-11  
uid         [ultimate] SEARCH <info@ojbc.org>  
sub   rsa2048/992032B4 2015-12-11  

It was exported via:  
    gpg2 --export -a -o MvnCentralOjbPublicKey 'SEARCH <info@ojbc.org>'  
    
## References  
[http://central.sonatype.org/pages/producers.html](http://central.sonatype.org/pages/producers.html)  
[http://central.sonatype.org/pages/ossrh-guide.html](http://central.sonatype.org/pages/ossrh-guide.html)  
[http://central.sonatype.org/pages/apache-maven.html](http://central.sonatype.org/pages/apache-maven.html)  
[http://repo1.maven.org/maven2/org/ojbc/](http://repo1.maven.org/maven2/org/ojbc/)  
[https://oss.sonatype.org/#nexus-search;quick~ojbc](https://oss.sonatype.org/#nexus-search;quick~ojbc)  
[https://www.gnupg.org/](https://www.gnupg.org/)  
[http://sourceforge.net/p/gpgosx/docu/Download/](http://sourceforge.net/p/gpgosx/docu/Download/)  

## Maven parameters  
--fail-never
* Instructs the multi-module build to continue to the end (even if certain projects failed in the middle).  This allows later successfully built projects to be deployed even when other prior/earlier built projects failed.

-Dmaven.test.failure.ignore=false    
* Using this to return to mvn defaults - by counteracting the "true" value set by jenkins out-of-the-box.  Changing this to false allows a project to "fail" building (jenkins red) instead of allowing it to merely be yellow "unstable".  We want this so that successive maven phases will not happen ie "deploy" after a previous failing phase ie "test"

-DskipLocalStaging=true
* Instructing the nexus staging plugin to just upload the artifacts to central after they are built for each project -- instead of the default behavior which is to wait until the end of building all the projects and then create a local staging area and then uploading all the projects right there at the end.
* We need the projects to upload after each project is built(instead of all at the end) - so we can allow certain projects to not upload(when their tests failed)

https://issues.jenkins-ci.org/browse/JENKINS-8065

https://issues.jenkins-ci.org/browse/JENKINS-24655

https://github.com/sonatype/nexus-maven-plugins/tree/master/staging/maven-plugin