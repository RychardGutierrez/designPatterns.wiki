### Introduction


### Factory Pattern (Creation)
When we think of a factory in the real world we think of some laboratory that makes stuff. That is exactly what the factory pattern is when we translate it to code.

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/d4e7df16-6c2f-4396-b778-89138acd437b)


![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/30a8f44d-f9c1-422e-9e67-811936c00f57)

Pros
 - You avoid tight coupling between the creator and the concrete products
 - Single responsibility
 - Open/Close

Cons
 - The code may become more complicated since you need to introduce a lot of new subclasses to implement the pattern. The best-case scenario is when you're introducing the pattern into an existing hierarchy of creator classes. 

### Singleton Pattern (Creation)
The Singleton Pattern is a design pattern that ensures a class has only one instance while providing a global point of access to that instance. This pattern is particularly useful when you need to manage shared resources or data across multiple instances of a class. This blog post explore the Singleton Pattern, its benefits, and how to implement it in JavaScript.

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/8cd5d3ff-9841-4519-8852-e9e4400e3e87)


### Strategy Pattern (Behavioral)
The Strategy pattern is a behavioral design pattern that enables you to define a group (or family) of closely related algorithms (known as strategies). The strategy pattern allows you to swap strategies in and out for each other as needed at runtime.

Pros:
- You can swap algorithms used inside an object at runtime
- You can isolate the implementation details of an algorithm from the code that uses it.
- You can replace inheritance with composition
- open/close

Cons
- If you only have a couple of algorithms and they rarely change, there's no real reason to overcomplicate the program with new classes and interfaces that come along with the pattern.
- Clients must be aware of the differences between strategies to be able to select a proper one.
- A lot of modern programming languages have functional types support that lets you implement different version of an algorithm inside a set of anonymous functions. Then you could use these functions exactly as you'd have used the strategy objects but without bloating your code with extra classes and interfaces.


![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/afc2eeb6-592a-4c11-9a83-085a1d1f3ddb)

### Iterator Pattern (Behavioral)
The Iterator pattern is a pattern that allows you to effectively loop over collection of object. A common programming task is to traverse and manipulate a collection of objects. These collections may be stored as an array or perhaps something more complex, such as a tree or graph structure. In addition, you may need to access the items in the collection in a certain order such as, front to back, back to from depth first (as in tree searches), skip evenly numbered objects, etc.

The Iterator design pattern solves this problem by separating the collection of objects from the traversal of these objects by implementing a specialized 'Iterador'.


![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/6451c236-57ee-4063-a921-f3e3a1dc863a)

1. The Iterator interface declares the operations required for traversing a collection: fetching the next element, retrieving the current position, restarting iteration, etc
2. Contrete Iterators implement specific algorithms for traversing a collection. The iterator object should track the traversal progress on its own. This allows several iterators to traverse the same collection independently of each other.
3. The collection interface declares one or multiple methods for getting iterators compatible with the collection. Note that the return type of the methods must be declared as the iterator interface so that the concrete collections can return various kinds of iterators.
4. Concrete collections return new instances of a particular concrete interator class each time the client request ne. You might be wondering, where's the rest of the collection's code? Don't worry, it should be in the same class. It's just that these details aren't crucial to the actual pattern, so we're omitting them.
5. The client works with both collections and iterators via their interfaces. This way the client isn't coupled to concrete classes, allowing you to yse various collections and iterators with the same client code.

Pros and Const

Pros:
 - Single Responsibility. You can clean up the client code and the collections by extracting bulky traversal algorithms into separate classes.
 - Open/Close. You can impement new types of collections and iterators and pass them to existing code without breaking anything.
 - You can iterate over the same collection in parallel because each iterator object contains its own iteration state.
 - For the same reason, you can delay an iteration and continue it when needed.
 
Const:
 - Applying the pattern can be overkill if your app only works with simple collections
 - UYsing an iterator may be less efficient than going through elements of some specialized collections directly.

### Observer Pattern (Behavioral)
The Observer pattern is a design pattern that offers a subscription model in which objects(Known as 'observers') can subscribe to an event (known as a 'subject') and get notified when the event occurs(or when the subject sends a signal). This pattern is the cornerstone of event driven programming.

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/ea0cecc0-4984-436e-8fbe-8a3de9ce9e49)

Pros
- Open/close
- You can establish relations between objects at runtime
Cons
- Subscribes are notified in random order.


### Proxy Pattern (Structural)
It's a structural design pattern that lets you provide a substitute or placeholder for another object. A proxy controls access to the original object, allowing you to perform something either before or after the request gets through to the original object.

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/04807c87-e256-49bb-8520-97fd77c1fff1)

Pros

- You can control the service object without clients knowing about it.
- You can manage the lifecycle of the service object when clients don't care about it.
- The proxy works even if the service object isn't ready or is not available.
- Open/close

Cons

- The code may become more complicated since you need to introduce a lot of new classes.
- The response from the service might get delayed.

### Mediator (Intermediary, Controller) (Behavioral)

Mediator is a behavioral design pattern that lets you reduce chaotic dependencies between objects. The pattern restricts direct communications between the objects and forces them to collaborate only via a mediator object.

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/7e5c3bdc-6b3a-4988-ab66-41673bafd8de)

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/8e4147fa-1c98-4e6c-bfd5-83372fcbb91f)

Props
- Single Responsibility 
- Open/close
- You can reduce coupling between various components of a program
- You can reuse individual components more easily.

Cons
- Over time a mediator can evolve into a god object

### Visitor (Behavioral)
Visitor is a behavioral design pattern that lets you separate algorithms from the objects on which they operate.

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/7dfaf1f2-c2cf-47e6-a0ab-b20dd9f598fc)

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/81d0e7d4-8a1e-4a46-8f60-ffd507381e68)

Pros

- Open/Close
- Single Responsibility
- A visitor object can accumulate some useful information while working with various objects. This might be handy when you want to traverse some complex object structure, such as an object tree, and apply the visitor to each object of this structure.

Cons
- You need to update all visitors each time a class gets added to or removed from the element hierarchy
- Visitors might lack the necessary access to the private fields and methods of the elements that they're supposed to work with.

### Retry Pattern

The retry design pattern enables an app to handle temporary failures when it tries to connect to a service or network resource. It does this be repeatedly a failed operation. By retrying failed connections/requests, we can improve the overall stability of our app.

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/4dd2ea5d-a789-4f70-ae32-5cf7942285d6)

