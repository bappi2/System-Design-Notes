# Spring Boot Question & Answer — Javatechie

**Source:** [Javatechie](https://www.youtube.com/@Javatechie) — *Spring Boot Interview Mastery | Question & Answer Guide for Developers* (5 parts)

| Part | Questions |
|---|---|
| [1](#part-1) | Spring Boot vs Spring, starters, running the app, `@SpringBootApplication`, auto-configuration, excluding/customizing config, how `run()` works, `CommandLineRunner` |
| [2](#part-2) | Stereotype annotations, defining beans, dependency injection (types, setter vs constructor, circular deps), `@PostConstruct`, `@Value`/`Environment`, properties vs YAML, external config, `@ConfigurationProperties` |
| [3](#part-3) | Bean ambiguity (`@Qualifier`, `@Resource`), bean scopes, custom scope, singleton vs prototype, prototype inside singleton, Spring vs Java singleton, `BeanPostProcessor` |

---

## Part 1

> **Core message:** Spring Boot removes Spring's manual setup: starters handle dependencies and versions, **auto-configuration** creates beans from your classpath and properties, and an **embedded Tomcat** runs the app. `@SpringBootApplication` = `@EnableAutoConfiguration` + `@ComponentScan` + `@Configuration`.

### Q1. Why choose Spring Boot over the Spring framework?

**Answer:** Less setup. Four points:

| | Spring framework | Spring Boot |
|---|---|---|
| **Dependencies** | ~10+ added by hand (core, context, ORM, web MVC, Hibernate, MySQL, Jackson, servlet…), each with a **manual version** → version conflicts, and you must remember which ones you need | 2 starters (`starter-web`, `starter-data-jpa`) + driver, **no versions**. The **parent version** brings all transitive dependencies |
| **Configuration** | XML/Java config: create **DataSource → SessionFactory → TransactionManager** and wire them, enable component scan, set up `DispatcherServlet` in `web.xml` | Just properties in `application.properties`/`.yml`. Repository = interface extending `JpaRepository` |
| **Deployment** | Build a JAR/WAR, deploy to an **external Tomcat** | **Embedded Tomcat** (or Jetty): run the main class, starts in 2–3 seconds |
| **Production features** | Rely on outside dashboards to monitor | **Actuator** starter: `/beans`, `/health`, `/metrics`, custom metrics |

### Q2. Which Spring Boot starters have you used?

**Answer:** Name the ones for your use cases:

| Starter | Use |
|---|---|
| `spring-boot-starter-web` | Web apps / REST APIs |
| `spring-boot-starter-data-jpa` | Persistence layer (DB) |
| `spring-boot-starter-aop` | AOP |
| `spring-boot-starter-web-services` | SOAP web services |
| `spring-boot-starter-security` | Security |
| Spring for Apache Kafka | Event-driven / messaging |
| Spring Cloud | Microservices: service discovery, config management, load balancing |
| `spring-boot-starter-thymeleaf` | Static web pages |

Modules (e.g. Spring Data, Security, Batch, Cloud) are listed at spring.io → Projects. A module has its own starters (Spring Data → JDBC, JPA, LDAP, MongoDB…).

### Q3. How do you run a Spring Boot application? Where does it load the JAR from?

**Answer:** Run the main class from the IDE, or `mvn spring-boot:run` (the Spring Boot Maven plugin).

- **Trick:** `mvn spring-boot:run` creates **no JAR**. It runs straight from **`target/classes`**, starting from the main class. That's why it starts so fast.
- A JAR is only built when you **package** (`mvn package`).
- Inside the JAR (`jar xf app.jar`):
  - `BOOT-INF/` → your classes and libraries
  - `META-INF/MANIFEST.MF` → **`Start-Class`** (your main class), Spring Boot version, library paths. When you run the JAR, Spring Boot reads this to find the main class.

### Q4. What does `@SpringBootApplication` do?

**Answer:** It combines three annotations:

| Annotation | Role |
|---|---|
| `@EnableAutoConfiguration` | Configures components automatically by scanning your **dependencies and classpath** (details in Q6) |
| `@ComponentScan` | Scans the **main class's package and its sub-packages** for beans |
| `@Configuration` (via `@SpringBootConfiguration`) | Lets you register **extra beans / config classes** (e.g. `SecurityConfig`, `SwaggerConfig`, JWT config) |

- A class **outside** the root package (e.g. `com.business.common` when the main class is in `com.javatechie`) is **not loaded**.
  - Fix: `@SpringBootApplication(scanBasePackages = {"com.business.common", "com.javatechie.*"})`.
  - If you list only the external package, your own config classes stop loading, so include the root package too.
- **Best practice:** keep the main class in a **root package**, with every other package (config, controller, service, util…) under it.

### Q5. Can I use those 3 annotations directly instead of `@SpringBootApplication`?

**Answer:** **Yes.** The app works the same:

```java
@EnableAutoConfiguration
@ComponentScan(basePackages = {"com.javatechie.*", "com.business.common"})
@Import({SecurityConfig.class, SwaggerConfig.class})
public class Application { ... }
```

### Q6. What is auto-configuration? How does it work?

**Answer:** Spring Boot configures the app automatically based on **classpath dependencies, property settings, and other conditions**.

- **See what it does:** set `debug=true` in `application.properties` → the startup log shows **positive matches** (configured) and **negative matches** (not configured).
- Each auto-config class has **conditions**:

| Example | Conditions | Result |
|---|---|---|
| `JacksonAutoConfiguration` | `@ConditionalOnClass(ObjectMapper.class)`. `ObjectMapper` comes with `starter-web` | Positive match |
| `DataSourceAutoConfiguration` | `@ConditionalOnClass(DataSource / EmbeddedDatabaseType)`, `@ConditionalOnMissingBean` (no reactive R2DBC bean), `@EnableConfigurationProperties` → needs `spring.datasource.driver-class-name / url / username / password` | No JPA dependency → **negative**. Add JPA → positive, but the app **fails**: *"Failed to configure a DataSource: 'url' attribute is not specified."* Add the properties → starts |
| `AopAutoConfiguration` | `@ConditionalOnProperty(spring.aop.auto=true)`, which is true by default | Positive even with **no AOP dependency**. Set `spring.aop.auto=false` → gone |

- **Key point:** if **any** condition matches, the class shows under positive matches. It's only fully configured when **all** conditions are satisfied.
- Full list of auto-config classes: the `spring-boot-autoconfigure` JAR → `META-INF/spring/…AutoConfiguration.imports` (it was `spring.factories` before Spring Boot 2.5.x).
- Knowing this helps you **debug** ("which condition isn't satisfied?") and **build custom starters**.

### Q7. How do you disable a specific auto-configuration class?

**Answer:** Two ways:

```java
@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class, AopAutoConfiguration.class})
```

```properties
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.aop.AopAutoConfiguration
```

- The properties version needs the **fully qualified** class name; separate several with commas.
- Excluded classes appear under **Exclusions** in the debug log, even if every condition is satisfied.

### Q8. How do you customize the default configuration?

**Answer:** Override it in **`application.properties`** or **`application.yml`**.

- E.g. default port **8080** → `server.port: 8181` → log shows *"Tomcat initialized with port 8181"*.
- Same idea for your own data source URL, username and password.

### Q9. How does `SpringApplication.run()` work internally?

**Answer:** It returns the **ApplicationContext**. Steps:

```mermaid
flowchart LR
    A[Load environment<br/>properties + yml] --> B[Check app type<br/>servlet / reactive / default]
    B --> C[Create ApplicationContext]
    C --> D[Register annotated beans<br/>refresh context]
    D --> E[Start embedded Tomcat]
```

1. **Prepare environment:** loads **both** `application.properties` and `application.yml` (one `OriginTrackedMapPropertySource` each). Then it prints the banner.
2. **Check web application type:** with `starter-web` it's **servlet**; without a web starter it's **default** (standalone); reactive is the third option.
3. **Create the context:** `ApplicationContextFactory` has 3 implementations (default, reactive web, servlet web). For servlet → `AnnotationConfigServletWebServerApplicationContext`.
4. **Register annotated beans** (including scan base packages), **refresh** the context → beans loaded (classes outside the root package are skipped).
5. **Start the embedded server:** Tomcat by default (Jetty and Undertow are options).

### Q10. What is `CommandLineRunner`?

**Answer:** A **functional interface** with a `run()` method for **startup / pre-processing logic**: e.g. set up a DB connection or populate data when the app starts.

- Implement it in the main class or a separate bean, and override `run()`.
- **Trick question:** which `run()` executes first? **`SpringApplication.run()` first, then `CommandLineRunner.run()`.**

### Part 1 quick-review questions

1. Give four reasons to choose Spring Boot over the Spring framework.
2. How does Spring Boot avoid dependency version conflicts?
3. Which three beans must you create and wire by hand for JPA/Hibernate in plain Spring?
4. Where does `mvn spring-boot:run` run the app from, and does it create a JAR?
5. In a Spring Boot JAR, which file tells it the main class, and what's the entry called?
6. What three annotations make up `@SpringBootApplication`?
7. A bean class is outside the main class's package. What happens, and how do you fix it?
8. Can you replace `@SpringBootApplication` with its three annotations?
9. How do you see which auto-configurations were applied?
10. Why does `AopAutoConfiguration` show as a positive match with no AOP dependency?
11. What three conditions does `DataSourceAutoConfiguration` check?
12. What are two ways to exclude an auto-configuration class?
13. How do you change the default port?
14. List the steps of `SpringApplication.run()`.
15. Which runs first: `SpringApplication.run()` or `CommandLineRunner.run()`?

<details>
<summary>Answers</summary>

1. Dependency resolution without version conflicts (starters), no extra configuration (properties instead of XML/Java config), embedded Tomcat, production-ready features (Actuator: health, metrics).
2. Starters with no versions: the **parent version** brings all compatible transitive dependencies.
3. DataSource → SessionFactory → TransactionManager (plus component scan and `DispatcherServlet` in `web.xml`).
4. From `target/classes`, starting at the main class. No JAR, unless you package with `mvn package`.
5. `META-INF/MANIFEST.MF`, entry `Start-Class`.
6. `@EnableAutoConfiguration`, `@ComponentScan`, `@Configuration` (via `@SpringBootConfiguration`).
7. It isn't scanned, so the bean isn't loaded. Use `scanBasePackages` (include the root package too), or keep everything under the root package.
8. Yes: `@EnableAutoConfiguration` + `@ComponentScan(basePackages=…)` + `@Import(config classes)`.
9. Set `debug=true`; the startup log lists positive matches, negative matches and exclusions.
10. `@ConditionalOnProperty(spring.aop.auto=true)` is true by default. Set `spring.aop.auto=false` to remove it.
11. `@ConditionalOnClass` (DataSource / EmbeddedDatabaseType), `@ConditionalOnMissingBean` (no reactive R2DBC bean), `@EnableConfigurationProperties` (`spring.datasource.driver-class-name`, `url`, `username`, `password`).
12. `@SpringBootApplication(exclude = {...})`, or `spring.autoconfigure.exclude=<fully qualified class>` in properties.
13. `server.port=8181` in `application.properties` (or `server.port: 8181` in `.yml`).
14. Load environment (properties + yml) → check app type (servlet/reactive/default) → create ApplicationContext → register annotated beans and refresh → start embedded Tomcat.
15. `SpringApplication.run()` first, then `CommandLineRunner.run()`.

</details>

---

## Part 2

> **Core message:** Stereotype annotations (all children of `@Component`) and `@Bean` create beans; Spring **injects** them for loose coupling (field, setter, or constructor injection, each with trade-offs). Values come from `application.properties` / `.yml` (properties wins), environment variables, or external files, read with `@Value`, `Environment`, or `@ConfigurationProperties`.

### Q1. What's the purpose of stereotype annotations?

**Answer:** They mark the **role** of a class, so anyone reading the code knows what it does.

| Annotation | Role | Parent |
|---|---|---|
| `@Component` | Generic bean (clients, mappers, external resources) | **Parent of all** |
| `@Service` | Business logic | `@Component` |
| `@Repository` | Database / DAO operations | `@Component` |
| `@Controller` | Web logic, endpoints | `@Component` |
| `@RestController` | REST endpoints | `@Controller` → `@Component` |

- **Trick question:** can you shuffle them (e.g. `@RestController` on a repository)? **Yes, it still works.** Spring doesn't enforce it, but it's **not recommended** because it misleads readers.

### Q2. How can you define a bean?

**Answer:** Two ways:

1. **Stereotype annotation** on the class (`@Service`, `@Repository`…).
2. **Java-based config:** a `@Configuration` class with a `@Bean` method. Spring manages the bean's whole life cycle.

```java
@Configuration
public class AppConfig {
    @Bean
    public DemoService demoService() { return new DemoService(); }
}
```

### Q3. What is dependency injection?

**Answer:** A **design pattern** for **loose coupling** between classes: it removes direct dependencies between them. It's the backbone of Spring.

Without Spring, every approach still has some tight coupling:

| Approach | Coupling |
|---|---|
| `OrderRepositoryImpl repo = new OrderRepositoryImpl();` | Tight: class name hard-coded |
| `OrderRepository repo = new OrderRepositoryImpl();` (runtime polymorphism) | Partial: impl name still hard-coded |
| `OrderInstanceFactory.getInstance()` | Still partial: the factory hard-codes the impl |

With Spring: `@Autowired private OrderRepository orderRepository;` → Spring creates and injects the bean and manages its life cycle from creation to destruction.

### Q4. How many ways can you inject dependencies?

**Answer:** Three:

```java
@Autowired private OrderRepository repo;                          // 1. Field

@Autowired public void setRepo(OrderRepository repo) { ... }      // 2. Setter

@Autowired public OrderService(OrderRepository repo) { ... }      // 3. Constructor
```

- With a **single** constructor dependency, `@Autowired` on the constructor is **optional**.

### Q5. When would you use setter injection over constructor injection, and vice versa?

**Answer:**

| | Constructor injection | Setter injection |
|---|---|---|
| **Dependency** | **Mandatory**: provided at object creation; if missing, the object can't be created | **Optional**: app starts without it (calling it gives a `NullPointerException`) |
| **Mutability** | **Immutable**: no way to change the dependency after creation | **Not immutable**: call `setOrderRepository()` anytime |
| **Circular dependency** | **Can't resolve it**: startup fails with *"The dependencies of some of the beans in the application context form a cycle"* | **Can resolve it**: setter injection + **`@Lazy`** defers initialization until first access |

Demo: `OrderService` ↔ `RestClientService` depend on each other.

### Q6. Give a real-world use case for `@PostConstruct`.

**Answer:** It runs **startup / pre-processing logic**, the annotation alternative to `CommandLineRunner`.

- **Order:** `SpringApplication.run()` → **`@PostConstruct`** → `CommandLineRunner.run()`.
- **Use cases:** set up a **DB connection pool**, create **Kafka producer/consumer** objects, **populate data** into the DB at startup.

### Q7. How can you load values dynamically?

**Answer:** Put the value in `application.properties` / `.yml` (centralized, not hard-coded), then read it:

```java
@Value("${discount.offer.price}")
private int discountPrice;

@Autowired private Environment environment;    // org.springframework.core.env
environment.getProperty("discount.offer.price");
```

- **Environment variables** too: e.g. set `spring.profiles.active=qa` in the run configuration, then read it with `@Value` or `Environment`.
- Even better: centralize config externally (Cloud Config, covered later).

### Q8. What's the difference between `.yml` and `.properties`? When would you prefer one?

**Answer:**

| | `.properties` | `.yml` |
|---|---|---|
| **Syntax** | `key=value` | `key: value`, whitespace indentation |
| **Hierarchy** | **Flat**: repeat the prefix (`spring.datasource.url`, `spring.datasource.username`…) | **Built-in nesting**: write `spring.datasource` once |
| **Lists / arrays** | Simulate with commas: `my.list=apple,banana` | Native lists |
| **Data types** | Strings and integers only | Complex data types |
| **Readability** | Compact, but hard to read for complex config | More readable for complex, nested config |

→ Simple config: either. Complex, nested config: **YAML**.

### Q9. What's the difference between `.yml` and `.yaml`?

**Answer:** **None.** Same syntax, same interpretation. Old Windows versions limited extensions to three letters, hence `.yml`. That limit is gone, so `.yaml` is common now.

### Q10. If the same key is in both `.properties` and `.yml`, which one wins?

**Answer:** **`application.properties` wins** (e.g. `discount.offer.price` 20 in properties vs 25 in yml → prints 20).

- **Proof:** `PropertySourceLoader` has two implementations, **`PropertiesPropertySourceLoader`** and **`YamlPropertySourceLoader`**. Put a breakpoint in each `load()` method: properties loads **first**, then YAML, and the YAML value doesn't override it.

### Q11. How do you load external properties?

**Answer:** Keep the config outside the project, so you can change values **without changing or redeploying code**:

```properties
spring.config.import=file:/Users/me/Desktop/test.properties
```

→ `discount.offer.price` now comes from `test.properties` (35).

### Q12. How do you bind config properties to a Java object?

**Answer:** **`@ConfigurationProperties(prefix = ...)`**. Field names must match the keys after the prefix.

```java
@Configuration
@ConfigurationProperties(prefix = "spring.datasource")
@Data @AllArgsConstructor @NoArgsConstructor
public class DataSourceConfig {
    private String username;     // ← spring.datasource.username
    private String password;     // ← spring.datasource.password
}
```

- Spring finds the keys with that prefix, matches the rest of the key to field names, and builds the object.
- **Gotcha:** without a **no-args constructor**, startup fails (*"Parameter 0 of constructor … required a bean of type…"*).

### Part 2 quick-review questions

1. What are the five stereotype annotations, and which one is the parent of all?
2. Can you put `@RestController` on a repository class?
3. What are two ways to define a bean?
4. What is dependency injection, and why do the non-Spring approaches still have tight coupling?
5. What are the three types of dependency injection?
6. When is `@Autowired` optional on a constructor?
7. Give three differences between constructor and setter injection.
8. How do you resolve a circular dependency?
9. In what order do `SpringApplication.run()`, `@PostConstruct` and `CommandLineRunner.run()` execute?
10. Give real-world use cases for `@PostConstruct`.
11. What are two ways to read a value from the properties file in code?
12. Give four differences between `.properties` and `.yml`.
13. What's the difference between `.yml` and `.yaml`?
14. The same key is in both files. Which wins, and how do you prove it?
15. How do you load a properties file from outside the project?
16. How do you bind properties to a Java object, and what's the common gotcha?

<details>
<summary>Answers</summary>

1. `@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController`. `@Component` is the parent (`@RestController` extends `@Controller`).
2. Yes, it works (no enforcement from Spring), but it's not recommended.
3. Stereotype annotation on the class, or a `@Bean` method in a `@Configuration` class.
4. A design pattern for loose coupling: Spring creates and injects dependencies. Without Spring, the impl class name is hard-coded somewhere (in the code, or inside a factory).
5. Field, setter, constructor.
6. When the class has a single dependency.
7. Constructor: mandatory, immutable, can't resolve circular dependencies. Setter: optional, not immutable, can resolve circular dependencies.
8. Use setter injection with `@Lazy`, which defers initialization until first access.
9. `SpringApplication.run()` → `@PostConstruct` → `CommandLineRunner.run()`.
10. Set up a DB connection pool, create Kafka producer/consumer objects, populate data into the DB at startup.
11. `@Value("${key}")`, or `Environment.getProperty("key")`.
12. Syntax (`=` vs `:` + indentation), hierarchy (flat with repeated prefixes vs nested), lists (commas vs native), data types (strings/integers vs complex), readability.
13. None. `.yml` comes from old Windows' three-letter extension limit.
14. `application.properties`. Breakpoints in `PropertiesPropertySourceLoader.load()` and `YamlPropertySourceLoader.load()` show properties loading first.
15. `spring.config.import=file:/path/to/test.properties`.
16. `@ConfigurationProperties(prefix = "...")` on a `@Configuration` class, with fields matching the key names. Gotcha: it needs a no-args constructor.

</details>

---

## Part 3

> **Core message:** When an interface has several beans, pick one with **`@Qualifier`** (or `@Resource`). **Bean scope** controls how many instances exist and how long they live: singleton (default), prototype, request, session, application, websocket, or your own. A prototype injected into a singleton **acts like a singleton** unless you fetch it fresh. **`BeanPostProcessor`** hooks run before and after a bean is initialized.

### Q1. How do you resolve bean dependency ambiguity?

**Answer:** Use **`@Qualifier("beanName")`** (bean name in camelCase).

- Problem: `OrderRepository` has **two** implementations (`OrderRepositoryImpl1`, `OrderRepositoryImpl2`) and you inject the interface → startup fails: *"required a single bean, but 2 were found."*

```java
@Autowired
@Qualifier("orderRepositoryImpl2")
private OrderRepository orderRepository;
```

### Q2. Can you avoid ambiguity without `@Qualifier`?

**Answer:** **Yes, with `@Resource(name = "orderRepositoryImpl1")`** (`jakarta.annotation`).

| | `@Qualifier` | `@Resource` |
|---|---|---|
| Comes from | Spring | Java (Jakarta) |
| Injects | **By type** | **By name** |

### Q3. What is bean scope? Explain the types.

**Answer:** Bean scope is the **life cycle and visibility** of a bean in the IoC container: how long an instance lives, and when it's created and destroyed.

| Scope | Instances | Where it applies | Use case |
|---|---|---|---|
| **singleton** (default) | **One** per application context, shared by everyone | Standalone + web | Most beans |
| **prototype** | **New instance on every request** to the context | Standalone + web | Stateful objects |
| **request** | New instance **per HTTP request**, discarded after | Web only | Request data, e.g. form data |
| **session** | One instance **per user session**, destroyed when the session ends | Web only | User data, auth info |
| **application** | One instance for the **whole web application**, across all users and sessions | Web only | App-wide caching, shared resources |
| **websocket** | One instance **per WebSocket session** | WebSocket apps | |

**Demos:**

- **singleton:** call `context.getBean()` 3 times → the constructor prints **once**. Later requests get the in-memory instance. No `@Scope` needed (default).
- **prototype:** `@Scope("prototype")` → 3 calls print **3 times**.
- **request:** `@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)` → 10 browser hits = **10** instances.
  - **`proxyMode` is required:** when the web context starts there's no active request, so Spring injects a **proxy**.
- **session:** same idea, with `server.servlet.session.timeout=1m` to force a timeout → **one instance per session**. Requests within the same session reuse it; after the timeout, a new session creates a new one.

### Q4. How do you define a custom bean scope?

**Answer:** Implement the **`Scope`** interface, register it, then use it with `@Scope`. Example: **one instance per thread**.

1. **Implement `Scope`** (`org.springframework.beans.factory.config`): mainly `get()` (take the bean from the `ObjectFactory`, store it in a `ThreadLocal` map, return it) and `remove()` (remove it from the map).
2. **Register it** (Spring can't know a scope name by itself):
   ```java
   context.getBeanFactory().registerScope("threadScope", new CustomThreadScope());
   ```
3. **Use it:** `@Scope("threadScope")`.

→ Two `getBean()` calls in the child thread return the **same** hashcode. The main thread gets a **different** instance from the child thread.

### Q5. Real-time use cases: singleton vs prototype?

**Answer:** It depends on **statefulness, thread safety, object life cycle and resource management**.

| Singleton | Prototype |
|---|---|
| **Database config**: connection pool / cache shared app-wide | **User session data** (web): a separate object per user session |
| **Stateless service layer**: no mutable state, safely shared across requests | **Thread safety**: a non-thread-safe bean (parser, builder with internal state) → each thread gets its own |
| **App config / constants** that don't change for the app's lifetime | **Heavy initialization**: dispose of it when done, avoid resource leaks |

### Q6. Can you inject a prototype bean into a singleton? What happens?

**Answer:** **Yes, but it acts like a singleton.** The singleton is created once, so the prototype is injected once and **loses its own scope** (same hashcode every time).

Fixes, so each call gets a new prototype:

| Fix | How | Note |
|---|---|---|
| `ApplicationContext` | `context.getBean(PrototypeBean.class)` every time | Works, but **not recommended**: you manage the bean life cycle by hand |
| `ObjectFactory<PrototypeBean>` | `prototypeFactory.getObject()` | Spring handles creation |
| **`@Lookup`** (lookup method injection) | A method that returns `null`, annotated `@Lookup` | Spring creates a **dynamic proxy** that returns a new instance on each call |

```java
@Lookup
public PrototypeBean getInstance() { return null; }
```

### Q7. Spring singleton vs plain (Java) singleton?

**Answer:**

- **Spring singleton:** one instance **per application context**. Two contexts → two instances.
- **Plain Java singleton** (design pattern): one instance **per JVM**.

### Q8. What is `BeanPostProcessor`? How do you use it to customize beans?

**Answer:** An interface with hooks that run custom logic **before and after a bean is initialized**:

```java
public class PasswordValidationPostProcessor implements BeanPostProcessor {
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) {
        if (bean instanceof User user && !isValid(user.getPassword()))
            throw new IllegalArgumentException("Invalid password for user " + user.getName());
        return bean;
    }
    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        return bean;   // e.g. logging / monitoring
    }
}
```

- Demo: a `User` bean with a bad password → startup fails with *"Invalid password for user John."*
- **Use cases:** validate beans (e.g. check a `KafkaTemplate` is configured as expected), modify or add properties, add aspects automatically, run custom code during initialization (logging, monitoring), create dynamic proxies.

### Part 3 quick-review questions

1. What error do you get when an interface has two implementations and you inject the interface?
2. How do you fix that error?
3. What's the alternative to `@Qualifier`, and how do the two differ?
4. What is bean scope?
5. Name the six bean scopes. Which are web-only?
6. What's the default scope, and what does it do?
7. Why does a request- or session-scoped bean need `proxyMode`?
8. What are the three steps to create a custom bean scope?
9. Give use cases for singleton and for prototype.
10. What happens when you inject a prototype bean into a singleton?
11. Name three ways to get a fresh prototype inside a singleton. Which isn't recommended?
12. Spring singleton vs Java singleton?
13. What are `BeanPostProcessor`'s two methods, and what can you use it for?

<details>
<summary>Answers</summary>

1. "Required a single bean, but 2 were found."
2. `@Qualifier("beanName")` (camelCase bean name).
3. `@Resource(name = "...")`. `@Qualifier` is from Spring and injects by type; `@Resource` is from Java (Jakarta) and injects by name.
4. A bean's life cycle and visibility in the IoC container: how long it lives, and when it's created and destroyed.
5. Singleton, prototype, request, session, application, websocket. Request, session and application are web-only (websocket is for WebSocket apps).
6. Singleton: one instance per application context, shared by everyone who asks for it.
7. When the web context starts there's no active request or session, so Spring injects a proxy instead.
8. Implement the `Scope` interface (`get()`, `remove()`…), register it with `context.getBeanFactory().registerScope("name", new MyScope())`, then use `@Scope("name")`.
9. Singleton: DB config/connection pool, stateless services, app config/constants. Prototype: per-user session data, non-thread-safe objects, heavy-initialization objects you dispose of.
10. It acts like a singleton: it's injected once, so you always get the same instance.
11. `ApplicationContext.getBean()` (not recommended: manual life cycle), `ObjectFactory.getObject()`, `@Lookup` method injection.
12. Spring singleton: one per application context. Java singleton: one per JVM.
13. `postProcessBeforeInitialization` and `postProcessAfterInitialization`. Use cases: validation, modifying properties, adding aspects, logging/monitoring, dynamic proxies.

</details>
