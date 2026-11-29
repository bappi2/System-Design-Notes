# 01 — Introduction to System Design

**Source:** Jordan has no life — Systems Design Interview series (refactored), Ep. 1

> **Core message:** Big services outgrow one machine, so the data goes in a separate **database** (on hard drives), not on the app servers. System design is about making that data layer **faster** and **fault tolerant**.

## TL;DR

- System design exists because **one machine can't handle all the traffic or all the data** of a large service.
- Persistent data goes on the **hard drive** (permanent), not **RAM** (fast but lost if the server shuts down).
- Don't store user data on the **application servers**. You'll need many of them, and data stuck on one of them is invisible to users hitting the others.
- Put the data in a separate **database**, the sole source of truth that every app server asks for data.
- One database eventually isn't enough either. The rest of the series is about making reads and writes **faster** and the system **fault tolerant** (backups, splitting data across multiple databases).

## The problem: one machine isn't enough

A website, or even an internal service, has so much usage that **storing everything on one machine isn't enough anymore**. System design is about handling that.

**Jordan's drawing: the client and the server**

```mermaid
flowchart LR
    Me["🧍 Me (client)"] -- "request" --> FB["Facebook app server<br/>(in a data center)"]
    FB -- "data: profile pic, posts" --> Me
```

The key question: **where do we store the data?**

## 1. Store data on the hard drive, not RAM

**Jordan's drawing: a RAM chip and a hard drive (disk plus a pointer/read head)**

| RAM | Hard drive |
|---|---|
| Random access memory | Disk + read head |
| Fast | Slower |
| **Temporary**: where computation happens | **Permanent**: survives shutdown |

→ Store the data on the **hard drive**. Servers can shut down at any time (someone unplugs the power), and RAM would lose everything.

## 2. Put the data in a separate database, not on the app servers

**Not the application server.**

**Jordan's drawing: many users, many app servers**

```mermaid
flowchart LR
    U1["🧍 Me"] --> S1[App server 1<br/>my profile data ❌]
    U2["🧍 Other users"] --> S2[App server 2]
    U3["🧍 Other users"] --> S3[App server 3]
```

- Lots of users means one app server isn't enough, so you need many.
- If my data lives on server 1, users who hit server 2 or 3 **can't see it**.
- App servers (user requests) usually become the **bottleneck before data access does**, partly because of caching (covered later). So the data should **scale separately** from the app servers.

**Jordan's drawing: the database cylinder**

```mermaid
flowchart LR
    S1[App server 1] --> DB[(Database)]
    S2[App server 2] --> DB
    S3[App server 3] --> DB
```

The **database** is the **sole source of truth** for profiles, posts and history. App servers just ask it for data.

## 3. One database still isn't enough

- **Too many users for one DB.** A more powerful machine helps, but eventually even that isn't enough.
- **Reliability.** If someone unplugs the DB machine, every app server fails, so you need **backups**.
- **Too much data.** You may need to **split the data across multiple databases**, and be smart about it.

> **The point of system design:** make storing and fetching data **faster** (reads and writes) and **more reliable** (fault tolerant).

## Series roadmap: inside out, starting from the database

**Database** → application servers → caching → client

---

## Quick-review questions

1. Why store data on a hard drive instead of in RAM?
2. Why not store user data on the application server?
3. What usually becomes the bottleneck first: app servers or data access?
4. What are the two goals of system design?
5. What problems remain once you have a single database?
6. In what order does the series cover the layers?

<details>
<summary>Answers</summary>

1. RAM is temporary. Data is lost if the server shuts down or loses power.
2. There will be many app servers. Data on one isn't visible to users routed to the others, and data should scale separately from the app servers.
3. App servers (user requests), partly because caching reduces the load on data access.
4. Faster reads and writes, and more reliability (fault tolerance).
5. It can't handle all the users even on a bigger machine; it's a single point of failure (needs backups); and the data may need to be split across multiple DBs.
6. Inside out: database → app servers → caching → client.

</details>
