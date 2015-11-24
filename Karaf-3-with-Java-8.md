
steps for karaf 3 and jdk 8  
-------------------------------------------------------------  
    feature:repo-add camel 2.14.4  
    feature:install cxf  
    feature:install camel  
    feature:install camel-saxon  
    feature:install camel-cxf  
    feature:install cxf-ws-security  
    feature:install camel-http4  
    feature:install camel-test  
    feature:install camel-mail  

    install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-lang  
    install -s mvn:org.apache.httpcomponents/httpcore-osgi/4.2.5  
    install -s mvn:org.apache.httpcomponents/httpclient-osgi/4.2.5  
    install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-io  

    feature:install pax-jetty  

    install -s mvn:com.fasterxml.jackson.core/jackson-core/2.1.5  
    install -s mvn:com.fasterxml.jackson.core/jackson-annotations/2.1.5  
    install -s mvn:com.fasterxml.jackson.core/jackson-databind/2.1.5  
    install -s mvn:org.wso2.balana/org.wso2.balana/1.0.0.wso2v8  
    install -s mvn:commons-pool/commons-pool  
    install -s mvn:commons-codec/commons-codec/1.6  
    install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-collections/3.2.1_3  
    install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.velocity/1.7_6  
    install -s mvn:org.apache.commons/com.springsource.org.apache.commons.dbcp/1.2.2.osgi  
    install -s mvn:org.osgi/org.osgi.enterprise/4.2.0  
    install -s mvn:com.h2database/h2/1.3.174  
    install -s mvn:com.mysql.jdbc/com.springsource.com.mysql.jdbc  
    install -s mvn:org.apache.commons/commons-math3/3.2  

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

------------------------------------------------------  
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
