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
