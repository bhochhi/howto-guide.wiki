I am using [Apache Commons DBCP2](http://commons.apache.org/proper/commons-dbcp/) compliance with JDK 7 and jdbc 4.1. The dependencies are 

```
<dependency>
	<groupId>org.apache.commons</groupId>
	<artifactId>commons-dbcp2</artifactId>
	<version>2.1.1</version>
</dependency>
<dependency>
	<groupId>org.apache.commons</groupId>
	<artifactId>commons-pool2</artifactId>
	<version>2.4.2</version>
</dependency>
```
And xml configuration looks like:

```xml
<bean id="dataSource"
		class="org.apache.commons.dbcp2.BasicDataSource">
		<property name="driverClassName" value="com.microsoft.sqlserver.jdbc.SQLServerDriver" />
		<property name="url" value="jdbc:sqlserver://host:port;DatabaseName=dbName;" />
		<property name="username" value="username" />
		<property name="password" value="password" />
	</bean>	
```