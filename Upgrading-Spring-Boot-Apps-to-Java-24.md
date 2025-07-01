Below are the steps outlined to upgrade a Spring Boot application to Java 24.

**NOTE: The version numbers here are updated as of time of writing (07/01/2025) and may be subject to change**

# Current Version Numbers for Dependencies

- spring-boot-version: 3.5.3
- spring-web: 6.1.2
- java-version: 24
- log4j-version: 2.24.3
- junit-jupiter-engine-version: 5.13.2
- junit-vintage-engine-version: 5.13.2
- junit-platform-launcher-version: 1.13.2
- commons-logging-version: 1.3.5
- commons-dbcp2-version: 2.13.0
- maven-compiler-plugin: 3.14.0
- maven-bundle-plugin: 6.0.0
- slf4j-version: 2.24.3
- commons.lang3.version: 3.17.0
- commons.text.version: 1.13.1
- wss4j-version: 4.0.0
- apache-commons-codec-version: 1.18.0
- cxf-version: 4.1.2
- httpcomponents.version: 5.5
- saxon-version: 12.7
- xmlunit.version: 2.10.3
- jakarta.mail.version: 2.0.1
- joda.time.version: 2.14.0
- ojb-common-version: [6.0.0,)

# Step 1: Update the pom.xml

Using the dependency versions outlined above, update all of the version numbers for any dependency listed in the list above. 

At the top of the pom.xml file up the major version by one to show the upgrade to Java 24, for example:

```
<version>5.0.15</version>
```

becomes 

```
<version>6.0.0</version>
```

Add this dependency and version definition if it is not present:

```
<dependency>
   <groupId>joda-time</groupId>
   <artifactId>joda-time</artifactId>
   <version>${joda.time.version}</version>
</dependency>
```

There a few things to remove from this file if they are present as well, remove the following if it is present anywhere in the pom.xml file:

```
Versions:

<osgi-core-version>1.4.0</osgi-core-version>
<maven-bundle-plugin-version>2.4.0</maven-bundle-plugin-version>

Dependencies:

<dependency>
    <groupId>org.apache.felix</groupId>
    <artifactId>org.osgi.core</artifactId>
    <version>${osgi-core-version}</version>Add commentMore actions
    <scope>provided</scope>
</dependency>

Plugins:

<plugin>
    <groupId>org.apache.felix</groupId>
    <artifactId>maven-bundle-plugin</artifactId>
    <version>${maven-bundle-plugin-version}</version>
    <extensions>true</extensions>
    <configuration>
        <instructions>
            <Export-Package>org.ojbc.util.*</Export-Package>
        </instructions>
    </configuration>
</plugin>
```