# Creational Design Patterns

### Factory Method (Virtual Constructor)

**Factory Method** is a creational design pattern that provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created. It follows SOLID's S and O principles. It's easy to add new features but adds a little complexity.

#### Imagine This Scenario: A Pizza Shop

Think of a pizza shop. They have different types of pizzas like cheese pizza, pepperoni pizza, veggie pizza, etc. Instead of having one person (say, the cashier) who decides **how** each pizza is made and then makes it from scratch, they have different _pizza chefs_ who are specialized in making each type of pizza.

```csharp
using System;

namespace FactoryMethodPizzaExample
{
    // PRODUCT INTERFACE
    // All pizzas must follow this contract
    public interface IPizza
    {
        string Prepare();
    }

    // CONCRETE PRODUCTS
    class CheesePizza : IPizza
    {
        public string Prepare()
        {
            return "Preparing Cheese Pizza";
        }
    }

    class PepperoniPizza : IPizza
    {
        public string Prepare()
        {
            return "Preparing Pepperoni Pizza";
        }
    }

    // CREATOR
    abstract class PizzaStore
    {
        // Factory Method (Virtual Constructor)
        public abstract IPizza CreatePizza();

        // Business logic that uses the product
        public string OrderPizza()
        {
            IPizza pizza = CreatePizza();
            return "PizzaStore: " + pizza.Prepare();
        }
    }

    // CONCRETE CREATORS
    class CheesePizzaStore : PizzaStore
    {
        public override IPizza CreatePizza()
        {
            return new CheesePizza();
        }
    }

    class PepperoniPizzaStore : PizzaStore
    {
        public override IPizza CreatePizza()
        {
            return new PepperoniPizza();
        }
    }

    // CLIENT
    class Client
    {
        public void Main()
        {
            Console.WriteLine("Client: Ordering from Cheese Pizza Store");
            ClientCode(new CheesePizzaStore());

            Console.WriteLine();

            Console.WriteLine("Client: Ordering from Pepperoni Pizza Store");
            ClientCode(new PepperoniPizzaStore());
        }

        public void ClientCode(PizzaStore store)
        {
            // Client does NOT know which pizza is created
            Console.WriteLine(store.OrderPizza());
        }
    }

    // PROGRAM ENTRY POINT
    class Program
    {
        static void Main(string[] args)
        {
            new Client().Main();
        }
    }
}

```

### Abstract Factory

**Abstract Factory** is a creational design pattern that lets you produce families of related objects without specifying their concrete classes. Factory of factories. It creates **families of related objects**\
**without specifying their concrete classes.**

* Factory Method → _“Give me **a pizza**”_
* Abstract Factory → _“Give me **a whole pizza set** (pizza + dough + sauce) that all belong together”_

```csharp
using System;

namespace PizzaExample
{
    // =========================
    // ABSTRACT FACTORY
    // =========================
    // Declares methods for creating a family of related products
    public interface IPizzaFactory
    {
        IPizza CreatePizza();
        ISauce CreateSauce();
    }

    // =========================
    // CONCRETE FACTORIES
    // =========================

    // Italian family
    class ItalianPizzaFactory : IPizzaFactory
    {
        public IPizza CreatePizza()
        {
            return new ItalianPizza();
        }

        public ISauce CreateSauce()
        {
            return new TomatoSauce();
        }
    }

    // American family
    class AmericanPizzaFactory : IPizzaFactory
    {
        public IPizza CreatePizza()
        {
            return new AmericanPizza();
        }

        public ISauce CreateSauce()
        {
            return new BbqSauce();
        }
    }

    // =========================
    // ABSTRACT PRODUCTS
    // =========================

    public interface IPizza
    {
        string Bake();
    }

    public interface ISauce
    {
        string Add();
        string CombineWithPizza(IPizza pizza);
    }

    // =========================
    // ITALIAN PRODUCTS
    // =========================

    class ItalianPizza : IPizza
    {
        public string Bake()
        {
            return "Baking Italian Pizza 🍕";
        }
    }

    class TomatoSauce : ISauce
    {
        public string Add()
        {
            return "Adding Tomato Sauce 🍅";
        }

        // Works best with ItalianPizza
        public string CombineWithPizza(IPizza pizza)
        {
            return $"Tomato Sauce combined with ({pizza.Bake()})";
        }
    }

    // =========================
    // AMERICAN PRODUCTS
    // =========================

    class AmericanPizza : IPizza
    {
        public string Bake()
        {
            return "Baking American Pizza 🍕";
        }
    }

    class BbqSauce : ISauce
    {
        public string Add()
        {
            return "Adding BBQ Sauce 🍖";
        }

        // Works best with AmericanPizza
        public string CombineWithPizza(IPizza pizza)
        {
            return $"BBQ Sauce combined with ({pizza.Bake()})";
        }
    }

    // =========================
    // CLIENT
    // =========================

    class Client
    {
        public void Main()
        {
            Console.WriteLine("Client: Ordering Italian style pizza...");
            ClientCode(new ItalianPizzaFactory());

            Console.WriteLine();

            Console.WriteLine("Client: Ordering American style pizza...");
            ClientCode(new AmericanPizzaFactory());
        }

        public void ClientCode(IPizzaFactory factory)
        {
            var pizza = factory.CreatePizza();
            var sauce = factory.CreateSauce();

            Console.WriteLine(pizza.Bake());
            Console.WriteLine(sauce.Add());
            Console.WriteLine(sauce.CombineWithPizza(pizza));
        }
    }

    // =========================
    // PROGRAM
    // =========================

    class Program
    {
        static void Main(string[] args)
        {
            new Client().Main();
        }
    }
}

```

### Builder

**Builder** is a creational design pattern that lets you construct complex objects step by step. The pattern allows you to produce different types and representations of an object using the same construction code.

Instead of giving long parameters to constructor you divide the process.

[https://refactoring.guru/design-patterns/builder/csharp/example](https://refactoring.guru/design-patterns/builder/csharp/example)

### Prototype

**Prototype** is a creational design pattern that lets you copy existing objects without making your code dependent on their classes.

[https://refactoring.guru/design-patterns/prototype/csharp/example](https://refactoring.guru/design-patterns/prototype/csharp/example)

### Singleton

**Singleton** is a creational design pattern that lets you ensure that a class has only one instance, while providing a global access point to this instance.

```csharp
//not thread safe
public class SimpleSingleton
{
    private static SimpleSingleton _instance;

    private SimpleSingleton() { }

    public static SimpleSingleton Instance
    {
        get
        {
            if (_instance == null)
            {
                _instance = new SimpleSingleton();
            }
            return _instance;
        }
    }
}
```

```csharp
public class ThreadSafeSingleton
{
    private static ThreadSafeSingleton _instance;
    private static readonly object _lock = new object();

    private ThreadSafeSingleton() { }

    public static ThreadSafeSingleton Instance
    {
        get
        {
            lock (_lock)
            {
                if (_instance == null)
                {
                    _instance = new ThreadSafeSingleton();
                }
                return _instance;
            }
        }
    }
}

```
