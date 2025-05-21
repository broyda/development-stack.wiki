Characteristics of a web service:  
1. Interoperable  
2. Accessible over a network  

Problems with monolithic applications:  
1. Deployment complexity  - longer release cycle  
2. Tight coupling  
3. Scalability limitations  
4. Technology lock in  

Characteristics  
1. It's important to define boundaries of a microservice  

snapshot versions should not be used. They're still in development by the core team.  

1. Annotations  
@RestController  
@RequestMapping(method="", path="/")  Shortcuts - @GetMapping, @PostMapping  
Anatomy - DispatcherServlet intercepts ALL requests. @ResponseBody and Jackson Http message converter converts bean to JSON  
Spring web starter project ensures all the needed dependencies are set up in order to run the services  
Path parameters - /users/{id}/todos/{name}  
@PathVariable String name  

2. Best practice for POST requests is to return a status code as 201 and the url (location) to the newly created user (hateos principle). Don't return the entire user object but return the location of the newly created user.  
```java
return ResponseEntity.created(location).build()
```
Error page - configure an exception. If object is null return an exception instead.  
On local, the spring-dev-tools dependency shows the stack trace on the error screen. spring-dev-tools is disabled in production so we don't get a whitelabe stack trace page in prod.  

3. Error handling  
Build your own custom exception handler that extends ResponseEntityExceptionHandler.  
Create method annotated by @ExceptionHandler(Exception.class), create own ErrorDetails object, customize http status code per exception, add a generic exception handler that handles all Exceptions and specific exception handlers that handles user defined exceptions.  
Need to annotate the response handler class using @RestControllerAdvice (In general advices extends Spring's Components and binds themselves and are shared with all controllers).  
