### Description

Design patterns are design level solutions for recurring problems that we software engineers come across often. IT's not code - repeat, X code. It is like a description on how to take these problems and design a solution.

Using these patterns is considered good practice, as the design of the solution is quite tried and tested, resulting in higher readability of the final code. Design patterns are quite often created for and used by opp languages, like Java. In which most of the examples from here on will be written.

### Types of design patterns
- Creational: These patterns are designed for class instantiation. They can be either class-creation patterns or object-creational patterns
- Structural: These patterns are designed with regard to class's structure and composition. The main goal of most of these patterns is to increase the functionality.
- Behavioral: These patterns are designed depending on how one class communicates with others.

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/92d53feb-75ee-4c55-9dd2-03d7c5a8cb11)

### Type 1 creational - the singleton Design pattern
The singleton design pattern is a creational pattern, whose objective is to create only one instance of a class and to provide only one global access point to the object. One commonly used example of such a class in Java is Calendar, where you cannot make an instance of that class. it also uses its getInstance() method to get the object to be used.
A class using the singleton design pattern will include 

![singleton](https://github.com/RychardGutierrez/designPatterns/assets/59939891/94f5fcda-4684-419b-9d3e-61e823783037)

- A private static variable, holding the only instance of the class.
- A private constructor, so it can not be instantiated anywhere else.
- A public static method, to return the single instance of the class

There are many different implementations of singleton design. Today, I'll be going through the implementations of:
- Eager instantiation
- Lazy instantiation
- Thread-safe instantiation

Eager Beaver

```
public class EagerSingleton {
	// create an instance of the class.
	private static EagerSingleton instance = new EagerSingleton();

	// private constructor, so it cannot be instantiated outside this class.
	private EagerSingleton() {  }

	// get the only instance of the object created.
	public static EagerSingleton getInstance() {
		return instance;
	}
}
```
This type of instantiation happens during class loading, as the instantiation of the variable isntance happens outside any method. This poses a hefty drawback if this class is not being used at all by the client app. The contingency plan, if this class is not being used, is the Lazy instantiation.

Lazy Days
There isn't much difference from the above implementation. The main differences are that the static variable is initially declared null, and is only instantiated within the getInstaces() method if and only if the instance variable remains null at the time of the check.

```
public class LazySingleton {
	// initialize the instance as null.
	private static LazySingleton instance = null;

	// private constructor, so it cannot be instantiated outside this class.
	private LazySingleton() {  }

	// check if the instance is null, and if so, create the object.
	public static LazySingleton getInstance() {
		if (instance == null) {
			instance = new LazySingleton();
		}
		return instance;
	}
}
```
This fixes one problem, but another one still exists. What if two different clients access the Singleton class at the same time, right to the millisecond? Well, they will check if the instance is null at the same time, and will for arch request by the wor clients

(Thread) Safety is Key
In Java the keyword synchronized is used on methods or objects to implement thread safety, so that only one thread will access a particular resource at one time.
The class instantiation is put within a synchronized block so that the method can only be accessed by one client at a given time.
```
public class ThreadSafeSingleton {
	// initialize the instance as null.
	private static ThreadSafeSingleton instance = null;

	// private constructor, so it cannot be instantiated outside this class.
	private ThreadSafeSingleton() {  }

	// check if the instance is null, within a synchronized block. If so, create the object
	public static ThreadSafeSingleton getInstance() {
		synchronized (ThreadSafeSingleton.class) { // important
			if (instance == null) {
				instance = new ThreadSafeSingleton();
			}
		}
		return instance;
	}
```
The overhead for the synchronized method is high, and reduces the performance of the whole operation.


***


### Type 2 Structural the decorator design pattern
I'm gonna give you a small scenario to give a better context as to why and where you should use the decorator pattern.
Say you own a coffe shop, and like any newbie, you start out with just two types of plain coffee, the house blend and dark roast. In your billing system, there was one class for the different coffee blends, which inherts the beverage abstract class. People actually start to come by and have your winderfull coffee. Then there are the coffee newb that, god forbid, want sugar or milk. Such a travesty for coffee.

Now you need to have those two add-ons as well, both to the menu and unfortunately on the billing system. Originally, your IT person will make a subclass for both coffees, one including sugar, the other milk. Then, since customers are always right, one says these dreaded words:

“Can I get a milk coffee, with sugar, please?”

???
There goes your billing system laughing in your face again. Well, back to the drawing board….

The IT person then adds milk coffee with sugar as another subclass to each parent coffee class. The rest of the month is smooth sailing, people lining up to have your coffee, you actually making money. ??

But wait, there’s more!

The world is against you once again. A competitor opens up across the street, with not just 4 types of coffee, but more than 10 add-ons as well!

You buy all those and more, to sell better coffee yourself, and just then remember that you forgot to update that dratted billing system. You quite possibly cannot make the infinite number of subclasses for any and all combinations of all the add-ons, with the new coffee blends too. Not to mention, the size of the final system.

Time to actually invest in a proper billing system. You find new IT personnel, who actually knows what they are doing and they say,

“Why, this will be so much easier and smaller if it used the decorator pattern.”

What on earth is that?
The decorator design pattern falls into the structural category, that deals with the actual structure of a class, whether is by inheritance, composition or both. The goal of this design is to modify an objects’ functionality at runtime. This is one of the many other design patterns that utilize abstract classes and interfaces with composition to get its desired result.

Let’s give Math a chance (shudder?) to bring this all into perspective.

Take 4 coffee blends and 10 add-ons. If we stuck to the generation of subclasses for each different combination of all the add-ons for one type of coffee. That’s:

(10–1)² = 9² = 81 subclasses

We subtract 1 from the 10, as you cannot combine one add-on with another of the same type, sugar with sugar sounds stupid. And that’s for just one coffee blend. Multiply that 81 by 4 and you get a whopping 324 different subclasses! Talk about all that coding…

Decorator design pattern class diagram
But with the decorator pattern, it will require only 16 classes in this scenario. Wanna bet?

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/9f54932d-8baf-45c7-9337-4a26b310a9df)


The class diagram to coffee

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/a52a22bc-a558-4cb0-baa0-ab4c10bb1821)

```
public abstract class Beverage {
	private String description;
    
	public Beverage(String description) {
		super();
		this.description = description;
	}
    
	public String getDescription() {
		return description;
	}
    
	public abstract double cost();
}

public class HouseBlend extends Beverage {
	public HouseBlend() {
		super(“House blend”);
	}

	@Override
	public double cost() {
		return 250;
	}
}

public class DarkRoast extends Beverage {
	public DarkRoast() {
		super(“Dark roast”);
	}

	@Override
	public double cost() {
		return 300;
	}
}

public abstract class AddOn extends Beverage {
	protected Beverage beverage;

	public AddOn(String description, Beverage bev) {
		super(description);
		this.beverage = bev;
	}

	public abstract String getDescription();
}

public class Sugar extends AddOn {
	public Sugar(Beverage bev) {
		super(“Sugar”, bev);
	}

	@Override
	public String getDescription() {
		return beverage.getDescription() + “ with Mocha”;
	}

	@Override
	public double cost() {
		return beverage.cost() + 50;
	}
}

public class Milk extends AddOn {
	public Milk(Beverage bev) {
		super(“Milk”, bev);
	}

	@Override
	public String getDescription() {
		return beverage.getDescription() + “ with Milk”;
	}

	@Override  public double cost() {
		return beverage.cost() + 100;
	}
}

public class CoffeeShop {
	public static void main(String[] args) {
		HouseBlend houseblend = new HouseBlend();
		System.out.println(houseblend.getDescription() + “: “ + houseblend.cost());

		Milk milkAddOn = new Milk(houseblend);
		System.out.println(milkAddOn.getDescription() + “: “ + milkAddOn.cost());

		Sugar sugarAddOn = new Sugar(milkAddOn);
		System.out.println(sugarAddOn.getDescription() + “: “ + sugarAddOn.cost());
	}
}
```

It works! We were able to add more than one add-on to a coffee blend and successfully update its final cost and description, without the need to make infinite subclasses for each add-on combination for all coffee blends.

***

### Type 3: Behavioral - The command design pattern

A behavioral design pattern focuses on how class and objects communicate with each other. The main focus of the command pattern is to inculcate a higher degree of loose coupling is to inculcate a higher degree of loose coupling between involved parties.

Coupling is the way that two or more classes that interact with each other, well, interact. The ideal scenario when these classes interact is that they do not depend heavily these classes interact is that they do not depend heavily on each other. That's loose coupling. So a better definition for loose coupling would be, classes that are interconnected making the least use of each other.
The need for this pattern arose when requests needed to be sent without consciously knowing what you are asking for or who the receiver is.
In this pattern, the involving class is decoupled from the class that actually performs an action. The involed class only has the callable method execute, which runs the necessary command, when the client requests it.
Let's take a basic real world example, ordering a meal at a fancy restaurant. As the flow goes, you give your order(command) to the waiter(invoker), who then hands it over to the chef(receiver), so you can get food Might sound simple... but a bit meh to code.

![image](https://github.com/RychardGutierrez/designPatterns/assets/59939891/76a0addb-4fe8-4cff-8756-6f54d036cee5)

The flow of operation on the techinical side is, you make a concrete command, which implements the Command interface, asking the receiver to complete an action, and send the command to the invoker. The invoker is the person that knows when to give this command. The chef is the only one who knows that to do when given the spefici command/order. So, when the execute method of the invoker is run, it, in turn, causes the command objects' execute method to run on the receiver, this completing necessary actions.

What we need to implement is 
- An interface command
- A class order that implements Command interface
- A class waiter(invoker)
- A class chef(receiver)

```
public class Chef {
	public void cookPasta() {
		System.out.println(“Chef is cooking Chicken Alfredo…”);
	}

	public void bakeCake() {
		System.out.println(“Chef is baking Chocolate Fudge Cake…”);
	}
}

public interface Command {
	public abstract void execute();
}

public class Order implements Command {
	private Chef chef;
	private String food;

	public Order(Chef chef, String food) {
		this.chef = chef;
		this.food = food;
	}

	@Override
	public void execute() {
		if (this.food.equals(“Pasta”)) {
			this.chef.cookPasta();
		} else {
			this.chef.bakeCake();
		}
	}
}

public class Waiter {
	private Order order;

	public Waiter(Order ord) {
		this.order = ord;
	}

	public void execute() {
		this.order.execute();
	}
}

public class Client {
	public static void main(String[] args) {
		Chef chef = new Chef();
        
		Order order = new Order(chef, “Pasta”);
		Waiter waiter = new Waiter(order);
		waiter.execute();

		order = new Order(chef, “Cake”);
		waiter = new Waiter(order);
		waiter.execute();
	}
}
```

### Quick recap
- What a design pattern really is.
- The different types of design patterns and why they are different
- One basic or common design pattern for each type.