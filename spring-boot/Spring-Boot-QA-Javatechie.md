# Spring Boot Question & Answer — Javatechie

**Source:** [Javatechie](https://www.youtube.com/@Javatechie) — *Spring Boot Interview Mastery | Question & Answer Guide for Developers* (ongoing series)

| Part | Questions |
|---|---|
| [1](#part-1) | Spring Boot vs Spring, starters, running the app, `@SpringBootApplication`, auto-configuration, excluding/customizing config, how `run()` works, `CommandLineRunner` |
| [2](#part-2) | Stereotype annotations, defining beans, dependency injection (types, setter vs constructor, circular deps), `@PostConstruct`, `@Value`/`Environment`, properties vs YAML, external config, `@ConfigurationProperties` |
| [3](#part-3) | Bean ambiguity (`@Qualifier`, `@Resource`), bean scopes, custom scope, singleton vs prototype, prototype inside singleton, Spring vs Java singleton, `BeanPostProcessor` |
| [4](#part-4) | REST: HTTP methods, `@PathVariable` vs `@RequestParam`, `@RestController` vs `@Controller`, idempotency, content negotiation, status codes, CORS, file upload, versioning, OpenAPI docs, consuming APIs |
| [5](#part-5) | Exception handling (`@RestControllerAdvice`, `ProblemDetail`), bean validation (built-in + custom), profiles vs `@Conditional`, AOP (aspects, join points, pointcuts, advice, `@Around`) |
| [6](#part-6) | Persistence: Spring Data JPA setup, naming strategy, JPA vs Hibernate vs Spring Data JPA, multiple datasources, custom queries (derived, JPQL, native), entity relationships, join queries + DTOs, pagination & sorting |
| [7](#part-7) | Auditing (JPA, MongoDB, base entity, microservices), transaction management, isolation vs propagation, `@Transactional` on private methods, transactions across microservices |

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

---

## Part 4

> **Core message:** Part 4 is about building REST APIs. Pick the HTTP method that matches the action, use `@PathVariable` for required input and `@RequestParam` for optional input, and know that `@RestController` = `@Controller` + `@ResponseBody`. Return the right status codes, version your API, document it with OpenAPI, and call other services with RestTemplate, Feign, WebClient or RestClient.

### Q1. Which HTTP methods have you used?

**Answer:** These five are used most:

| Method | Purpose |
|---|---|
| **POST** | Create a resource |
| **GET** | Retrieve a resource |
| **PUT** | Update a resource |
| **PATCH** | Partial update |
| **DELETE** | Remove a resource |

### Q2. How do you specify the HTTP method for an endpoint?

**Answer:** Decide the action, then use the matching annotation: `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`.

- **POST and PUT** take a `@RequestBody`, and can also take input in the URL.
- **GET and DELETE** take their input in the URL, through `@PathVariable` or `@RequestParam`.
- All of these extend **`@RequestMapping`**, the parent annotation. Older code used it directly: `@RequestMapping(value = "/users", method = RequestMethod.GET)`.

### Q3. Scenario: design an endpoint that filters products by product type.

**Answer:** It's a retrieve operation, so use GET. Pass the type in the URL.

```java
@GetMapping("/products/search/{productType}")
public ResponseEntity<List<Product>> getProducts(@PathVariable String productType) {
    return ResponseEntity.ok(service.getProductByType(productType));
}
```

- The interviewer cares about **which annotations you pick and how the input arrives**, not the filter logic.
- Example: `/products/search/electronics` returns 2 products.

### Q4. Scenario: filter by type if it's given, otherwise return all products.

**Answer:** Use an **optional `@RequestParam`**.

```java
@GetMapping("/products/filter")
public ResponseEntity<List<Product>> findProducts(
        @RequestParam(required = false) String productType) {
    List<Product> list = productType != null
            ? service.getProductByType(productType) : service.getAllProducts();
    return ResponseEntity.ok(list);
}
```

- Call it as `/products/filter?productType=education`. Leave the parameter out to get every product.
- You can also set a fallback: `@RequestParam(defaultValue = "electronics")`.

### Q5. What's the difference between `@PathVariable` and `@RequestParam`?

**Answer:**

| `@PathVariable` | `@RequestParam` |
|---|---|
| **Mandatory**: leave it out and you get **404**, because the server can't find that URL | **Can be optional** (`required = false`) |
| Part of the path: `/search/electronics` | Query string: `/filter?productType=electronics` |
| Use for required input | Use for optional input, e.g. a Flipkart or Myntra home page that shows everything until you apply a filter |

### Q6. Why `@RestController` and not `@Controller`?

**Answer:** **`@RestController` = `@Controller` + `@ResponseBody`.**

- `@Controller` expects a **view** (ModelAndView) as the return value. A returned string like `"hello"` is treated as a page name. With no `hello.html` page, you get **404**. Add Thymeleaf and a `templates/hello.html`, and that page renders.
- To return data from a `@Controller`, add `@ResponseBody` and set the media type: `@GetMapping(value = "/message", produces = MediaType.TEXT_PLAIN_VALUE)`.
- `@RestController` returns any media type with no extra annotations.

### Q7. How do you deserialize a JSON request into an object?

**Answer:** Use **`@RequestBody`** on a POST or PUT handler, with DTO classes that mirror the JSON (for example `Book` with a `List<Author>`).

```java
@PostMapping("/books")
public String addBook(@RequestBody Book book) { ... }
```

- **Gotcha:** JSON keys must match the field names exactly. A mismatch like `bookID` vs `bookId` gives **400 Bad Request**.

### Q8. Can POST do an update? Then why do we need PUT?

**Answer:** Technically yes, but it breaks REST design. Each method has a meaning: POST creates, PUT updates. The real issue is **idempotency**.

- **Idempotent** means repeating the same request doesn't change the server any further.
- **POST is not idempotent.** Five identical requests create five records.
- **PUT is idempotent.** Repeating the same update adds nothing new.
- → Put inserts in POST and updates in PUT. You can write "create if missing, otherwise update" logic in a POST, but it still violates REST principles.

### Q9. Can you send a request body with GET?

**Answer:** **Technically yes, and it works, but it isn't recommended.** If you need a body, use POST or PUT. GET input belongs in the URL.

### Q10. How do you do content negotiation (JSON and XML from one endpoint)?

**Answer:**

1. Set `produces = {"application/json", "application/xml"}` on the endpoint.
2. Add the **`jackson-dataformat-xml`** dependency. Jackson already handles JSON.
3. Configure it in properties. The video enables the parameter approach and makes XML the default:

```properties
spring.mvc.contentnegotiation.favor-parameter=true
spring.mvc.contentnegotiation.default-content-type=application/xml
```

→ `/products?format=json` returns JSON, and `?format=xml` returns XML.

### Q11. Which status codes have you seen?

**Answer:**

| Code | Meaning | When you see it |
|---|---|---|
| **200** OK | Success | Response contains the requested data |
| **201** Created | Resource created | After a successful create |
| **400** Bad Request | Wrong input | E.g. JSON keys don't match the DTO |
| **401** Unauthorized | Authentication failed | Wrong credentials |
| **403** Forbidden | Authorization failed | Logged in, but not allowed to use this feature |
| **404** Not Found | Resource not found | Wrong URL, or a missing path variable |
| **405** Method Not Allowed | Wrong HTTP method | E.g. calling a GET endpoint with POST |
| **415** Unsupported Media Type | Wrong content type | Sending XML when the server expects JSON |
| **500** Internal Server Error | Generic server error | Something unexpected failed on the server |
| **502** Bad Gateway | Upstream unhealthy | A service you depend on is down |

### Q12. How do you customize the status code?

**Answer:** Use **`@ResponseStatus`**.

- `@ResponseStatus(HttpStatus.CREATED)` on a POST returns **201** instead of 200.
- `@ResponseStatus(HttpStatus.NO_CONTENT)` on a PUT returns **204**.

### Q13. How do you enable cross-origin requests (CORS)?

**Answer:** **CORS** is a browser security feature that controls which domains can call your app.

- **Annotation:** `@CrossOrigin(origins = "http://localhost:4200")` on a controller lets an Angular app on that host and port call it.
- **Java config:** override `addCorsMappings` in a config class:

```java
registry.addMapping("/api/**")
        .allowedOrigins("http://localhost:4200")    // "*" allows every origin
        .allowedMethods("GET", "POST", "PUT", "DELETE")
        .allowCredentials(true)
        .maxAge(3600);   // seconds to cache the pre-flight check
```

- The **pre-flight request** is the browser's first check that the real request is safe to send.

### Q14. How do you upload a file?

**Answer:** Use the **`MultipartFile`** type. A file is binary content, not a JSON object.

- Take `MultipartFile file` as the input. You can get `file.getOriginalFilename()` and the bytes, then write them wherever you like.

### Q15. How do you version a REST API?

**Answer:** Versioning keeps the API **backward compatible**. Instead of changing a live endpoint and risking a corner case you missed, add a new version next to it.

| Strategy | Example |
|---|---|
| **URI path** | `/flight/v1/bookNow` and `/flight/v2/bookNow` |
| **Request parameter** | `/flight/bookNow?version=2`, then branch on `version` |
| **Header** | `API-VERSION: 2` header, then branch on it |

### Q16. How do you document a REST API?

**Answer:** Use **Swagger / OpenAPI 3** with zero code. Add the **`springdoc-openapi-starter-webmvc-ui`** dependency.

- `/swagger-ui.html` shows every controller, endpoint and schema, and you can **try requests out** right there (**Try it out**).
- `/v3/api-docs` gives the API description as JSON. Add `.yaml` to download it as YAML.

### Q17. How do you hide endpoints from the docs?

**Answer:** Add **`@Hidden`** to a method or a controller. If every endpoint in a controller is hidden, the whole section disappears from the docs.

- `@Operation(summary = "...")` adds a short description to an endpoint.

### Q18. How do you consume a REST API?

**Answer:** There are four options:

| Client | How | When |
|---|---|---|
| **RestTemplate** | Define a bean, then `restTemplate.getForObject(url, UserResponse[].class)` (use `postForObject` for POST, and so on) | Traditional synchronous calls |
| **Feign client** | Netflix, declarative: an interface with `@FeignClient(name, url)` + `@GetMapping("/users")`, enabled with `@EnableFeignClients`. Spring generates the code at runtime | Simple, type-safe and easy to test, with built-in load balancing and service discovery (Eureka) |
| **WebClient** | `webClient.get().uri("/users").retrieve().bodyToFlux(...)` | **Reactive**, asynchronous, non-blocking. Not recommended for traditional code, since you'd have to `.block()` |
| **RestClient** | Spring Boot **3.2+** (the video calls it the "advanced REST client") | Newer option, covered in a separate Javatechie video |

- DTOs only need the fields you care about. Others (like a nested `address`) can be left out.

### Part 4 quick-review questions

1. What are the five main HTTP methods and their purposes?
2. What's the parent annotation of `@GetMapping`, `@PostMapping` and the others, and how was it used before them?
3. Which methods take a `@RequestBody`, and where does GET's input go?
4. What's the difference between `@PathVariable` and `@RequestParam`?
5. How do you make a request parameter optional, and give it a default value?
6. Why does `@Controller` return 404 for a plain string, and how do you fix it?
7. What is `@RestController` made of?
8. How do you map JSON to an object, and what's the common gotcha?
9. What does idempotent mean? Which of POST and PUT is idempotent?
10. Can you send a body with GET?
11. What do you need for content negotiation?
12. What's the difference between 401 and 403? When do you get 405 and 415?
13. How do you return 201 from a create endpoint?
14. What are two ways to enable CORS, and what is a pre-flight request?
15. Which type do you use for file uploads?
16. What are three API versioning strategies?
17. How do you document an API, and how do you hide an endpoint from the docs?
18. Name four ways to consume a REST API. When would you use WebClient?

<details>
<summary>Answers</summary>

1. POST creates, GET retrieves, PUT updates, PATCH partially updates, DELETE removes.
2. `@RequestMapping`, e.g. `@RequestMapping(value = "/users", method = RequestMethod.GET)`.
3. POST and PUT. GET's input goes in the URL (path variable or request parameter).
4. Path variable: mandatory and part of the path (leave it out and you get 404). Request parameter: query string, can be optional.
5. `@RequestParam(required = false)` and `@RequestParam(defaultValue = "...")`.
6. `@Controller` expects a view, so the string is treated as a page name and no page matches. Add `@ResponseBody` (with `produces`), or use `@RestController`.
7. `@Controller` + `@ResponseBody`.
8. `@RequestBody` with DTOs that mirror the JSON. JSON keys must match the field names, or you get 400.
9. Repeating the same request doesn't change the server any further. PUT is idempotent; POST is not.
10. Technically yes, and it works, but it isn't recommended. Use POST or PUT for a body.
11. `produces = {json, xml}`, the `jackson-dataformat-xml` dependency, and `spring.mvc.contentnegotiation.*` properties (`?format=json` or `?format=xml`).
12. 401 means authentication failed (wrong credentials); 403 means you're authenticated but not authorized. 405 is the wrong HTTP method; 415 is the wrong media type.
13. `@ResponseStatus(HttpStatus.CREATED)`.
14. `@CrossOrigin(origins = ...)`, or a Java config that overrides `addCorsMappings`. The pre-flight is the browser's first check that the real request is safe to send.
15. `MultipartFile`.
16. URI path (`/v1/`, `/v2/`), request parameter (`?version=`), header (`API-VERSION`).
17. Swagger / OpenAPI with `springdoc-openapi-starter-webmvc-ui` (`/swagger-ui.html`, `/v3/api-docs`). Hide an endpoint with `@Hidden`.
18. RestTemplate, Feign client, WebClient, RestClient. Use WebClient for reactive, non-blocking code.

</details>

---

## Part 5

> **Core message:** Throw **custom exceptions** and turn them into clear error responses with **`@RestControllerAdvice` + `@ExceptionHandler`** (or `ProblemDetail` in Boot 3). Validate input with **Bean Validation** (`@Valid` plus constraint annotations or your own). Switch environments with **profiles** or **`@Conditional*`**. Move cross-cutting logic out of business code with **AOP** aspects and advice.

### Q1. How do you handle exceptions in your project?

**Answer:** Throw a custom exception, then map it to a clear error response for the end user. A bare **500 Internal Server Error** tells a non-technical user nothing.

1. **Custom exception:** `ProductNotFoundException extends RuntimeException`, taking a message. Extend `RuntimeException` for unchecked, or `Exception` for checked.
2. **Throw it** from the service (e.g. `"Products not available for the type: sports"`).
3. **Global handler:**

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(ProductNotFoundException.class)
    public ErrorDTO handleProductNotFound(ProductNotFoundException ex) {
        return new ErrorDTO("FAIL", ex.getMessage(), HttpStatus.INTERNAL_SERVER_ERROR);
    }
}
```

- Each exception type gets its own handler (e.g. `DuplicateProductException` → *"Product code already exists in the system"*). Pick the status that fits, such as 400 for bad input.
- **Spring Boot 3+:** no custom error DTO needed. Return **`ProblemDetail`**:
  ```java
  return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, ex.getMessage());
  ```
  You can also set the title, instance and custom properties.

### Q2. How do you avoid writing a handler for every exception (best practice)?

**Answer:** **Wrap them.** Catch every exception inside a `try/catch` and rethrow **one custom exception**, then write **one handler** for it.

```java
try {
    // DB call or REST call
} catch (Exception ex) {
    throw new ProductServiceException(ex.getMessage());
}
```

- Example: `fetchLocation(storeId, flag)` can fail with a `DataRetrievalFailureException` (DB) or an `HttpClientErrorException` (REST). Both become `ProductServiceException`, and one handler shows the right message.

### Q3. How do you validate or sanitize the input payload?

**Answer:** Use **Bean Validation** on the server side (you can also validate on the client with JavaScript or TypeScript).

1. Add the **`spring-boot-starter-validation`** dependency.
2. Annotate the DTO fields (`jakarta.validation.constraints`, which was `javax` before Boot 3):

| Annotation | Checks |
|---|---|
| `@NotNull` | Not null |
| `@NotEmpty` | Not empty |
| `@NotBlank` | **Both** not null and not empty |
| `@Min` / `@Max` | Numeric range, e.g. price 49 to 100,000 |
| `@DecimalMin` / `@DecimalMax` | Decimal range (e.g. `BigDecimal`) |
| `@Pattern(regexp=...)` | Regex, e.g. alphanumeric |
| `@Email` | Email format |
| `@AssertTrue` / `@AssertFalse` | Boolean must be true / false |
| `@Future` / `@Past` | Date must be in the future / past |

3. Tell Spring to validate the request: **`@Valid @RequestBody Product product`**.

- Invalid input gives **400 Bad Request** and throws **`MethodArgumentNotValidException`**. Handle it to return every field error at once:

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public Map<String, String> handleValidation(MethodArgumentNotValidException ex) {
    Map<String, String> errors = new HashMap<>();
    ex.getBindingResult().getFieldErrors()
      .forEach(e -> errors.put(e.getField(), e.getDefaultMessage()));
    return errors;   // e.g. {price: "should not be less than 49", name: "should not be null or empty", id: ...}
}
```

### Q4. How do you define a custom bean validation?

**Answer:** Create an **annotation** plus a **`ConstraintValidator`**. Example: only allow the product types Electronics, Education and Baby & Kids.

```java
@Constraint(validatedBy = ProductTypeValidator.class)
public @interface ValidateProductType {
    String message() default "Invalid product type: it should be either Electronics, Education or Baby and Kids";
    ...
}

public class ProductTypeValidator implements ConstraintValidator<ValidateProductType, String> {
    public boolean isValid(String value, ConstraintValidatorContext ctx) {
        return Set.of("Electronics", "Education", "Baby and Kids").contains(value);
    }
}
```

→ Put `@ValidateProductType` on the field. A value like `"Fashion"` adds a `productType` error to the response.

### Q5. You find a bug in production and want to debug it locally. How do you point your local app at prod?

**Answer:** Use **Spring profiles**: a separate set of configuration for each environment.

- Write one properties file per environment: **`application-{env}.properties`**, e.g. `application-stage.properties` and `application-prod.properties`, each with its own DB schema. Plain `application.properties` acts as dev.
- Pick beans per environment with **`@Profile("prod")`**, `@Profile("stage")` and so on (e.g. Kafka config).
- Activate one: **`spring.profiles.active=prod`** in properties, or pass it as a **VM argument**.
- Demo: with `prod` active, the log shows *"prod bean initialized"* and a new user is saved in the `javatechie_prod` schema. Switch to `stage` and it goes to `javatechie_stage`.

### Q6. How do you switch environments without profiles?

**Answer:** Use **`@Conditional*` annotations**, which turn configuration on or off based on a condition.

```properties
app.active.environment=prod
```

```java
@Bean
@ConditionalOnProperty(prefix = "app.active", name = "environment", havingValue = "prod")
public KafkaProperties prodKafka() { ... }
```

- There are many others: `@ConditionalOnBean`, `@ConditionalOnMissingBean`, `@ConditionalOnClass`, `@ConditionalOnMissingClass`, `@ConditionalOnRepositoryType`…

### Q7. `@Profile` vs `@Conditional`?

**Answer:**

- **`@Profile`:** built **only** for activating components by the active profile.
- **`@Conditional`:** **general purpose**. It creates beans or configuration based on **many criteria**: a property, a class, a bean, a missing bean, and more, not just profiles.

### Q8. What is AOP?

**Answer:** **Aspect-Oriented Programming** separates **cross-cutting concerns** (secondary logic) from your main business logic.

- **Cross-cutting concerns:** transactions, logging, validation, auditing, notifications. The code runs without them, so they shouldn't be copied into every method.
- **Aspect:** a class that holds one piece of secondary logic, e.g. a `LoggingAspect` or `TransactionAspect`. You tell Spring which methods each aspect applies to.

### Q9. What are a join point and a pointcut?

**Answer:**

- **Join point:** the **target** where an aspect runs, e.g. the `getProductByType()` method.
- **Pointcut:** the **expression** that tells AOP which join points to use, e.g. `execution(* com.javatechie.service.ProductService.saveProduct(..))`.

### Q10. What types of advice are there?

**Answer:** Five:

| Advice | Runs |
|---|---|
| `@Before` | **Before** the method: pre-processing |
| `@After` | **After** the method, **even if it throws**: post-processing |
| `@AfterReturning` | After the method, **only if it doesn't throw** |
| `@AfterThrowing` | **Only when** an exception is thrown |
| `@Around` | **Before and after** (before + after-returning). Lets you build lots of custom aspects |

```java
@Aspect
@Component
public class LoggingAdvice {
    @Pointcut("execution(* com.javatechie.service.ProductService.*(..))")
    public void pointcut() {}

    @Before("pointcut()")          public void logRequest(JoinPoint jp) { ... }
    @After("pointcut()")           public void logResponse(JoinPoint jp) { ... }
    @AfterThrowing("pointcut()")   public void logError(JoinPoint jp) { ... }
}
```

- Demo: saving a duplicate product logs **Before → AfterThrowing → After**. With `@AfterReturning` instead of `@After`, the "after" log **doesn't run** when there's an exception.

### Q11. Can you use AOP to measure a method's performance, or log its request and response?

**Answer:** **Yes, with `@Around` advice**, since both need logic before and after the method.

1. Create custom annotations: `@TrackExecutionTime` and `@LogPayloads`.
2. Write an `@Around` advice whose **pointcut matches the annotation**. It must take a **`ProceedingJoinPoint`** (a plain `JoinPoint` won't work).

```java
@Around("@annotation(com.javatechie.annotation.TrackExecutionTime)")
public Object trackTime(ProceedingJoinPoint pjp) throws Throwable {
    long start = System.currentTimeMillis();
    Object result = pjp.proceed();                     // runs the target method
    log.info("{} took {} ms", pjp.getSignature(), System.currentTimeMillis() - start);
    return result;
}
```

- Add the annotations to just the methods you want. Demo: `saveProduct()` logs its request and response bodies and *"took 41 ms"*. `getProductByType()` has no annotation, so it doesn't.

### Part 5 quick-review questions

1. Why shouldn't users see a bare 500 error, and how do you return a clear message instead?
2. What do you extend for a checked vs an unchecked custom exception?
3. What does Spring Boot 3 give you instead of a custom error DTO?
4. How do you avoid writing a handler for every exception type?
5. What dependency and annotations do you need for Bean Validation?
6. What's the difference between `@NotNull`, `@NotEmpty` and `@NotBlank`?
7. Which exception does a validation failure throw, and how do you return all the field errors?
8. How do you build a custom validation annotation?
9. What are Spring profiles? How do you name the files and activate a profile?
10. How do you switch environments without profiles?
11. `@Profile` vs `@Conditional`?
12. What is AOP, and what's a cross-cutting concern?
13. Define aspect, join point and pointcut.
14. What are the five types of advice?
15. What's the difference between `@After` and `@AfterReturning`?
16. Which advice measures a method's execution time, and which argument must it take?

<details>
<summary>Answers</summary>

1. A non-technical user can't tell what went wrong. Throw a custom exception and map it with `@RestControllerAdvice` + `@ExceptionHandler` to a response with the status and message.
2. Checked: extend `Exception`. Unchecked: extend `RuntimeException`.
3. `ProblemDetail.forStatusAndDetail(status, message)`, which can be customized with a title, instance and properties.
4. Catch every exception in a `try/catch`, rethrow one custom exception (e.g. `ProductServiceException`), and write one handler for it.
5. `spring-boot-starter-validation`, constraint annotations on the DTO (`jakarta.validation.constraints`), and `@Valid` on the `@RequestBody`.
6. `@NotNull` checks for null, `@NotEmpty` checks for empty, and `@NotBlank` checks both.
7. `MethodArgumentNotValidException` (400). Handle it and loop over `ex.getBindingResult().getFieldErrors()` into a map of field → message.
8. Write an annotation with `@Constraint(validatedBy = X.class)` and a default message, plus a class `X implements ConstraintValidator<Annotation, Type>` with `isValid()`.
9. A separate set of configuration for each environment. Name the files `application-{env}.properties`, mark beans with `@Profile("env")`, and activate with `spring.profiles.active=env` (in properties or as a VM argument).
10. Use `@ConditionalOnProperty` (or another `@Conditional*`), e.g. keyed on `app.active.environment=prod`.
11. `@Profile` only activates beans by profile. `@Conditional` is general purpose: property, class, bean, missing bean, and more.
12. Aspect-Oriented Programming separates cross-cutting concerns from business logic. A cross-cutting concern is secondary logic used in many places: transactions, logging, validation, auditing, notifications.
13. Aspect: a class holding secondary logic. Join point: the target method where it runs. Pointcut: the expression that selects the join points.
14. `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around`.
15. `@After` runs even when the method throws; `@AfterReturning` only runs if no exception is thrown.
16. `@Around`, which must take a `ProceedingJoinPoint` and call `proceed()`.

</details>

---

## Part 6

> **Core message:** Part 6 covers the persistence layer. **Spring Data JPA** (an abstraction over JPA, which Hibernate implements) connects the app to the DB in three steps: **entity → repository → datasource properties**. It gives you built-in CRUD, **derived query methods**, `@Query` (JPQL or native SQL), multiple datasources (mark one `@Primary`), entity relationships, join queries mapped to DTOs, and **pagination and sorting**.

### Q1. How does your app talk to the database? Which framework do you use?

**Answer:** Options include JDBC, Hibernate, JPA and Spring Data JPA. In a Spring Boot app, answer **Spring Data JPA**. Connecting takes three steps:

**1. Entity**

```java
@Entity
@Table(name = "employee_tbl")                         // optional: defaults to the class name
public class Employee {
    @Id                                               // primary key (required)
    @GeneratedValue(strategy = GenerationType.IDENTITY)   // auto-increment
    private Long id;
    @Column(name = "EMP_NAME")                        // optional: custom column name
    private String name;
    private String departmentName;
    private double salary;
    ...
}
```

- ID generators: `IDENTITY`, `SEQUENCE`, `UUID`, `AUTO`.

**2. Repository:** an interface that extends `JpaRepository<EntityType, PrimaryKeyType>`.

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> { }
```

**3. Properties** (in `.properties` or `.yml`):

```properties
# DataSource: always needed, even with plain JDBC
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/javatechie
spring.datasource.username=root
spring.datasource.password=password

# JPA
spring.jpa.show-sql=true                 # print the generated SQL
spring.jpa.hibernate.ddl-auto=update     # update the table if it exists; "create" recreates it on every start
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

- The **dialect** is what lets JPA **generate the SQL for you**: `CREATE TABLE` and `INSERT` show up in the log, though you never wrote them. Each DB (MySQL, Postgres, Oracle) has its own dialect.

### Q2. Why configure a physical naming strategy?

**Answer:** By default, JPA **renames columns**: `departmentName` becomes `department_name`, and `emailId` becomes `email_id`. To keep column names exactly as you defined them:

```properties
spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl
```

→ Columns are created as `departmentName`, `emailId`, `EMP_NAME`.

### Q3. What are the key benefits of Spring Data JPA?

**Answer:**

- A **high-level abstraction** over JPA entities through repositories.
- **Built-in CRUD**, so far less boilerplate:

| Operation | Method |
|---|---|
| Create | `save(entity)` |
| Read | `findAll()`, `findById(id)` |
| Update | `findById(id)` → set the new values → `save()`. It updates rather than inserts, because the ID already exists |
| Delete | `delete(entity)`, `deleteById(id)`, `deleteAll()` |

- **Query methods derived from the method name**, so you don't write the query:

```java
List<Employee> findByDepartmentName(String departmentName);
List<Employee> findBySalaryAndAge(double salary, int age);
```

### Q4. Hibernate and JPA have similar features. Why Spring Data JPA?

**Answer:** They're three layers:

| | What it is | Analogy |
|---|---|---|
| **JPA** | A **specification**: standard APIs and methods, with **no implementation** | Interface |
| **Hibernate** | An **ORM tool** that **implements** JPA: maps Java objects to tables, and adds **caching** and **transactions** | Implementation |
| **Spring Data JPA** | An **abstraction on top of JPA**: repositories, built-in CRUD, derived queries | A layer above both |

### Q5. How do you connect multiple databases in one application?

**Answer:** **Yes, you can.** Example: orders in MySQL, payments in Oracle. For one DB, Spring Data JPA quietly creates the **EntityManager** and **TransactionManager** for you. With several, you **configure each one yourself**:

```mermaid
flowchart LR
    E1[Employee entity + repo] --> DS1[DataSource 1] --> EM1[EntityManager 1] --> TM1[TransactionManager 1] --> DB1[(MySQL / schema DS1)]
    E2[Department entity + repo] --> DS2[DataSource 2] --> EM2[EntityManager 2] --> TM2[TransactionManager 2] --> DB2[(Oracle / schema DS2)]
```

1. **Separate entities and repositories** for each DB.
2. **Separate datasource properties**, with a prefix of your choice: `spring.datasource.employee.url=...javatechie_ds1` and `spring.datasource.department.url=...javatechie_ds2`.
3. **One config class per datasource:** load the properties → build the `DataSource` → give it to the **EntityManager**, along with the entity packages it handles (several entities can share one DB) → give that to the **TransactionManager**.
4. Mark **one** config's beans **`@Primary`**.

- **Why `@Primary`?** With more than one datasource, Spring needs a **default**. When nothing is specified, it uses the `@Primary` datasource, EntityManager and TransactionManager.
- Demo: two MySQL schemas, `javatechie_ds1` and `javatechie_ds2`. The employee table goes to DS1 and the department table to DS2.

### Q6. What are the ways to write custom queries?

**Answer:** Three. Example: employees with salary greater than X.

```java
// 1. Derived method name: the name must follow the syntax exactly
List<Employee> findBySalaryGreaterThan(double salary);

// 2. JPQL: entity alias + fields; any method name works
@Query("SELECT e FROM Employee e WHERE e.salary > :salary")
List<Employee> findEmployeeWithJPQL(@Param("salary") double salary);

// 3. Native SQL
@Query(value = "SELECT * FROM employee WHERE salary > ?1", nativeQuery = true)
List<Employee> findEmployeeWithSQL(double salary);
```

- **JPQL vs SQL:** `SELECT * FROM employee WHERE salary = ?` becomes `SELECT e FROM Employee e WHERE e.salary = :salary`. The main difference is the **alias**.
- Derived methods generate JPQL behind the scenes, so the log shows an aliased query.
- **Clauses work in method names:** `findByAgeBetween(int minAge, int maxAge)`.
- **Aggregates (AVG, MIN, MAX…) don't**, so use `@Query`:

```java
@Query("SELECT AVG(e.salary) FROM Employee e")
Optional<Double> getAverageSalary();
```

- **Gotcha:** a method in the repository without `@Query` is read as a derived query. If its name doesn't follow the syntax, the app fails to start.

### Q7. How do you define entity relationships (association mapping)?

**Answer:** Typical scenario: **one customer can place many orders**. Map it **bidirectionally**: one-to-many from customer, many-to-one from order.

- ⚠️ This is **not recommended in microservices**, where each service has its own DB (database per service).

```java
@Entity
public class Customer {
    @Id @GeneratedValue private Long id;
    private String name;
    @OneToMany(mappedBy = "customer", cascade = CascadeType.ALL)
    private List<Order> orders;
}

@Entity
public class Order {
    @Id @GeneratedValue private Long id;
    private String name;
    private int quantity;
    private double price;
    @ManyToOne
    @JoinColumn(name = "customer_id")       // foreign key column in the order table
    private Customer customer;
}
```

- **`mappedBy = "customer"`** names the field in the child that maps the relationship. The customer is the **owner** of the relationship.
- **`CascadeType.ALL`:** every operation on the parent also applies to its children. Saving a customer saves its orders.
- In the `orders` table, `customer_id` (the customer's primary key) is a **foreign key**. That's how you know which customer placed which order.
- When saving, set the customer on each order so the many-to-one side is filled in too.
- There are four mapping types: **one-to-one, one-to-many, many-to-one, many-to-many**.

### Q8. Can you run a join query in Spring Data JPA?

**Answer:** **Yes**, with `@Query`. (Again, avoid this in microservices.) Example: each customer's name and order count.

```java
@Query("SELECT c.name, COUNT(o) FROM Customer c JOIN c.orders o GROUP BY c.id")
List<Object[]> findCustomerNameAndOrderCount();
```

- The result comes back as `Object[]` rows, e.g. `["John Smith", 4]`.
- **Better:** map it straight to a DTO using a **constructor expression**:

```java
@Query("SELECT new com.javatechie.dto.CustomerOrderDTO(c.name, COUNT(o), SUM(o.price)) " +
       "FROM Customer c JOIN c.orders o GROUP BY c.id")
List<CustomerOrderDTO> findCustomerOrderSummary();
```

- The DTO constructor must match the selected fields **exactly**: same number and order. Add or remove a field and it breaks.

### Q9. How do you implement pagination and sorting?

**Answer:** The usual framing: *"We have thousands or millions of records. How do we show them in the UI without loading everything?"*

- **Sorting:** dynamic on any field, ascending or descending:
  ```java
  repository.findAll(Sort.by(Sort.Direction.ASC, field));
  ```
- **Pagination:** set a **page size** (rows per page, stays fixed) and a **page number / offset** (which page, starting at 0):
  ```java
  repository.findAll(PageRequest.of(pageNumber, pageSize));
  ```
  - With 20 rows and size 5: page 0 → rows 1–5, page 1 → 6–10, page 2 → 11–15, page 3 → 16–20.
  - With size 10, there are only pages 0 and 1. The `Page` response also tells you the **total pages**.
- **Both together:**
  ```java
  repository.findAll(PageRequest.of(pageNumber, pageSize).withSort(Sort.by(field)));
  ```
  E.g. page 1 with size 10, sorted by age.
- Pass the field name exactly as it is in the entity (e.g. `departmentName`).

### Part 6 quick-review questions

1. What are the three steps to connect a Spring Boot app to a DB with Spring Data JPA?
2. Which annotations does an entity need, and which are optional?
3. What are the type arguments of `JpaRepository`?
4. What does `ddl-auto=update` do vs `create`? What does the dialect do?
5. Why configure a physical naming strategy?
6. What are the key benefits of Spring Data JPA?
7. How do you update a record with Spring Data JPA?
8. What's the difference between JPA, Hibernate and Spring Data JPA?
9. How do you connect two databases in one app?
10. Why mark one datasource `@Primary`?
11. What are three ways to write a custom query?
12. How does JPQL differ from SQL?
13. Can derived method names do aggregates like AVG? What do you use instead?
14. How do you map "one customer has many orders"? What do `mappedBy` and `CascadeType.ALL` do?
15. Why avoid entity relationships and joins in microservices?
16. How do you map a join query's result to a DTO?
17. What's the difference between page size and page number? With 20 rows and size 5, what does page 2 return?
18. How do you combine pagination and sorting?

<details>
<summary>Answers</summary>

1. Create an entity, create a repository extending `JpaRepository`, and set the datasource + JPA properties.
2. Required: `@Entity` and `@Id`. Optional: `@Table`, `@Column`, `@GeneratedValue` (for auto-generated IDs).
3. `JpaRepository<EntityType, PrimaryKeyType>`.
4. `update` updates the table if it exists; `create` recreates it on every start. The dialect lets JPA generate SQL for that specific DB.
5. By default JPA renames camelCase fields to snake_case columns (`departmentName` → `department_name`). `PhysicalNamingStrategyStandardImpl` keeps the names as written.
6. A high-level abstraction over JPA, built-in CRUD methods (less boilerplate), and queries derived from method names.
7. `findById(id)`, set the new values, then `save()`. It updates because the ID already exists.
8. JPA is a specification (interfaces, no implementation). Hibernate is an ORM tool that implements JPA (plus caching and transactions). Spring Data JPA is an abstraction on top of JPA.
9. Separate entities/repos and prefixed datasource properties, plus one config class per DB that builds its DataSource → EntityManager → TransactionManager. Mark one set `@Primary`.
10. With several datasources, Spring needs a default to use when none is specified.
11. A derived method name (`findBySalaryGreaterThan`), JPQL with `@Query`, or native SQL with `@Query(nativeQuery = true)`.
12. JPQL queries entities using an alias (`SELECT e FROM Employee e WHERE e.salary > :salary`), not tables.
13. No. Use `@Query`, e.g. `SELECT AVG(e.salary) FROM Employee e`.
14. `@OneToMany(mappedBy = "customer", cascade = CascadeType.ALL)` on the customer, and `@ManyToOne @JoinColumn(name = "customer_id")` on the order. `mappedBy` names the child field that maps the relationship; `CascadeType.ALL` applies operations on the parent to its children.
15. Each microservice has its own database (database per service), so there are no cross-service tables to relate or join.
16. A JPQL constructor expression: `SELECT new com.x.Dto(c.name, COUNT(o), SUM(o.price)) ...`. The constructor must match the selected fields exactly.
17. Page size is the rows per page (fixed); page number is which page, starting at 0. Page 2 returns rows 11–15.
18. `findAll(PageRequest.of(page, size).withSort(Sort.by(field)))`.

</details>

---

## Part 7

> **Core message:** **Auditing** records who changed an entity and when: `@EntityListeners` plus the four `@CreatedDate`/`@LastModifiedDate`/`@CreatedBy`/`@LastModifiedBy` fields, an `AuditorAware`, and `@EnableJpaAuditing`. Across microservices, use a central audit service fed by Kafka. **`@Transactional`** runs a group of DB operations as one unit: all commit or all roll back. It works through an **AOP proxy**, so it doesn't apply to private methods or across microservices (use Saga, 2PC or Outbox there).

### Q1. How do you handle auditing?

**Answer:** First, **why:** if someone changes a record (e.g. iPhone 16 stock goes from 10 to 2), you need to know **who** did it, **when**, and **why**, for debugging and accountability, across every entity.

Four steps:

1. **On the entity:** `@EntityListeners(AuditingEntityListener.class)` (Spring Data JPA).
2. **Add the audit fields:**
   ```java
   @CreatedDate        private LocalDateTime createdAt;
   @LastModifiedDate   private LocalDateTime updatedAt;
   @CreatedBy          private String createdBy;
   @LastModifiedBy     private String updatedBy;
   ```
   The field names are up to you; the annotations aren't.
3. **`AuditorAware` implementation:** override `getCurrentAuditor()` to return the current user. Hard-code it for testing, then read the logged-in user from Spring Security:
   ```java
   public Optional<String> getCurrentAuditor() {
       Authentication auth = SecurityContextHolder.getContext().getAuthentication();
       return Optional.of(auth.getName());
   }
   ```
4. **Enable it:** `@EnableJpaAuditing` on a config class or the main class.

- On update, `createdAt` and `createdBy` **stay the same**; `updatedAt` and `updatedBy` change (e.g. to `admin` after a basic-auth login).

### Q2. Which annotations are used for auditing?

**Answer:**

| Annotation | Purpose |
|---|---|
| `@EntityListeners(AuditingEntityListener.class)` | Turns auditing on for the entity |
| `@CreatedDate` / `@LastModifiedDate` | When it was created / last modified |
| `@CreatedBy` / `@LastModifiedBy` | Who created / last modified it |
| `@EnableJpaAuditing` | Enables JPA auditing for the app |

### Q3. How do you audit a NoSQL database like MongoDB?

**Answer:** The same way. The only change is **`@EnableMongoAuditing`** instead of `@EnableJpaAuditing`. The field annotations and `AuditorAware` stay the same.

### Q4. How do you customize auditing? Do 100 entities need the four fields each?

**Answer:** No. Put them in a **base entity** and have every entity extend it.

```java
@MappedSuperclass                               // no table of its own; fields go to child classes
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {
    @CreatedDate private LocalDateTime createdAt;
    @LastModifiedDate private LocalDateTime updatedAt;
    @CreatedBy private String createdBy;
    @LastModifiedBy private String updatedBy;
}

@Entity
@EqualsAndHashCode(callSuper = true)            // Lombok: include parent fields
public class Item extends BaseEntity { ... }
```

- **Lombok gotcha:** `@Data` on a subclass warns that equals/hashCode don't call the superclass. Add `@EqualsAndHashCode(callSuper = true)`.
- Customizing the current user (`AuditorAware` reading from the security context) is the other main customization.

### Q5. How do you track entity changes across users in a microservices architecture?

**Answer:** A **centralized audit service**. In-app auditing doesn't work here, because each microservice has its **own database** (database per service).

```mermaid
flowchart LR
    O[Order service] -- "entity change event" --> K[(Kafka)]
    I[Inventory service] -- "entity change event" --> K
    D[Dispatch service] -- "entity change event" --> K
    K --> A[Audit service] --> DB[(Audit DB / cloud storage)]
```

- Each service **publishes** an event to Kafka when it changes an entity (similar to event sourcing).
- The audit service **listens** and stores each change: ID, action (CREATE/UPDATE), user (e.g. Sam, John), time, the full **JSON payload**, and the DB timestamp.

### Q6. What is transaction management, and how does it work?

**Answer:** A way to run a **group of DB operations in one boundary**: **all changes commit together, or all roll back** on any failure, so data stays **consistent**.

- **Example:** I send ₹1,000 to Sam. It's deducted from my account, but a network problem means it never reaches Sam's account. Without a transaction, the money is gone. With one, the deduction **rolls back**.
- **Demo:** Sam sends ₹500, with a forced exception before the receiver's account is updated:
  - **Without `@Transactional`:** Sam's balance drops 15,000 → 14,500, but mine stays 9,500. **Inconsistent.**
  - **With `@Transactional`:** both balances stay the same. The deduction rolled back.

### Q7. How do you handle transactions in your application?

**Answer:** Add **`@Transactional`** to the service method whose logic should run as one unit. Spring commits everything if it succeeds and rolls back everything if it fails.

- With plain **JDBC** (no Spring Data JPA), you manage it by hand: begin, commit, roll back.

### Q8. What are isolation and propagation?

**Answer:**

- **Isolation:** when **two threads run the same transactional method at the same time**, controls how one thread's changes show up for the other. E.g. 10 tickets left and thread 1 books 4: does thread 2 see 6 or 10?
  - Levels: `DEFAULT`, `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`.
- **Propagation:** when a transactional method **M1 calls another method M2**, controls how M2 behaves in M1's transaction: does it join M1's transaction, start its own, roll back with M1, or carry on?
  - Types: `REQUIRED`, `SUPPORTS`, `MANDATORY`, `REQUIRES_NEW`, `NOT_SUPPORTED`, `NEVER`, `NESTED`. Only a few are common in industry.
- The video points to Javatechie's separate *Spring Boot Transaction Management (real-time inventory system)* videos for each level and type in detail.

### Q9. Can you use `@Transactional` on a private method?

**Answer:** **No.** Spring applies transactions through an **AOP proxy**, and a proxy can't see or override a private method.

Roughly, Spring generates this behind the scenes:

```java
class AccountServiceProxy extends AccountService {        // CGLIB subclass
    private final AccountService target;
    @Override
    public void transfer(...) {
        // begin transaction
        try   { target.transfer(...); /* commit */ }
        catch (Exception e) { /* roll back */ }
    }
    // a private doSomething() can't be overridden here → no transaction
}
```

### Q10. How do you handle transactions in distributed microservices?

**Answer:** Use a distributed transaction pattern:

- **Saga** pattern
- **Two-phase commit (2PC)**
- **Outbox** pattern

The video doesn't explain these; Javatechie has a separate Saga video (built with WebFlux).

### Q11. Can you use `@Transactional` across multiple microservices?

**Answer:** **No.** A Spring transaction is **local to one application context and one database connection**.

- The order service and the payment service each have their own **transaction boundary**.
- Once you call another service over HTTP or gRPC, you're **outside** your boundary. If the order service fails, it can't roll back the payment service.
- → Use Saga, 2PC or Outbox instead.

### Part 7 quick-review questions

1. Why do you need auditing?
2. What are the four steps to enable JPA auditing?
3. Which four annotations go on the audit fields?
4. How does `AuditorAware` get the logged-in user?
5. What changes for MongoDB auditing?
6. How do you avoid repeating the audit fields in every entity, and what's the Lombok gotcha?
7. Why doesn't in-app auditing work in microservices, and what do you use instead?
8. What is transaction management? Explain it with the bank transfer example.
9. How do you enable transactions with Spring Data JPA, and what changes with plain JDBC?
10. What's the difference between isolation and propagation?
11. Name the isolation levels and propagation types.
12. Why doesn't `@Transactional` work on private methods?
13. Name three patterns for distributed transactions.
14. Why can't `@Transactional` span multiple microservices?

<details>
<summary>Answers</summary>

1. To know who changed an entity, when, and why: for debugging and accountability.
2. `@EntityListeners(AuditingEntityListener.class)` on the entity, the audit fields with their annotations, an `AuditorAware` implementation, and `@EnableJpaAuditing`.
3. `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy`, `@LastModifiedBy`.
4. `SecurityContextHolder.getContext().getAuthentication().getName()` inside `getCurrentAuditor()`.
5. Use `@EnableMongoAuditing` instead of `@EnableJpaAuditing`; everything else stays the same.
6. Put them in a `@MappedSuperclass` base entity with `@EntityListeners`, and extend it. With Lombok `@Data`, add `@EqualsAndHashCode(callSuper = true)`.
7. Each microservice has its own database. Use a central audit service: services publish change events to Kafka, and the audit service stores them (action, user, time, JSON payload).
8. Running a group of DB operations as one unit: all commit or all roll back. If ₹1,000 leaves my account but never reaches Sam's, the deduction rolls back.
9. `@Transactional` on the service method. With plain JDBC you begin, commit and roll back by hand.
10. Isolation: how concurrent threads in the same transactional method see each other's changes. Propagation: how a method called from a transactional method behaves in that transaction.
11. Isolation: DEFAULT, READ_UNCOMMITTED, READ_COMMITTED, REPEATABLE_READ, SERIALIZABLE. Propagation: REQUIRED, SUPPORTS, MANDATORY, REQUIRES_NEW, NOT_SUPPORTED, NEVER, NESTED.
12. Spring applies transactions through an AOP proxy (a subclass), which can't override a private method.
13. Saga, two-phase commit, Outbox.
14. A Spring transaction is local to one application context and one DB connection. A call to another service over HTTP or gRPC is outside that boundary.

</details>
