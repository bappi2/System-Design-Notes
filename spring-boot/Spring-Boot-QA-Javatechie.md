# Spring Boot Question & Answer — Javatechie

**Source:** [Javatechie](https://www.youtube.com/@Javatechie) — *Spring Boot Interview Mastery | Question & Answer Guide for Developers* (5 parts)

| Part | Questions |
|---|---|
| [1](#part-1) | Spring Boot vs Spring, starters, running the app, `@SpringBootApplication`, auto-configuration, excluding/customizing config, how `run()` works, `CommandLineRunner` |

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
