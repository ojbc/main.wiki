Step 1) Update pom.xml to current dependencies, at the time of writing version numbers are:
- spring-boot-version: 2.5.2
- camel-version: 3.11.0
- cxf-version: 3.4.4
- cxf-boot-starter-version: 3.4.4
- spring-version: 5.3.8
- xmlunit-version: 1.6
- commons-lang-version: 3.12.0

Modify the version of the bundle at the top and change the "bundle" configuration to "war".

Update the version ranges of the OJB shared common bundles.

Next include these Spring Boot Dependencies before your `<dependencies>` tag:
       `<dependencyManagement>`
	  `<dependencies>`
	    `<dependency>`
	      `<groupId>org.springframework.boot</groupId>`
	      `<artifactId>spring-boot-dependencies</artifactId>`
	      `<version>${spring-boot-version}</version>`
	      `<type>pom</type>`
	      `<scope>import</scope>`
	    `</dependency>`
	    `<dependency>`
	      `<groupId>org.apache.camel.springboot</groupId>`
	      `<artifactId>camel-spring-boot-dependencies</artifactId>`
	      `<version>${camel-version}</version>`
	      `<type>pom</type>`
	      `<scope>import</scope>`
	    `</dependency>   `
	  `</dependencies>`
	`</dependencyManagement>`

Also include all these dependencies under your <dependencies> tag:
`<dependency>
	      <groupId>org.springframework.boot</groupId>
	      <artifactId>spring-boot-starter</artifactId>
	      <exclusions>
		        <exclusion>
		            <groupId>org.springframework.boot</groupId>
		            <artifactId>spring-boot-starter-logging</artifactId>
		        </exclusion>
		    </exclusions>
 	    </dependency>
		<dependency>
			<groupId>org.apache.camel</groupId>
			<artifactId>camel-saxon</artifactId>
	    </dependency>
	    <dependency>
	      <groupId>org.springframework.boot</groupId>
	      <artifactId>spring-boot-starter-web</artifactId>
	    </dependency>
	    <dependency>
	      <groupId>org.springframework.boot</groupId>
	      <artifactId>spring-boot-starter-undertow</artifactId>
	    </dependency>
	    <dependency>
	      <groupId>org.springframework.boot</groupId>
	      <artifactId>spring-boot-actuator</artifactId>
	    </dependency>
	    <!-- Camel -->
	    <dependency>
	        <groupId>org.apache.camel.springboot</groupId>
	        <artifactId>camel-spring-boot</artifactId>
	    </dependency>
	    <dependency>
	        <groupId>org.apache.camel.springboot</groupId>
	        <artifactId>camel-spring-boot-xml-starter</artifactId>
	    </dependency>
	    <dependency>
	        <groupId>org.apache.camel.springboot</groupId>
	        <artifactId>camel-spring-boot-starter</artifactId>
	    </dependency>
	    <dependency>
	        <groupId>org.apache.camel.springboot</groupId>
	        <artifactId>camel-stream-starter</artifactId>
	    </dependency>
	    <dependency>
	        <groupId>org.apache.camel</groupId>
	        <artifactId>camel-api</artifactId>
	    </dependency>    
	    <dependency>
	        <groupId>org.apache.camel</groupId>
	        <artifactId>camel-core-xml</artifactId>
	    </dependency>    
		<dependency>
		    <groupId>org.apache.cxf</groupId>
		    <artifactId>cxf-spring-boot-starter-jaxws</artifactId>			    
		    <version>${cxf-boot-starter-version}</version>
		</dependency>`

As well as:
<dependency>
		     <groupId>org.springframework.boot</groupId>
	        <artifactId>spring-boot-starter-test</artifactId>
	        <scope>test</scope>
	    </dependency>

		 <dependency>
	        <groupId>org.junit.jupiter</groupId>
	        <artifactId>junit-jupiter-engine</artifactId>
	        <scope>test</scope>
	    </dependency>
	    <!-- https://mvnrepository.com/artifact/org.junit.platform/junit-platform-launcher -->
	    <dependency>
	        <groupId>org.junit.platform</groupId>
	        <artifactId>junit-platform-launcher</artifactId>
	        <scope>test</scope>
	    </dependency>

	    <dependency>
	        <groupId>org.junit.vintage</groupId>
	        <artifactId>junit-vintage-engine</artifactId>
	        <scope>test</scope>
	    </dependency>

Common Dependencies to Modify:
- camel-quartz2 to camel-quartz
- camel-http4 to camel-http
- camel-test-spring3 to camel-test-spring-junit5
- commons-lang to commons-lang3 (artifactID is also now org.apache.commons)

Delete all versions in dependencies where there is a yellow error, and delete the log4j dependency.

Under the `<plugins>` tab include this block:
`<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-war-plugin</artifactId>
				<version>3.2.2</version>
				<configuration>
					<failOnMissingWebXml>false</failOnMissingWebXml>
				</configuration>
	  		</plugin>`


As well as `<finalName>${artifactId}</finalName>`


