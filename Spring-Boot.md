Why isn't a website a webservice? Because html may not be the format all clients will understand.  
Why jar ismt a possible option? Because clients may be .net or others (not Platform independent). If the jar is changed, it need to be consumed across board.  
Webservice: Interoperable machine-to-machine interaction over a network  
Terminologies:  
1. Request and response  
2. Service Provider  
3. Message Exchange Format (MEP)  


Characteristics of a web service:  
1. Interoperable  
2. Accessible over a network  

Problems with monolithic applications:  
1. Deployment complexity  - longer release cycle  
2. Tight coupling  - changes in one part can effect another
3. Scalability limitations  - whole app needs to be scaled only when the need is to scale up one specific part of the app
4. Technology lock in  - Upgrades are difficult. Staggered updates not possible (in comparison to microservices, where I can upgrade one microservices at a time)  

Characteristics  
1. It's important to define boundaries of a microservice  
2. Should be dynamically scalable independently  
3. Small well thought out deployable units  

snapshot versions should not be used. They're still in development by the core team.  

1. Annotations  
@RestController  
@RequestMapping(method="", path="/")  Shortcuts - @GetMapping, @PostMapping  
Anatomy - DispatcherServlet intercepts ALL requests. @ResponseBody and Jackson Http message converter converts bean to JSON  
Spring web starter project ensures all the needed dependencies are set up in order to run the services  
Path parameters - /users/{id}/todos/{name}  
@PathVariable String name  
For POST when we send the full json, use @RequestBody User user  
@Configuration - is a class that defines method level @Beans  

2. Best practice for POST requests is to return a status code as 201 and the url (location) to the newly created user in the response headers(hateos principle). Don't return the entire user object but return the location of the newly created user.  
```java
return ResponseEntity.created(location).build()
```
Error page - configure an exception. If object is null return an exception instead.  
On local, the spring-dev-tools dependency shows the stack trace on the error screen. spring-dev-tools is disabled in production so we don't get a whitelabe stack trace page in prod.  

3. Error handling  
Build your own custom exception handler that extends ResponseEntityExceptionHandler.  
Create method annotated by @ExceptionHandler(Exception.class), create own ErrorDetails object, customize http status code per exception (@ResponseStatus=404),   
Add a generic exception handler that handles all Exceptions and specific exception handlers that handles user defined exceptions.  All can be in same file.
Need to annotate the response handler class using @RestControllerAdvice (In general advices extends Spring's Components and binds themselves and are shared with all controllers).  

4. To include validations, include spring-validations-starter jar in the pom file. Then annotate the beans with validations (@Past(message=), @NotNull, @Size with custom message). Add @Valid @RequestBody User annotation

5. Swagger (2011) -> OpenAPI (2016) [springdoc-openapi]  Standard, language agnostic. Behind the scenes is json formatted.  
6. Content Negotiation - for xml response, add fasterxml jackson jar as a dependency and add Header: Accept:application/xml (or json) to receive xml or json response  
7. Internationalization need Accept-language=fr header to be set. Refer HelloWorldController. Retrieve messages from locale specific properties files.
8. API versioning - several approaches with their own pros and cons. Different companies uses different versioning approaches  
9. HATEOS  (Implementation approach (standard) HAL (JSON Hypertext application language) with Spring HATEOS (generates HAL responses with hyperlinks to resources)  
```java
@GetMapping("/users/{id}")
	public EntityModel<User> retrieveUser(@PathVariable int id) {
		User user = service.findOne(id);
			
		EntityModel<User> entityModel = EntityModel.of(user);
		
		WebMvcLinkBuilder link =  linkTo(methodOn(this.getClass()).retrieveAllUsers());
		entityModel.add(link.withRel("all-users"));
		
		return entityModel;
	}
```
10. How to ignore certian fields from being sent back in the response (say, a pwd field)?  
Static filtering - same fields ignored for ALL apis  
If we want to override a field name (name as in the java class versus what shows up as a response to the REST apis), add annotation @JSONProperty("test_name") to the field.  
Add @JSONIgnoreProperties(List of fields to ignore) at class level  
or @JSONIgnore at field level  
Dynamic filtering - different fields filtered for different apis  
@JSONFilter to class  
and use SimpleBeanPropertyFilter.filterOutAllExcept(list of fields to exclude) in the controller class - so different filters for different apis. 
The return type is ```MappingJacksonValue```

11. Spring actuator is like a dashboard which shows bean mappings, dependencies, cache, JVM properties, how many hits to urls etc.    

12. localhost:8080/h2-console  to access H2 database  

13. Spring JPA summary
@Entity
@Id
@GeneratedValue
UserRepository extends JPARepository
@ManyToOne(Fetch=lazy)  
@OneToMany(mappedBy="user")  
@ManyToOne(fetchType=eager/lazy)
@JsonIgnore  

// The below is the column name for this field (_if the column name is different from the java attribute name_)
@Column(name="currency_from")  
private String from; 

JPA repository provides several out of the box methods such as findAll(),  in case a custom method is required, provide the method name such as "findBy..." and the underlying JPA provider will implement the method.  
```java
public interface CurrencyExchangeRepository extends JpaRepository<CurrencyExchange, Long> {
	CurrencyExchange findByFromAndTo(String from, String to);
}
```
14. Spring Security  
Add the started jar in the POM file, that will create a login page for the GETS, need to add authentication headers during testing using POSTMAN. For Post requests, CSRF is enabled by default, need to disable that in our custom SpringSecurityConfiguration(HttpSecurity) method.  
