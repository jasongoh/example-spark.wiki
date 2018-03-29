Welcome to the example-spark wiki!

# Setup
Requires Spark, Hadoop, Java 8
## Spark
Download and install [Spark](https://spark.apache.org/downloads.html)
## Hadoop
- Download and install [Hadoop](https://hadoop.apache.org/releases.html)
- Set Hadoop environment variables
`HADOOP_HOME=<HADOOP_INSTALL_DIR>`

## Maven
Set maven compiler version
```xml
<plugin>
 	<groupId>org.apache.maven.plugins</groupId>
 	<artifactId>maven-compiler-plugin</artifactId>
 	<version>3.7.0</version>
 	<configuration>
 		<source>1.8</source>
 		<target>1.8</target>
 	</configuration>
 </plugin>
```
Spark dependency
```xml
<dependency>
 	<groupId>org.apache.spark</groupId>
 	<artifactId>spark-sql_2.11</artifactId>
 	<version>2.3.0</version>
</dependency>
```

## Eclipse

### JVM settings
If you get this error then set the JVM max heap size<br>
```
ERROR SparkContext: Error initializing SparkContext.
java.lang.IllegalArgumentException: System memory 259522560 must be at least 471859200. Please increase heap size using the --driver-memory option or spark.driver.memory in Spark configuration.
```
Run > Run Configurations... > Arguments > VM arguments and set max heapsize like `-Xmx512m`