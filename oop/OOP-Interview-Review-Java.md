# OOP Interview Review (Java)

Nov 11, 2026 · @MM

## Quick reference: the four pillars

| Pillar | One-line definition | Key Java tools |
| --- | --- | --- |
| Abstraction | Show only the essential details and hide internal complexity. | `abstract` classes, `interface` |
| Encapsulation | Bundle data and methods in a class, and restrict direct access with access modifiers. | `private` fields, getters/setters, validation |
| Inheritance | Create new classes from existing ones to reuse and extend functionality ("is-a"). | `extends`, `super`, `protected` |
| Polymorphism | Same interface, different implementations ("many forms"). | Overloading (compile time), `@Override` (runtime) |

## The four pillars in detail

### 1. Abstraction

Abstraction exposes only the essential features of an object to the outside world and hides how they are implemented. It answers *what* an object does, not *how*.

**Real-world example:** To turn on a TV, you press the power button on the remote. You don't need to know how the infrared signal is generated and processed.

**In Java:** use an `interface` or an `abstract` class. The caller depends on the contract, not the details.

```java
interface Vehicle {
    void start();                        // WHAT it does
}

class ElectricCar implements Vehicle {
    public void start() {
        checkBattery();                  // HOW it does it (hidden)
        System.out.println("Electric car: silent start");
    }
    private void checkBattery() { /* internal detail */ }
}

Vehicle v = new ElectricCar();
v.start();                               // caller only knows start()
```

### 2. Encapsulation

Encapsulation bundles data (fields) and the operations on it (methods) into one unit, the class. It also hides data: internal state is `private`, and outside code goes through controlled `public` methods.

**Benefit:** better data security and integrity, because the class enforces its own rules (invariants).

```java
class BankAccount {
    private double balance;              // hidden from outside

    public double getBalance() { return balance; }

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Deposit must be positive");
        balance += amount;
    }

    public void withdraw(double amount) {
        if (amount > balance) throw new IllegalStateException("Insufficient funds");
        balance -= amount;               // balance can never go negative
    }
}
```

**Abstraction vs encapsulation (common trick question):** abstraction is about *design* (which features to expose). Encapsulation is about *implementation* (how the data is protected).

### 3. Inheritance

Inheritance lets a child class (subclass) acquire the fields and methods of a parent class (superclass). It models an "is-a" relationship.

**Benefits:**

- Promotes code reuse
- Supports customizing and extending existing behavior

**Example:** a `Car` class can inherit from `Vehicle` and gain its `speed` field and `start()` method automatically.

```java
class Vehicle {
    protected int speed;
    void start() { System.out.println("Vehicle starting"); }
}

class Car extends Vehicle {
    void honk() { System.out.println("Beep!"); }   // extends

    @Override
    void start() {                                  // customizes
        super.start();                              // reuses parent code
        System.out.println("Car ready, speed = " + speed);
    }
}
```

**Watch out:** Java allows only one parent class (`extends`), and deep hierarchies become fragile. Prefer composition when the relationship is "has-a".

### 4. Polymorphism

Polymorphism means "many forms" (Greek *poly* = many, *morph* = form). The same operation behaves differently depending on the object.

**Example:** a `draw()` method in a `Shape` base class has different implementations in `Circle`, `Rectangle` and `Triangle`.

It comes in two kinds:

| Kind | Also called | How | Resolved |
| --- | --- | --- | --- |
| Compile-time | Static, overloading | Same method name, different parameters, in one class | By the compiler |
| Runtime | Dynamic, overriding | Subclass redefines a parent method with the same signature | By the JVM, from the actual object type |

```java
// Compile-time: overloading
class Calculator {
    int add(int a, int b)          { return a + b; }
    double add(double a, double b) { return a + b; }
    int add(int a, int b, int c)   { return a + b + c; }
}

// Runtime: overriding
class Animal { void speak() { System.out.println("Some sound"); } }
class Dog extends Animal { @Override void speak() { System.out.println("Woof"); } }
class Cat extends Animal { @Override void speak() { System.out.println("Meow"); } }

List<Animal> animals = List.of(new Dog(), new Cat(), new Animal());
for (Animal a : animals) a.speak();   // Woof, Meow, Some sound
```

**Interview line:** one loop, one method call, three behaviors. The JVM picks the method from the real object, not the variable type.

## Before and after: all four pillars in one example

The same shape-area program, first written procedurally, then rewritten with OOP.

**Before: procedural approach**

```java
public class ShapeApp {
    public static void main(String[] args) {
        String shapeType1 = "Circle";
        double radius = 5;

        String shapeType2 = "Rectangle";
        double width = 4;
        double height = 6;

        // Calculating area manually for each type
        double circleArea = Math.PI * radius * radius;
        double rectangleArea = width * height;

        System.out.println(shapeType1 + " area: " + circleArea);
        System.out.println(shapeType2 + " area: " + rectangleArea);
    }
}
```

Problems: every new shape means new variables and new formula code in `main`, nothing stops invalid values, and shapes can't be handled uniformly.

**After: OOP applied**

```java
// 1. Abstraction – Shape defines the essential behavior.
abstract class Shape {
    public abstract double calculateArea();
}

// 2. Encapsulation – Fields are private; access through constructor.
class Circle extends Shape {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

class Rectangle extends Shape {
    private double width;
    private double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public double calculateArea() {
        return width * height;
    }
}

// 3. Inheritance – Circle and Rectangle extend Shape.
// 4. Polymorphism – Uniform handling of different shapes.
public class ShapeApp {
    public static void main(String[] args) {
        Shape[] shapes = {
            new Circle(5),
            new Rectangle(4, 6)
        };

        for (Shape shape : shapes) {
            System.out.println(shape.getClass().getSimpleName()
                + " area: " + shape.calculateArea());
        }
    }
}
```

**Where each pillar appears:**

| Pillar | In this example |
| --- | --- |
| Abstraction | `Shape` declares `calculateArea()` without revealing how each shape computes it. |
| Encapsulation | `radius`, `width` and `height` are `private`, so access is controlled. |
| Inheritance | `Circle` and `Rectangle` reuse the structure of `Shape`. |
| Polymorphism | `calculateArea()` behaves differently depending on the actual object type. |

**Bonus point to mention:** adding a `Triangle` now means writing one new class. The loop in `main` doesn't change, which is the Open/Closed principle in action.

## Common follow-up questions

### Abstract class vs interface

|  | Abstract class | Interface |
| --- | --- | --- |
| State (fields) | Yes | Only constants |
| Constructors | Yes | No |
| How many per class | One (`extends`) | Many (`implements`) |
| Methods | Abstract and concrete | Abstract, plus `default`/`static` (Java 8+) |
| Use when | "Is-a" with shared code | "Can-do" capability or contract |

```java
abstract class Shape {
    protected final String color;                 // state
    Shape(String color) { this.color = color; }   // constructor
    abstract double area();                       // must be implemented
    void describe() {                             // shared code
        System.out.printf("%s shape, area %.2f%n", color, area());
    }
}

interface Drawable  { void draw(); }
interface Resizable { void resize(double factor); }

class Circle extends Shape implements Drawable, Resizable {
    private double radius;
    Circle(String color, double radius) { super(color); this.radius = radius; }
    double area() { return Math.PI * radius * radius; }
    public void draw() { System.out.println("Drawing a circle"); }
    public void resize(double factor) { radius *= factor; }
}
```

### Composition vs inheritance

Composition is a "has-a" relationship: a class holds another object and delegates work to it. Prefer it over inheritance because it is more flexible, less coupled and easier to test.

```java
interface Engine { void start(); }

class PetrolEngine implements Engine {
    public void start() { System.out.println("Petrol engine roars"); }
}

class ElectricEngine implements Engine {
    public void start() { System.out.println("Electric engine hums"); }
}

class Car {
    private final Engine engine;                  // Car HAS an Engine
    Car(Engine engine) { this.engine = engine; }  // injected, so easy to swap or mock
    void drive() {
        engine.start();                           // delegates to Engine
        System.out.println("Car is driving");
    }
}

new Car(new PetrolEngine()).drive();
new Car(new ElectricEngine()).drive();   // same Car class, different behavior
```

**How to explain it:** a car isn't an engine, so `Car` shouldn't extend `Engine`. It holds one, and you can swap the engine without touching `Car`.

### Overloading vs overriding

|  | Overloading | Overriding |
| --- | --- | --- |
| Where | Same class | Parent and child class |
| Signature | Same name, different parameters | Same name and parameters |
| Resolved | Compile time | Runtime |
| Annotation | None | `@Override` |

### The diamond problem

With multiple inheritance, a class could inherit the same method from two parents and not know which to use. Java blocks this for classes (one `extends` only). With interfaces that share a `default` method, the class must resolve the conflict itself.

```java
interface Flyer   { default String move() { return "fly"; } }
interface Swimmer { default String move() { return "swim"; } }

class Duck implements Flyer, Swimmer {
    @Override
    public String move() {                        // compile error without this
        return Flyer.super.move() + " and " + Swimmer.super.move();
    }
}
```

### Quick definitions

- **Class vs object:** a class is the blueprint, and an object is an instance of it (`new Dog()`).
- **Coupling:** how much classes depend on each other. Aim for low.
- **Cohesion:** how focused one class is on a single job. Aim for high.

## SOLID principles

| Letter | Principle | In one line |
| --- | --- | --- |
| S | Single Responsibility | A class has one reason to change. |
| O | Open/Closed | Open for extension, closed for modification. |
| L | Liskov Substitution | A subclass must work anywhere its parent works. |
| I | Interface Segregation | Many small interfaces beat one fat one. |
| D | Dependency Inversion | Depend on abstractions, not concrete classes. |

**S: Single Responsibility.** Bad: one `Invoice` class that calculates, saves to the database and sends emails. Good: split the jobs.

```java
class Invoice           { double amount; }
class InvoiceRepository { void save(Invoice i) { /* DB code */ } }
class InvoiceEmailer    { void send(Invoice i) { /* email code */ } }
```

**O: Open/Closed.** Bad: an `if (type.equals("CARD")) ... else if (type.equals("PAYPAL"))` chain you edit for every new method. Good: add a new class instead.

```java
interface PaymentMethod { void pay(double amount); }
class CreditCardPayment implements PaymentMethod {
    public void pay(double amt) { System.out.println("Paid $" + amt + " by card"); }
}
class PayPalPayment implements PaymentMethod {
    public void pay(double amt) { System.out.println("Paid $" + amt + " via PayPal"); }
}
class Checkout {                     // never changes when a new method is added
    void process(PaymentMethod method, double amt) { method.pay(amt); }
}
```

**L: Liskov Substitution.** Classic violation: `Square extends Rectangle`. Calling `setWidth()` on a square silently changes its height, so code written for rectangles breaks. Fix: make both independent implementations of a shared abstraction.

```java
interface Quadrilateral { double area(); }
record Rectangle(double width, double height) implements Quadrilateral {
    public double area() { return width * height; }
}
record Square(double side) implements Quadrilateral {
    public double area() { return side * side; }
}
```

**I: Interface Segregation.** Bad: `interface Worker { work(); eat(); }` forces a `Robot` to implement `eat()`. Good: split it.

```java
interface Workable { void work(); }
interface Eatable  { void eat(); }
class Human implements Workable, Eatable {
    public void work() { System.out.println("Human working"); }
    public void eat()  { System.out.println("Human eating"); }
}
class Robot implements Workable {    // no fake eat() needed
    public void work() { System.out.println("Robot working"); }
}
```

**D: Dependency Inversion.** Bad: `private EmailSender sender = new EmailSender();` hard-wires the class to email. Good: depend on an interface and inject it.

```java
interface MessageSender { void send(String msg); }
class EmailSender implements MessageSender {
    public void send(String msg) { System.out.println("Email: " + msg); }
}
class SmsSender implements MessageSender {
    public void send(String msg) { System.out.println("SMS: " + msg); }
}
class NotificationService {
    private final MessageSender sender;   // abstraction, injected
    NotificationService(MessageSender sender) { this.sender = sender; }
    void notifyUser(String msg) { sender.send(msg); }
}
```

## Interview tips

- Back every definition with a real-world example (TV remote, bank account, car and engine).
- Mention trade-offs. "Inheritance works here, but I'd prefer composition because..." signals seniority.
- For polymorphism, show the `for (Shape s : shapes)` loop. It's the fastest live demo.
- Be ready to design a small system (parking lot, library, ATM) and point out where each pillar appears.
- Know the trick questions: abstraction vs encapsulation, abstract class vs interface, overloading vs overriding.
