# Generics
Conventions:  
```
T: Type
E: Element (in collections)
N: Number
K,V: Key value

Box<T>

T object;

public class GenericContainer<T> implements Container<T>

Bounded type parameters (regardless of whether it extends or implements we need to use the literal 'extends'
public class Box<T extends Number & Printable & Iterable>

Class may not be of generics type but can still support a constructor which is generic
class Box2 {
   public <T extends Number> Box2(T value) {

   }
// Here the above should be understood as a constructor and not a method.

}

Template for generic method types (this works even when there is no type declared at class level)
public <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.print(element + " ");
        }
        System.out.println();
}

Wildcards (?) at method level can be used only for read only cases. In cases, where, for example, we're adding to a collection we cannot use wildcards

Upper bound versus lowerbound. extends means upperbound and supper means lowerbound
public static void addNumbers(List<? extendsInteger> list) {
    list.add(10);
    list.add(20);
}
// Lowerbound (will except Integer and its superclasses, namely Number and Object
public static void addNumbers(List<? super Integer> list) {
    list.add(10);
    list.add(20);
}

List<? super Integer> li = Arrays.asList(1, new Object());
li.add(2); // Allowed

List<? extends Integer> li2 = Arrays.asList(1, 2, 5);
li2.add(2); // Not allowed

Type erasure - basically compiler erase all generics and uses the legacy pre  Java 8 code
Generic exception - cannot create MyException<T> because runtime need precise exception information and using type erasure, types are removed during compilation.
```
# Consumer, Supplier, Predicate and Functional interface

**Consumer **- Has input argument, but should not return anything.  
An object is taken as an input and some operation occurs on the object **without returning any result**  
**Predicate **- returns a boolean (method test)  In Java 8, filters use predicate  
```
list.stream().filter(t -> t % 2 == 0).forEach(t -> System.out.println("print  Even: " + t));
```
**Supplier **- No input argument, but should return something. Functional interface get() method. Example: Below uses a supplier if no match is found.  
```
List<String> list1 = Arrays.asList();
System.out.println(list1.stream().findAny().orElseGet(() -> "Hi viewers"));
```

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
The concept of Futures is similar to that of Promise in Javascript. A class should implement the Callable<return type of the call method> interface and implement the call() method - this call() method contains the potentially long running code. Submit to the executor. Response is a Future<return of call method>. When we call future.get() that halts the main() thread until the response is received from the call method. As soon as it's done, proceed to the next line in the main() method.  



