1. SOLID principles - Revise
1. What is Spring context?  
2. ApplicationContext.getBean("beanClassNameinLowerCase"). We do not instantiate a new class manually. 
4. Types of dependency injections:  
   1. Class properties  (least preferred)  
   2. Setters  (used to be preferred before)  
   3. Constructors (most preferred)  
5. Concept of IoC (Inversion of Control)  
   Dependencies injected by runtime. Allows Spring framework to compose the application by controlling which dependency is injected. Ex: H2 database or MySQL database  
6. DI and IoC are not one and the same and are often confused.  DI refers to composition of classes.  
7. Annotations such as @Component, @Service, @Controller are various ways to segregate the functionalities. For Spring, internally they are the same and just means they are managed components.  
8. @Autowired is required for setter injection. @Autowired is optional for constructor injection because in the absence of any other mechanism of instantiation (apart from a constructor, well constructor is the only way to instantiate).   
9. Constuctor injection needs a qualifier like (@Qualifier("constructorGreetingService") GreetingService greetingService) even when not using @autowired.  
10. If there are multiple beans implementing an interface, we can designate one bean as @Primary and that would take precedence overall. So no need to add qualifier in the constructor style injection.  
## 11. @Profile
Annotate on the bean with the profile name and make an entry in application.properties  

## Stereotypes
Top Level @Component  
@Controller (Spring MVC Controller), @Repository, @Service (one good design is for service to not have any state)   
@RestController  (extends Controller and adds @ResponseBody)  

## @Configuration refactoring  
@Bean for getInterface method (name of the bean is by default, the method name, however, that can be overridden by using the name attribute. That may be necessary if we need to return the same bean name for different classes).

## @ComponentScan(basePackage="a.b.c")

## XML configuration
spring-config.xml and use @Importresourse(path="")  

## Spring bean scopes
Singleton  - only one instance created and reused  (is the default scope used 99% of the times. Use @Scope(ConfigurationBeanFactory.SingletonBean annotation)  
Prototype  - every new invocation creates a brand new bean  
Request  (web only)  
Session  (web only)  
@Bean above a method means that spring creates a bean (within the Spring context)  

## Properties injection
```
Classlevel @PropertySource("classpath:xyz.properties)
FakeDataSource(@Value(${data.user}) // Uses spring expression language
```
If we add those properties to application.properties and use Spring boot, we don't have to specify the application.properties file anywhere. Spring Boot will look those up and inject for us.  
We can create multiple properties file by each environment say, application-dev.properties, application-qa.properties etc. set different properties values and then specifiy in application.properties, spring.profiles.active=qa(or dev) to indicate which one to pick up. Add environment specific properties to environment specific files, add global properties to application.properties.

## Bean instantiation
```java
ctx.getBean(CustomerService.class)  or  
(CustomerService) ctx.getBean("customerService")  
Think of Spring Boot as a wrapper around the Spring framework

```

## Notes on yml files
General structure: 
```yml 
spring:
  profiles: 
     active: dev
data:
  user: person1
```
We can have unique yml files per environment or add all configurations inside of the same yml file wherein --- is used to separate those environment specific properties (--- is a yml pseudosyntax).  

## Properties binding  
Instead of using @Value, we can create a configuration class by annotating the class as below:  
```java
@Configuration
@ConfigurationProperties("data")  
```
So what this is going to do is set all the properties defined in this class from "data.<suffix>" as specified in the yml (or properties) file as long as attribute names in the java configuration class and the properties name in the config files match up. 

The problem with above approach is the setters, the values can be mutated later on. So for a purist's version we have constructor based properties binding wherein we declare the attributes as final, so from the constructs of Java, setters shall fail. So we just add getters to the class and use constuctor to initiatilze the properties (on application startup). The following annotations sets that up: 
```java
@ConstructorBinding
@ConfigurationProperties("data")  
// Declare fields as final so setters cannot modify the values  
```


