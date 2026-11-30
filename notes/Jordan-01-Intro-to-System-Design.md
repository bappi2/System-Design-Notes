# 01 — Introduction to System Design

**Source:** Jordan has no life — Systems Design Interview series (refactored)

| Ep. | Topic |
|---|---|
| [1](#ep-1--why-system-design-where-the-data-lives) | Why system design: where the data lives |
| [2](#ep-2--database-internals-why-we-need-indexes) | Database internals: why we need indexes |

---

## Ep. 1 — Why system design: where the data lives

> **Core message:** Big services outgrow one machine, so the data goes in a separate **database** (on hard drives), not on the app servers. System design is about making that data layer **faster** and **fault tolerant**.

### TL;DR

- System design exists because **one machine can't handle all the traffic or all the data** of a large service.
- Persistent data goes on the **hard drive** (permanent), not **RAM** (fast but lost if the server shuts down).
- Don't store user data on the **application servers**. You'll need many of them, and data stuck on one of them is invisible to users hitting the others.
- Put the data in a separate **database**, the sole source of truth that every app server asks for data.
- One database eventually isn't enough either. The rest of the series is about making reads and writes **faster** and the system **fault tolerant** (backups, splitting data across multiple databases).

### The problem: one machine isn't enough

A client (me) requests data from Facebook's app server: profile pic, posts. With huge usage, **one machine can't store and serve everything**. Key question: **where does the data live?**

### 1. Store data on the hard drive, not RAM

| RAM | Hard drive |
|---|---|
| Fast, **temporary** (where computation happens) | Slower, **permanent** (survives shutdown) |

Servers can shut down any time (someone unplugs the power), so the data goes on the **hard drive**.

### 2. Put the data in a separate database, not on the app servers

- Many users → you need **many app servers**.
- My data on server 1 is **invisible** to users who hit server 2 or 3.
- App servers usually bottleneck **before** data access does (helped by caching), so the data must **scale separately**.

**Jordan's drawing**

```mermaid
flowchart LR
    U[🧍 Users] --> S1[App server 1] & S2[App server 2] & S3[App server 3]
    S1 & S2 & S3 --> DB[(Database<br/>sole source of truth)]
```

### 3. One database still isn't enough

- **Too many users for one DB.** A more powerful machine helps, but eventually even that isn't enough.
- **Reliability.** If someone unplugs the DB machine, every app server fails, so you need **backups**.
- **Too much data.** You may need to **split the data across multiple databases**, and be smart about it.

> **The point of system design:** make storing and fetching data **faster** (reads and writes) and **more reliable** (fault tolerant).

### Series roadmap: inside out, starting from the database

**Database** → application servers → caching → client

### Ep. 1 quick-review questions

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

---

## Ep. 2 — Database internals: why we need indexes

> **Core message:** Without help, finding a row means scanning the whole table, which is **O(n)** and too slow. Since big sites **read far more than they write**, we use a **database index**: faster reads in exchange for slower writes.

### TL;DR

- On a hard drive, an arm moves over the disk, so **data stored close together is faster to access**. Data on disk looks like an **array**.
- A plain table makes both **reads and writes O(n)**: you scan every row to find the one you want.
- **Append-only** (add a new row instead of editing, read from the bottom up) makes **writes O(1)**, but reads stay O(n) with an even bigger n.
- Big sites care more about **read speed**, and O(n) reads over millions of rows (e.g. a Facebook news feed) are unacceptable.
- A **database index** on a key: **reads go up, writes go down**. Next video: the hash index.

### 1. Keep data that's accessed together close together on disk

- The hard drive's arm has to **move** to the right spot on the metal disk to read or write.
- Two pieces of data far apart = slow; **right next to each other = faster reads**.
- Think of the data on disk as an **array** of slots.

### 2. A plain table makes reads and writes O(n)

Example website: shows people and their shoe sizes (Jordan 18, Donald 7, Shaq 24).

- **Read** (find `name = Jordan`): check row 1, row 2, row 3… → **O(n)**.
- **Write** (Shaq is actually 26): first **find** the row (O(n)), then edit it → **O(n)**.

### 3. Append-only makes writes O(1), but reads get worse

**Jordan's drawing: update Donald by appending, not editing**

| name | shoe size | |
|---|---|---|
| Jordan | 18 | |
| Donald | 7 | ← old value |
| Shaq | 24 | |
| Donald | 6 | ← new row, **wins** (read bottom-up) |

- Always write to the **bottom** of the table, keep a **pointer** to that address on disk → **writes O(1)**.
- Reads are still **O(n)**, and n is now **bigger** because of the extra rows.

### 4. Reads matter more, and O(n) reads aren't good enough

- Big websites care a lot more about **read speed** than write speed.
- With hundreds of thousands or millions of rows, looping through every row is impractical. Example: scanning every post in the DB to load a Facebook news feed.

### 5. An index speeds up the reads we care about, at the cost of writes

What we want to do faster than a linear scan:

- **Find rows by a specific key value**: e.g. by name, or by shoe size.
- **Range queries**: e.g. names between A and B, or posts from one hour ago until now.

**Database index:** **read speed ↑, write speed ↓**. Worth it because we read much more than we write.

- An index is on a **specific key**, typically **one field** (e.g. name).
- You can have **multiple indexes** (one on name, one on shoe size), or an index on **both name and shoe size**.
- **Next video:** the first index implementation, the **hash index** (benefits and pitfalls).

### Ep. 2 quick-review questions

1. Why is data that's stored close together on a hard drive faster to access?
2. What's the time complexity of reads and writes in a plain table, and why?
3. How does the append-only approach handle an update, and how do you read the correct value?
4. What does append-only improve, and what does it make worse?
5. Why isn't O(n) read time acceptable for big websites?
6. What two kinds of queries do we want indexes to speed up?
7. What's the trade-off of a database index, and why is it worth it?

<details>
<summary>Answers</summary>

1. The hard drive's arm has to physically move over the disk; data right next to each other needs less movement.
2. Both O(n). Reads scan every row; writes must first find the row (scan), then edit it.
3. Add a new row with the new value at the bottom of the table; read from the bottom up, so the lowest (latest) row wins.
4. Writes become O(1) (always write at the bottom, keep a pointer there). Reads stay O(n) and n grows with the extra rows.
5. With hundreds of thousands or millions of rows, looping through every row is impractical (e.g. scanning every post to load a news feed), and big sites care more about reads.
6. Finding rows by a specific key value (e.g. name, shoe size), and range queries (e.g. names A–B, posts from the last hour).
7. Reads get faster, writes get slower. It's worth it because big sites read far more than they write.

</details>
