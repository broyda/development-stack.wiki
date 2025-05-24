-Spring Cloud derives environment properties from a configuration server.  
Bootstrap process (runs before Spring startup)  

```java
@Component
@ConfigurationProperties("limits-service") // This is the prefix in application properties file

server.port=8888 // Configure port for this microservice
```
**@EnableConfigServer** annotation - publishes a config server  


```java
# Below line in any service connects to the config service  
spring.application.name=limits-service
spring.config.import=optional:configserver:http://localhost:8888   
spring.profiles.active=dev
spring.cloud.config.profile=qa // this one is ACTUALLY picked up!  
```
What the above will do is fetch the properties from **http://localhost:8888/limits-service/default** where:  
**http://localhost:8888** is the location of configuration server  
**limits-service** is the application name whose properties we want to fetch (should match name of limits-service.properties file in git) 
**default** - is the profile name  

In the project that has the properties files:  
limit-services.properties  
limit-services-dev.properties  
limit-services-qa.properties 

There are two separate dependencies - spring-config server and spring-config client  

If we launch two instances of the same microservices by specifying -DServer.port=8001 in the command line args, then that would override the port specified in the properties file.  