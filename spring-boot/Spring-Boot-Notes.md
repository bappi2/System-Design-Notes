# Spring Boot Notes

Running notes from a Spring Boot video playlist (in Hindi; notes in English). New videos get added below.

---

## 01 — IoC Container, Beans & @SpringBootApplication

**Source:** Spring Boot playlist (Hindi): core concepts video, theory + code demo

> **Core message:** You stop creating objects yourself (`new Car()`). Spring's **IoC container** scans your base package, keeps every `@Component` class as a **bean**, and hands it to you with **`@Autowired`**. `@SpringBootApplication` sets all of this up.

### TL;DR

- **Inversion of Control (IoC):** object creation moves from you to Spring. You ask, Spring gives.
- **IoC container = ApplicationContext:** a "box" holding the objects (beans) of your project.
- It **scans** a package and keeps only classes annotated with **`@Component`**. A **bean** is just an object managed by the container.
- **`@Autowired`** on a field = **dependency injection** (field injection). One shared instance, no `new`.
- **`@SpringBootApplication`** = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`. Its package is the **base package**, and anything outside it isn't scanned.

### 1. IoC: let Spring create the objects

- Before: `Car c = new Car();`, so **you** create the object.
- With Spring: you **ask** the IoC container for the object and it gives it to you.
- Object creation is **externalized**, so control is **inverted**. Hence the name *Inversion of Control*.

### 2. The IoC container (ApplicationContext) holds your beans

- A **box** containing the objects of your project's classes. "IoC container" and "application context" are used **interchangeably**.
- It **scans** a given package (e.g. `com.xyz.app`), but only keeps **special** classes: those with **`@Component`**.
- `@Component` → "class is automatically registered as a Spring **bean**."
- **Bean** = an object in Spring's language. If the container has it, it's a bean.

**Annotations** (`@Something`) give **information** about whatever they're on: a **class, interface, method, or field**. What information depends on the annotation.

### 3. `@SpringBootApplication` does three jobs

The main class (the app's **entry point**, with the `main` method) has `@SpringBootApplication`, which combines:

| Annotation | What it does |
|---|---|
| `@ComponentScan` | Tells Spring to scan for beans (`@Component` classes), starting from this class's package |
| `@EnableAutoConfiguration` | Configures things automatically. E.g. add the MongoDB dependency in `pom.xml` + host/port/user/password in `application.properties`, and Spring Boot sets up the connection |
| `@Configuration` | Marks a class as providing configuration. Used with **`@Bean` on methods** to create beans (separate video later) |

### 4. Keep every class inside the base package

**The video's demo**

```mermaid
flowchart TD
    subgraph base["com.xyz.myfirstproject  (base package: scanned ✅)"]
        App["MyFirstProjectApplication<br/>@SpringBootApplication"]
        Car["Car<br/>@RestController"]
        Dog["Dog<br/>@Component"]
    end
    subgraph out["com.xyz.something  (outside: NOT scanned ❌)"]
        Dog2["Dog<br/>@Component"]
    end
    Car -- "@Autowired" --> Dog
```

- `Dog` in a **sibling package** (`com.xyz.something`) → app **fails to start**: *"Consider defining a bean of type … in your configuration."* `@Component` doesn't help, because it was never scanned.
- Move `Dog` into the base package → app starts (Tomcat on **8080**), and `localhost:8080/ok` returns `"something"`.
- `@RestController` also makes a bean: it's a **specialized `@Component`** with extra features (covered later).

### 5. `@Autowired` = dependency injection

```java
@RestController
public class Car {
    @Autowired
    private Dog dog;          // Spring injects the Dog bean, no "new Dog()"

    @GetMapping("/ok")
    public String ok() { return dog.fun(); }
}
```

- `Car` **depends on** `Dog`, and Spring **injects** it → **dependency injection**. On a field, it's **field injection**.
- Remove `@Autowired` → the app starts, but calling the API throws a **`NullPointerException`** (`dog` is null).
- `new Dog()` works too, but if 100 classes (Car, Bike, Truck…) each did that, you'd get 100 instances. With `@Autowired`, the container keeps **one** `Dog` and every class uses it.

### Quick-review questions

1. What does "Inversion of Control" mean?
2. What's the IoC container, and what's another name for it?
3. Which classes does the container keep when it scans a package?
4. What is a bean?
5. What can annotations be placed on, and what do they provide?
6. What three annotations make up `@SpringBootApplication`, and what does each do?
7. What happens if a `@Component` class is outside the base package?
8. What is `@Autowired` field injection, and what happens if you forget `@Autowired`?
9. Why use `@Autowired` instead of `new Dog()` in every class?
10. How is `@RestController` related to `@Component`?

<details>
<summary>Answers</summary>

1. You no longer create objects yourself; Spring creates them and gives them to you. Control of object creation is externalized (inverted).
2. A container ("box") holding your project's objects (beans). Also called the ApplicationContext.
3. Only classes annotated with `@Component` (or specializations like `@RestController`).
4. An object managed by the IoC container. Spring's word for an object.
5. Classes, interfaces, methods and fields. They provide information about whatever they annotate.
6. `@ComponentScan` (scan for beans from the main class's package), `@EnableAutoConfiguration` (automatic configuration, e.g. a DB connection from the dependency + properties), `@Configuration` (class provides configuration, usually beans via `@Bean` methods).
7. It isn't scanned, so no bean is created. The app fails to start: "Consider defining a bean of type … in your configuration."
8. Spring injects the bean into the field (dependency injection on a field). Without `@Autowired`, the field is null, so calling a method on it throws a `NullPointerException`.
9. The container keeps one shared instance that every class uses, instead of each class creating its own.
10. It's a specialized `@Component`: it also creates a bean, plus extra features (e.g. building APIs).

</details>
