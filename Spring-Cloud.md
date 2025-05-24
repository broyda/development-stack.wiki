-Spring Cloud derives environment properties from a configuration server.  
Bootstrap process (runs before Spring startup)  

```java
@Component
**@ConfigurationProperties("limits-service") **// This is the prefix in application properties file

server.port=8888 // Configure port for this microservice
```
**@EnableConfigServer** annotation - publishes a config server  


```java
# Below line in any service connects to the config service  
spring.application.name=limits-service
spring.config.import=optional:configserver:http://localhost:8888   
```
What the above will do is fetch the properties from **http://localhost:8888/limits-service/default** where:  
**http://localhost:8888** is the location of configuration server  
**limits-service** is the application name whose properties we want to fetch (should match name of limits-service.properties file in git) 
**default** - is the profile name  

