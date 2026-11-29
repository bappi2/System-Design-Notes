# 01 — Introduction to System Design

**Source:** Jordan has no life — Systems Design Interview series (refactored), Episode 1
**Type:** Intro / framing video (no specific system designed)

---

## TL;DR

- System design exists because **one machine can't handle all the traffic or all the data** of a large service.
- Persistent data goes on **disk** (durable), not **RAM** (fast but lost on power-off).
- Don't store user data on the **application servers**. App servers scale out, and data stuck on one of them is invisible to the others.
- Put the data in a separate **database**, the single source of truth that every app server queries.
- One database eventually isn't enough either. The rest of the series is about making reads and writes **faster** and the system **fault tolerant** (backups, replication, splitting data across databases).

---

## Problem framing

Any website or internal service with heavy usage eventually hits the point where **storing and serving everything from one machine is no longer enough**.

Basic request flow (example: Facebook):

- **Client** (the user) sends requests to the service and expects data back, such as a profile picture, profile info, or past posts.
- **Application server** (in a data center) handles the request.
- The first question to ask: **where does the data actually live?**

---

## Key concepts

### Where to store data: hardware level

| | RAM | Hard drive (HDD) |
|---|---|---|
| What it is | Random access memory | Spinning disk with a read head |
| Speed | Fast | Slower |
| Durability | **Temporary**: lost when the machine shuts down | **Persistent**: survives power loss (unless the drive breaks) |
| Used for | Computation, variables, caching | Permanent storage of user data |

→ User data for a company like Facebook must go on **disk**, because servers can shut down at any time.

### Which machine stores the data?

**Not the application server.** Here's why:

1. Millions of users mean you need **many** application servers, not just one.
2. If my profile data lives on server A, users routed to server B **can't see it**.
3. Application servers (handling user requests) usually become the **bottleneck before data access does**. They need to scale **independently** from the data.
   - App servers can still hold a **cache**, a temporary copy of some data (covered later in the series).

### The database

A separate machine (drawn as a cylinder) that is the **sole source of truth** for profiles, posts, history, and so on. All app servers query it.

```mermaid
flowchart LR
    C1[Client] --> A1[App Server 1]
    C2[Client] --> A2[App Server 2]
    C3[Client] --> A3[App Server 3]
    A1 --> DB[(Database<br/>source of truth)]
    A2 --> DB
    A3 --> DB
```

---

## Why this is still too simple

- **Scale:** even one very powerful database machine (**vertical scaling**) eventually isn't enough. There are just too many users.
- **Fault tolerance:** if someone unplugs the database machine, every app server fails to fetch data. You need **backups and replicas**.
- **Too much data for one DB:** you need to **split the data across multiple databases** (partitioning or sharding), and do it intelligently.

**The core goal of system design:**
> Make storing and fetching data **faster** (both reads and writes) and **more reliable** (fault tolerant), in spite of huge numbers of users.

---

## Roadmap of the series

Jordan teaches **inside out**:

1. Start at the **database** layer (storage, indexes, replication, partitioning, …)
2. Move outward to the **application servers**
3. Then **caching** and other layers
4. Finally the **client** layer

---

## Interview tips and gotchas

- Start every design by asking **"where does the data live?"** Answer it at both the hardware level and the machine level.
- Keep **stateless application servers** separate from the **stateful data layer**, so each can scale independently.
- Always mention **fault tolerance**: what happens if a machine dies?
- Separate the **"speed"** concerns (reads and writes, caching) from the **"reliability"** concerns (replication, backups).

---

## Quick-review questions

1. Why can't user data be stored in RAM?
2. Why shouldn't user data live on the application servers?
3. What usually becomes the bottleneck first: app servers or data access? Why?
4. What are the two main goals system design tries to improve?
5. Name three problems that appear once a single database isn't enough.
6. In what order does Jordan's series cover the layers of a system?

<details>
<summary>Answers</summary>

1. RAM is volatile. Data is lost when the server shuts down or loses power.
2. You'll have many app servers. Data on one server isn't visible to requests routed to another, and app servers need to scale independently of the data.
3. Usually the app servers (user request handling), partly because caching reduces the load on data access.
4. **Performance** (faster reads and writes) and **reliability** (fault tolerance).
5. Not enough capacity even with a bigger machine; a single point of failure (needs backups or replicas); too much data, so it must be split across databases.
6. Inside out: database → application servers → caching → client.

</details>
