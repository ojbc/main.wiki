
Add cfg files to karaf/etc: [org.apache.cxf.osgi.cfg](https://github.com/ojbc/main/blob/faba49b0873ee0a3e8e13d2b5e71a0327feea98d/intermediaries/arrest-reporting-service-intermediary-tests/src/main/config/org.apache.cxf.osgi.cfg) and [org.ops4j.pax.web.cfg​](https://github.com/ojbc/main/blob/faba49b0873ee0a3e8e13d2b5e71a0327feea98d/intermediaries/arrest-reporting-service-intermediary-tests/src/main/config/org.ops4j.pax.web.cfg​)

The two cfg files are used for karaf to serve on a single port

`features:chooseurl camel 2.10.7`
 
`install -s mvn:com.fasterxml.jackson.core/jackson-core/2.1.5`

`install -s mvn:com.fasterxml.jackson.core/jackson-annotations/2.1.5`

`install -s mvn:com.fasterxml.jackson.core/jackson-databind/2.1.5`

`install -s mvn:org.wso2.balana/org.wso2.balana/1.0.0.wso2v8`

`install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.xstream`

`install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.dom4j`

`install -s mvn:commons-pool/commons-pool`

`install -s mvn:commons-codec/commons-codec/1.6`
 
`install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-lang`

`install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-collections/3.2.1_3`

`install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.velocity/1.7_6`
 
`install -s mvn:org.apache.httpcomponents/httpcore-osgi/4.2.5`

`install -s mvn:org.apache.httpcomponents/httpclient-osgi/4.2.5`

`install -s mvn:org.apache.commons/com.springsource.org.apache.commons.dbcp/1.2.2.osgi`
 
`install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-io`
 
`install -s mvn:org.osgi/org.osgi.enterprise/4.2.0`

`install -s mvn:com.h2database/h2/1.3.174`

`install -s mvn:com.mysql.jdbc/com.springsource.com.mysql.jdbc`
 
`install -s mvn:org.apache.commons/commons-math3/3.2`
 
`features:install camel-cxf`

`features:install camel-saxon`

`features:install camel-test`

`features:install camel-mail`

`features:install spring-jdbc`
 
`install -s mvn:org.ojbc.bundles.utilities/h2-mock-database`
 
`install -s mvn:org.ojbc.bundles.shared/ojb-resources-common`
 
`install -s mvn:org.ojbc.bundles.shared/ojb-osgi-common`

`install -s mvn:org.ojbc.bundles.shared/ojb-common`

`install -s mvn:org.ojbc.bundles.shared/ojb-camel-common`

`install -s mvn:org.ojbc.bundles.shared/ojb-fedquery-common`
 
`install -s mvn:org.ojbc.bundles.intermediaries/subscription-notification-service-intermediary-common`

`install -s mvn:org.ojbc.bundles.intermediaries.sn/subscription-notification-service-intermediary-hawaii`

`install -s mvn:org.ojbc.bundles.intermediaries/subscription-notification-service-intermediary`
  
copy cfg file to etc directory
 
Warrants

`install -s mvn:org.ojbc.bundles.intermediaries/person-query-service-warrants-intermediary-hawaii`

`install -s mvn:org.ojbc.bundles.intermediaries/person-query-service-warrants-intermediary`
 
Criminal History

`install -s mvn:org.ojbc.bundles.intermediaries/person-query-service-criminal-history-intermediary-hawaii`

`install -s mvn:org.ojbc.bundles.intermediaries/person-query-service-criminal-history-intermediary`
 
`install -s mvn:org.ojbc.bundles.adapters/static-mock-adapter-osgi`

`install -s mvn:org.ojbc.bundles.adapters/static-mock-adapter `
 
Entity Resolution

`install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.guava/11_1`

`install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.jaxen/1.1.4_2`

`install -s mvn:gov.nij.bundles.shared/Entity_Resolution_Resources`

`install -s mvn:gov.nij.bundles.intermediaries/Entity_Resolution_Service_Intermediary_OSGi`

`install -s mvn:gov.nij.bundles.intermediaries/Entity_Resolution_Service_Intermediary`

`install -s mvn:org.ojbc.bundles.intermediaries/firearm-registration-query-request-service-intermediary`

`install -s mvn:org.ojbc.bundles.intermediaries/incident-report-request-service-intermediary`
 
`install -s mvn:org.ojbc.bundles.intermediaries/person-search-request-service-intermediary`


***

Increase the jvm memory of karaf, in karaf-home/bin/setenv add to the file

`export JAVA_MIN_MEM=256M `

`export JAVA_MAX_MEM=1024M`

`export JAVA_PERM_MEM=128M `

`export JAVA_MAX_PERM_MEM=512M `
 

***


Create a file: [karaf-home]/etc/ojbc.context.services.cfg, with the contents below:

placeholder-service-names=org.ojbc.bundles.intermediaries.person-query-service-criminal-history-intermediary-context,org.ojbc.bundles.intermediaries.person-query-service-warrants-intermediary-context,org.ojbc.bundles.intermediaries.person-search-request-service-intermediary-context,org.ojbc.bundles.intermediaries.firearm-registration-query-request-service-intermediary-context,org.ojbc.bundles.intermediaries.incident-report-request-service-intermediary-context,org.ojbc.bundles.intermediaries.subscription-notification-service-intermediary-context,org.ojbc.bundles.intermediaries.vehicle-search-request-service-intermediary-context,org.ojbc.bundles.intermediaries.firearms-search-request-service-intermediary-context,org.ojbc.bundles.intermediaries.incident-search-request-service-intermediary-context,org.ojbc.bundles.intermediaries.juvenile-history-service-intermediary-context
