
steps for karaf 3 and jdk 8  
-------------------------------------------------------------  
    feature:repo-add camel 2.14.4  
    feature:repo-add cxf 3.0.5
    feature:install cxf  
    feature:install camel  
    feature:install camel-saxon  
    feature:install camel-cxf  
    feature:install cxf-ws-security  
    feature:install camel-http4  
    feature:install camel-test  
    feature:install camel-mail  
    feature:install camel-quartz2
  
    install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-lang  
    install -s mvn:org.apache.httpcomponents/httpcore-osgi/4.2.5  
    install -s mvn:org.apache.httpcomponents/httpclient-osgi/4.2.5  
    install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-io  

    feature:install pax-jetty  

    install -s mvn:org.wso2.balana/org.wso2.balana/1.0.0.wso2v8  
    install -s mvn:commons-pool/commons-pool/1.6  
    install -s mvn:commons-codec/commons-codec/1.6  
    install -s mvn:commons-collections/commons-collections/3.2.2
    install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.velocity/1.7_6  
    install -s mvn:org.apache.commons/com.springsource.org.apache.commons.dbcp/1.2.2.osgi  
    install -s mvn:org.osgi/org.osgi.enterprise/4.2.0  
    install -s mvn:com.h2database/h2/1.3.174  
    install -s mvn:com.mysql.jdbc/com.springsource.com.mysql.jdbc  
    install -s mvn:org.apache.commons/commons-math3/3.2  
    install -s mvn:org.codehaus.jackson/jackson-core-asl/1.9.5
    install -s mvn:org.codehaus.jackson/jackson-mapper-asl/1.9.5
    install -s mvn:org.codehaus.jackson/jackson-jaxrs/1.9.5

    #Used to install the spring client libraries
    feature:install spring-security

    feature:install spring-jdbc/3.2.14.RELEASE_1  
    install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.dom4j  
    install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.guava/11_1  
    install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.jaxen/1.1.4_2  

    install -s mvn:joda-time/joda-time/1.6.2  

    install -s mvn:org.ojbc.bundles.utilities/h2-mock-database  
    install -s mvn:org.ojbc.bundles.shared/ojb-resources-common  
    install -s mvn:org.ojbc.bundles.shared/ojb-osgi-common
    install -s mvn:org.ojbc.bundles.shared/ojb-common  
    install -s mvn:org.ojbc.bundles.shared/ojb-camel-common  
    install -s mvn:org.ojbc.bundles.shared/ojb-fedquery-common  
    install -s mvn:org.ojbc.bundles.shared/ojb-enhanced-audit-common
    install -s mvn:org.ojbc.bundles.shared/ojb-policy-decision-point-service  
    install -s mvn:org.ojbc.bundles.intermediaries/policy-acknowledgement-service-intermediary  

---------------------------------------------------------------------
Entity Resolution Bundles
---------------------------------------------------------------------  
    install -s mvn:org.ojbc.bundles.shared/Entity_Resolution_Resources
    install -s mvn:org.ojbc.bundles.intermediaries/Entity_Resolution_Service_Intermediary_OSGi
    install -s mvn:org.ojbc.bundles.intermediaries/Entity_Resolution_Service_Intermediary

---------------------------------------------------------------------  

---------------------------------------------------------------------
Needed by Custody analytics data store adapter on SQL server instance
---------------------------------------------------------------------  
    install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.poi
    install -s mvn:org.samba.jcifs/com.springsource.jcifs
    install -s mvn:net.sourceforge.jtds/com.springsource.net.sourceforge.jtds
---------------------------------------------------------------------  

This file:  etc/org.apache.cxf.osgi.cfg  must contain org.apache.cxf.servlet.context=/OJB

A new format for one of the cfg files:
  
When pasting in the web.cfg, they switch the keystore and key password  
  
org.osgi.service.http.secure.enabled=true  
org.ops4j.pax.web.ssl.keystore=${user.home}/ojb-certs/intermediary/demo-intermediary-keystore.jks  
org.ops4j.pax.web.ssl.keypassword=demo-intermediary-keystore  
org.ops4j.pax.web.ssl.password=demo-intermediary-key  
org.osgi.service.http.port.secure=8443  
org.ops4j.pax.web.config.file=etc/jetty.xml  
org.osgi.service.http.port=8181  
javax.servlet.context.tempdir=data/pax-web-jsp  