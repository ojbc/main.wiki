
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


***

Runtime sample:

[  50] [Active     ] [            ] [       ] [   80] Jackson-core (2.1.5)
[  51] [Active     ] [            ] [       ] [   80] Jackson-annotations (2.1.5)
[  52] [Active     ] [            ] [       ] [   80] jackson-databind (2.1.5)
[  53] [Active     ] [            ] [       ] [   80] org.wso2.balana (1.0.0.wso2v8)
[  54] [Active     ] [            ] [       ] [   80] Apache ServiceMix :: Bundles :: dom4j (1.6.1.5)
[  55] [Active     ] [            ] [       ] [   80] Commons Pool (1.6.0)
[  56] [Active     ] [            ] [       ] [   80] Commons Codec (1.6.0)
[  57] [Active     ] [            ] [       ] [   80] Apache ServiceMix :: Bundles :: commons-lang (2.4.0.6)
[  58] [Active     ] [            ] [       ] [   80] Apache ServiceMix :: Bundles :: commons-collections (3.2.1.3)
[  59] [Active     ] [            ] [       ] [   80] Apache ServiceMix :: Bundles :: velocity (1.7.0.6)
[  60] [Active     ] [            ] [       ] [   80] Apache Apache HttpCore OSGi bundle (4.2.5)
[  61] [Active     ] [            ] [       ] [   80] Apache HttpClient OSGi bundle (4.2.5)
[  62] [Active     ] [            ] [       ] [   80] Apache Commons Database Connection Pool (1.2.2.osgi)
[  63] [Active     ] [            ] [       ] [   80] Apache ServiceMix :: Bundles :: commons-io (1.4.0.3)
[  64] [Active     ] [            ] [       ] [   80] osgi.enterprise (4.2.0.201003190513)
[  65] [Active     ] [            ] [       ] [   80] H2 Database Engine (1.3.174)
[  66] [Active     ] [            ] [       ] [   80] MySQL AB's JDBC Driver for MySQL (5.1.6)
[  67] [Active     ] [            ] [       ] [   80] Commons Math (3.2.0)
[  88] [Active     ] [            ] [       ] [   50] camel-core (2.10.7)
[  89] [Active     ] [Created     ] [       ] [   50] camel-karaf-commands (2.10.7)
[  90] [Active     ] [            ] [       ] [   50] geronimo-jta_1.1_spec (1.1.1)
[  91] [Active     ] [            ] [       ] [   50] camel-spring (2.10.7)
[ 173] [Active     ] [            ] [       ] [   50] Apache CXF Compatibility Bundle Jar (2.6.9)
[ 174] [Active     ] [            ] [       ] [   50] camel-cxf-transport (2.10.7)
[ 175] [Active     ] [Created     ] [       ] [   50] camel-cxf (2.10.7)
[ 176] [Active     ] [            ] [       ] [   50] Apache ServiceMix :: Bundles :: saxon9he (9.3.0.11_2)
[ 177] [Active     ] [            ] [       ] [   50] camel-saxon (2.10.7)
[ 178] [Active     ] [            ] [       ] [   50] Apache ServiceMix :: Bundles :: junit (4.10.0.1)
[ 179] [Active     ] [            ] [       ] [   50] camel-test (2.10.7)
[ 180] [Active     ] [            ] [       ] [   50] JavaMail API (compat) (1.4.7)
[ 181] [Active     ] [            ] [       ] [   50] camel-mail (2.10.7)
[ 183] [Active     ] [            ] [Started] [   80] H2 Instance containing mock versions of all databases needed for testing/demos (1.0.1)
[ 184] [Active     ] [            ] [       ] [   80] OJB :: ojb-resources-common :: shared (1.0.0)
[ 185] [Active     ] [            ] [       ] [   80] OJB :: ojb-osgi-common :: Shared (1.0.0)
[ 186] [Active     ] [            ] [       ] [   80] OJB :: ojb-common :: Shared (2.0.4)
[ 187] [Active     ] [            ] [       ] [   80] OJB :: ojb-camel-common :: shared (1.0.0)
[ 188] [Active     ] [            ] [       ] [   80] OJB :: ojb-fedquery-common :: Shared (1.0.2)
[ 196] [Active     ] [            ] [Started] [   80] OJB :: person-query-service-warrants-intermediary :: intermediary (1.0.0)
[ 198] [Active     ] [            ] [Started] [   80] OJB :: person-query-service-criminal-history-intermediary :: intermediary (1.0.1)
[ 199] [Active     ] [            ] [       ] [   80] OJB :: static-mock-adapter-osgi :: adapter (1.0.15)
[ 200] [Active     ] [            ] [Started] [   80] OJB :: static-mock-adapter :: adapter (1.0.7)
[ 201] [Active     ] [            ] [       ] [   80] Apache ServiceMix :: Bundles :: guava (11.0.0.1)
[ 202] [Active     ] [            ] [       ] [   80] Apache ServiceMix :: Bundles :: jaxen (1.1.4.2)
[ 203] [Active     ] [            ] [       ] [   80] NIJ :: Entity_Resolution_Resources :: Shared (1.0.2)
[ 204] [Active     ] [            ] [       ] [   80] NIJ :: Entity_Resolution_Service_Intermediary_OSGi :: Intermediary (OSGi) (1.0.3)
[ 208] [Active     ] [            ] [Started] [   80] NIJ :: Entity_Resolution_Service :: Intermediary (1.0.3)
[ 210] [Active     ] [            ] [Started] [   80] OJB :: firearm-registration-query-request-service-intermediary :: intermediary (1.0.0)
[ 211] [Active     ] [            ] [Started] [   80] OJB :: incident-report-request-service-intermediary :: intermediary (1.0.1)
[ 212] [Active     ] [            ] [       ] [   80] Apache ServiceMix :: Bundles :: xstream (1.4.8.1)
[ 214] [Active     ] [            ] [Started] [   80] OJB :: person-search-request-service-intermediary :: intermediary (1.0.0)
[ 215] [Active     ] [            ] [Started] [   80] OJB :: vehicle-search-request-service-intermediary :: intermediary (1.0.1)
[ 216] [Active     ] [            ] [Started] [   80] OJB :: firearm-search-request-service-intermediary :: intermediary (1.0.1)
[ 217] [Active     ] [            ] [Started] [   80] OJB :: incident-search-request-service-intermediary :: intermediary (1.0.1)
[ 218] [Active     ] [            ] [Started] [   80] OJB :: juvenile-history-service-intermediary :: intermediary (1.0.0)
[ 219] [Active     ] [            ] [Started] [   80] OJB :: subscription-notification-service-intermediary :: intermediary (1.0.1)
[ 220] [Active     ] [            ] [       ] [   80] OJB :: subscription-notification-service-intermediary-common :: intermediary (1.0.1)