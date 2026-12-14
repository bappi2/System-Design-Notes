# System Design Notes

Quick-review summaries of system design videos — mainly from
[Jordan has no life](https://www.youtube.com/@jordanhasnolife5163).

Notes live in [`notes/`](notes/), one file per **concept** (several episodes
per file), named `Jordan-<NN>-<Topic>.md`, following the same layout
so they're fast to skim before an interview.

## Index

| # | Topic | Video | Notes |
|---|-------|-------|-------|
| 01 | Intro & Database Basics | Jordan has no life — Systems Design series, Ep. 1–3 | [Jordan-01](notes/Jordan-01-Intro-and-Database-Basics.md) |

## Other notes

- [OOP Interview Review (Java)](oop/OOP-Interview-Review-Java.md) — four pillars, abstract class vs interface, composition, SOLID

### Tom Sosnoff (trading)

| # | Topic | Video | Notes |
|---|-------|-------|-------|
| 01 | Stay Small: Position Size as Risk Control | Tom Sosnoff interview clip | [Tom Sosnoff Notes](tom-sosnoff/Tom-Sosnoff-Notes.md#01--stay-small-position-size-as-risk-control) |
| 02 | There Is No Black Swan Hedge (Except Staying Small) | Tom Sosnoff viewer Q&A clip | [Tom Sosnoff Notes](tom-sosnoff/Tom-Sosnoff-Notes.md#02--there-is-no-black-swan-hedge-except-staying-small) |
| 03 | Stop Waiting on Losing Trades. Do This Instead. | Tom Sosnoff video | [Tom Sosnoff Notes](tom-sosnoff/Tom-Sosnoff-Notes.md#03--stop-waiting-on-losing-trades-do-this-instead) |
| 04 | Always Finance Your Trades. It Costs You Nothing | Tom Sosnoff video | [Tom Sosnoff Notes](tom-sosnoff/Tom-Sosnoff-Notes.md#04--always-finance-your-trades-it-costs-you-nothing) |
| 05 | Conviction vs. Position Sizing: The 4 Mainstream Rules | Tom Sosnoff video | [Tom Sosnoff Notes](tom-sosnoff/Tom-Sosnoff-Notes.md#05--conviction-vs-position-sizing-the-4-mainstream-rules) |

### Nassim Taleb

| # | Topic | Video | Notes |
|---|-------|-------|-------|
| 01 | Convexity Beats Knowledge: Trial With Small Error | Nassim Taleb talk clip | [Nassim Taleb Notes](nassim-taleb/Nassim-Taleb-Notes.md#01--convexity-beats-knowledge-trial-with-small-error) |

### Spring Boot

| # | Topic | Video | Notes |
|---|-------|-------|-------|
| 01 | IoC Container, Beans & @SpringBootApplication | Spring Boot playlist (Hindi) | [Spring Boot Notes](spring-boot/Spring-Boot-Notes.md#01--ioc-container-beans--springbootapplication) |

**Spring Boot Question & Answer — Javatechie**: [Spring-Boot-QA-Javatechie](spring-boot/Spring-Boot-QA-Javatechie.md)

| Part | Questions |
|---|---|
| [1](spring-boot/Spring-Boot-QA-Javatechie.md#part-1) | Spring Boot vs Spring, starters, running the app, `@SpringBootApplication`, auto-configuration, `run()` internals, `CommandLineRunner` |
| [2](spring-boot/Spring-Boot-QA-Javatechie.md#part-2) | Stereotype annotations, beans, dependency injection, `@PostConstruct`, `@Value`, properties vs YAML, external config, `@ConfigurationProperties` |
| [3](spring-boot/Spring-Boot-QA-Javatechie.md#part-3) | `@Qualifier`/`@Resource`, bean scopes, custom scope, prototype inside singleton, `BeanPostProcessor` |
| [4](spring-boot/Spring-Boot-QA-Javatechie.md#part-4) | REST: HTTP methods, path variable vs request param, `@RestController`, idempotency, status codes, CORS, versioning, OpenAPI, REST clients |
| [5](spring-boot/Spring-Boot-QA-Javatechie.md#part-5) | Exception handling, bean validation, profiles vs `@Conditional`, AOP |
| [6](spring-boot/Spring-Boot-QA-Javatechie.md#part-6) | Spring Data JPA, multiple datasources, custom queries, entity relationships, joins, pagination & sorting |
| [7](spring-boot/Spring-Boot-QA-Javatechie.md#part-7) | Auditing, transaction management, isolation & propagation, distributed transactions |

**Java Interview Q&A — Javatechie:** [Java-Stream-API-Javatechie](spring-boot/Java-Stream-API-Javatechie.md) — Stream API coding questions; Weekend Q&A Part 2: why `Comparable` isn't a functional interface

### LeetCode Review

Pattern templates and solved problems, one file per pattern: [`Leetcode-Review/`](Leetcode-Review/)

| # | Pattern | Notes |
|---|---------|-------|
| 01 | Array & HashMap | [01 - Array-HashMap-Template](Leetcode-Review/01%20-%20Array-HashMap-Template.md) |
| 02 | Two Pointers | [02 - Two-Pointers-Template](Leetcode-Review/02%20-%20Two-Pointers-Template.md) |
| 03 | Sliding Window | [03 - Sliding-WIndow-Template](Leetcode-Review/03%20-%20Sliding-WIndow-Template.md) |
| 04 | Stack | [04 - Stack-Template](Leetcode-Review/04%20-%20Stack-Template.md) |
| 05 | Binary Search | [05 - BinarySearch-Template](Leetcode-Review/05%20-%20BinarySearch-Template.md) |
| 06 | Linked List | [06 - LinkList-Template](Leetcode-Review/06%20-%20LinkList-Template.md) |
| 07 | Tree | [07 - Tree-Template](Leetcode-Review/07%20-%20Tree-Template.md) |
| 08 | Heap / Priority Queue | [08 - Heap-PriorityQueue-Template](Leetcode-Review/08%20-%20Heap-PriorityQueue-Template.md) |
| 11 | Graph | [11 - Graph-Template](Leetcode-Review/11%20-%20Graph-Template.md) |
| 13 | Greedy | [13 - Greedy-Template](Leetcode-Review/13%20-%20Greedy-Template.md) |
| 14 | Intervals | [14 - Intervals-Template](Leetcode-Review/14%20-%20Intervals-Template.md) |
| — | General code templates | [Code-Template](Leetcode-Review/Code-Template.md) |

## Note layout

Every summary uses this structure:

1. **TL;DR** — 3–5 bullets, the whole video in 30 seconds
2. **Concise walkthrough** — follows the order of Jordan's explanation, sticking to what he says
3. **Jordan's drawings** — recreated as diagrams/tables where possible
4. **Quick-review questions** — self-quiz, answers hidden in a click-to-expand section
