# Functional programming
The reason why (a, b) -> dosomething works is because the template class has only one method, so even the return keyword is not required if it is a single line response. Compact code.  
Lambdas can be used in cases of those interfaces with one unimplemented method  
Filter is a **lazy operation** meaning it is not executed until a **terminal operator** such as forEach is not executed.  


# Delete operation using FP
```java
users.removeIf(predicate)
```
# Optional
```java
Optional<User> optional = ...
// Now to retrieve back the User instance, we just do
User user = optional.get()


```

# File handling
try with resources means that Java takes care of releasing resources automatically (no need to add a finally block).  
```java
try(FileWriter fw = new FileWriter(fileName)) {

} catch(IOException ex) {

}

```

# Threads
Can be created by extending the Thread class and implementing the run() method.  
Can be created by implementing the Runnable interface using constructor based composition.  (use interface if the class is already extending some other class)  
Thread methods:  
1. t1.join() -> pauses the main thread until t1 completes and "joins" back the main() thread  
2. synchronized keyword  
3. sleep()  
```java
ExecutorService executor = Executors.newFixedThreadPool(6);
executor.submit();
executor.shutDown();
executor.shutDownNow();

```


