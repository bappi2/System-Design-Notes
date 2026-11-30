# 01 — Intro & Database Basics

**Source:** Jordan has no life — Systems Design Interview series (refactored)

| Ep. | Topic |
|---|---|
| [1](#ep-1--why-system-design-where-the-data-lives) | Why system design: where the data lives |
| [2](#ep-2--database-internals-why-we-need-indexes) | Database internals: why we need indexes |
| [3](#ep-3--hash-indexes) | Hash indexes |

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

---

## Ep. 3 — Hash indexes

> **Core message:** A hash index is a **hashmap in RAM** from key → location on disk. It gives **O(1) reads and writes**, but all keys must **fit in RAM**, it needs a **write-ahead log** for durability, and it **can't do range queries**.

### TL;DR

- **Hashmap:** a hash function maps a key to an array index (Jordan → 4), so reads and writes are **O(1)**. Collisions are handled by **chaining** or **probing**.
- **Hash index:** hashmap of key (e.g. name) → **address of the row on disk**.
- Hashmaps are **bad on disk** (keys spread all over, so the arm jumps around), so the index is kept **in RAM**. RAM is expensive, so **all keys must fit in RAM**.
- RAM isn't durable → keep a **write-ahead log (WAL)** on disk and **replay** it to rebuild the index after a crash. Sequential writes are fairly fast, but still slower than memory.
- **No range queries** (names between A and B). Use a hash index for a **small dataset** with **single-row lookups**.

### 1. A hashmap gives O(1) reads and writes

- **Hash function:** a black box that always returns the same number for the same key, within a range (Jordan → 4, apple → 6).
- Put the key at **index h(key)** of an array → jump straight there → **O(1)**.
- **Collision** (Shaq also → 4):
  - **Chaining:** a linked list at that slot (Jordan → Shaq).
  - **Probing:** put it in the next available slot.
  - Still **O(1) on average** (amortized, with a load factor).

### 2. A hash index maps each key to its row's location on disk

**Jordan's drawing**

```mermaid
flowchart LR
    subgraph RAM["Hash index (in RAM)"]
        J[Jordan] ~~~ S[Shaq] ~~~ D[Donald]
    end
    J --> R1[row on disk]
    S --> R2[row on disk]
    D --> R3[row on disk]
    W[(Write-ahead log on disk<br/>sequential list of every write)] -. "replay after crash" .-> RAM
```

- Value = **address on disk** of the row (or possibly the row itself).
- Finding a row by name is **O(1)** for both **reads and writes** (jump to the row, update it).

### 3. Keep the hash index in RAM, since hashmaps are bad on disk

- A hash function **spreads keys evenly** across the array, and disk is just a big array, so keys end up **all over the disk** → the arm jumps around → poor performance.
- So the index lives in **RAM**: random access is fast there.
- **Cost:** RAM is expensive, so there's less of it. **All your keys must fit in RAM.**

### 4. Use a write-ahead log for durability

- RAM isn't durable: if the computer shuts down, the index is lost.
- **Write-ahead log (WAL):** a list on disk of **every write and update** (e.g. "change size of row Jordan to 10").
- Written **sequentially** (each line right after the last) → relatively fast on a hard drive.
- After a crash, **replay** the log line by line to **rebuild the hash index**.
- **Trade-off:** disk writes are slower than memory writes, so the WAL slows writes down (still O(1)).
- The WAL is used by other index types too (future videos).

### 5. Hash indexes can't do range queries

- "All names between A and B": a hashmap can check one key (Alex) in O(1), but not a range.
- Options: check **every possible string** between A and B (infinite) or **scan every index** (O(n), which isn't good enough).
- A **binary search tree** handles range queries, but reads and writes become **O(log n)**.

> **Use a hash index when:** the dataset is small enough for all keys to fit in RAM, you want O(1) reads and writes, and you **don't need range queries** (mostly fetching one row at a time).

### Ep. 3 quick-review questions

1. How does a hashmap get O(1) reads and writes?
2. What are the two ways to handle a hash collision?
3. What does a hash index store as the key and the value?
4. Why are hashmaps bad on disk, and where is the hash index kept instead?
5. What's the main limit that keeping the index in RAM puts on the database?
6. How does a write-ahead log make the hash index durable, and what does it cost?
7. Why can't a hash index do range queries?
8. What could do range queries instead, and what's its downside?
9. When is a hash index a good choice?

<details>
<summary>Answers</summary>

1. The hash function maps a key to an array index in constant time, then you jump straight to that slot.
2. Chaining (a linked list at the slot) and probing (use the next available slot).
3. Key = the indexed field (e.g. name); value = the row's address on disk (or possibly the row itself).
4. Hashing spreads keys evenly across the array, so on disk they're scattered and the arm jumps around. It's kept in RAM instead.
5. RAM is expensive and limited, so all the keys must fit in RAM.
6. Every write is first appended sequentially to a log on disk; after a crash, replay the log to rebuild the index. It slows writes, since disk writes are slower than memory writes.
7. You'd have to check every possible key in the range (infinite) or scan every index (O(n)).
8. A binary search tree; reads and writes become O(log n) instead of O(1).
9. Small dataset (keys fit in RAM), O(1) reads and writes wanted, no range queries, mostly single-row lookups.

</details>
