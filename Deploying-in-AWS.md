1. Choose an EC2 instance and MySQL RDS instance of your choice. Instantiate the instances.
2. Make sure both the instances are under the same security group in AWS.
3. Install tomcat in the EC2 instance.
4. Update the following properties in hapi.properties file.  
    -datasource.driver=com.mysql.cj.jdbc.Driver  
    -datasource.url=jdbc:mysql:{url of MySQL RDS server}  
    -datasource.username={username}  
    -datasource.password={password}  
    -hibernate.dialect=org.hibernate.dialect.MySQL5InnoDBDialect  
5. After updating the properties build the war using mvn clean install -DskipTests. We are skipping tests here as the tests 
   are configured to use the internal derby DB.
6. Rename the war to ROOT.war and deploy it in tomcat. Change tomcat port to 80 in server.xml.
7. You should be able to see the deployed war here: {EC2 instance URL}
 

