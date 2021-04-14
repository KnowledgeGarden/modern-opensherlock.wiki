### Maven builds
Requires pom.xml files.
Requires that each dependency, if from the OpenSherlock project, must be _installed_ prior to use.
### Logging
One of the utilities in tq-support is a logging and tracing platform. This requires:
* a /logs directory in the project root
* a logger.properties file in /config
### Config
There must be a /config directory. It must include
* logger.properties
* one or more *.xml configuration files.
Those files are found in each of the dependency config folders. For instance, elasticsearch requires both provider-config.xml, and mappings.json 

### Building
In general, maven code to build is this
<pre>mvn clean install -DskipTests</pre>