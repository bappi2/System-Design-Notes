# Java Stream API Coding Questions — Javatechie

**Source:** [Javatechie](https://www.youtube.com/@Javatechie) — Java Stream API coding questions for interviews (freshers and experienced)

> **Core message:** Most stream interview questions combine a handful of operations: **`filter`**, **`sorted`** (with `Comparator`), **`map`** vs **`flatMap`**, **`distinct`** or `toSet`, **`groupingBy`** (with `counting`, `averagingInt`, `minBy`), **`max`/`min`**, and **`skip`**. Break the question into steps, then pick the method for each step.

**Setup:** a `Student` class (`id, firstName, age, gender, department, city, rank, List<String> contacts`) and a list of 10 hard-coded students.

---

### Cheat sheet

| Need | Use |
|---|---|
| Keep items matching a condition | `filter(s -> ...)` |
| Sort ascending / descending | `sorted(Comparator.comparing(Student::getFirstName))` / add `, Comparator.reverseOrder()` |
| Extract **one** field per item (one-to-one) | `map(Student::getDepartment)` |
| Flatten a **list** field (one-to-many) | `flatMap(s -> s.getContacts().stream())` |
| Remove duplicates | `distinct()` or `Collectors.toSet()` |
| Group into `Map<key, List>` | `Collectors.groupingBy(Student::getDepartment)` |
| Group + count | `groupingBy(..., Collectors.counting())` |
| Group + average | `groupingBy(..., Collectors.averagingInt(Student::getAge))` |
| Group + min/max | `groupingBy(..., Collectors.minBy(Comparator.comparing(...)))` |
| Skip the first n | `skip(n)` |

---

### Q1. Find the students whose rank is between 50 and 100.

```java
List<Student> result = studentList.stream()
        .filter(s -> s.getRank() > 50 && s.getRank() < 100)
        .collect(Collectors.toList());
```

→ Pulkit (67), Chetan (90), Shubham (98). `filter` can combine any number of conditions.

### Q2. Find the students who live in a given city (Karnataka), sorted by name.

```java
List<Student> result = studentList.stream()
        .filter(s -> s.getCity().equals("Karnataka"))
        .sorted(Comparator.comparing(Student::getFirstName))                            // A → Z
        // .sorted(Comparator.comparing(Student::getFirstName, Comparator.reverseOrder()))  // Z → A
        .collect(Collectors.toList());
```

- `filter` first, then `sorted`. For **descending** order, pass `Comparator.reverseOrder()` as the second argument.

### Q3. Find all the department names (no duplicates).

```java
List<String> departments = studentList.stream()
        .map(Student::getDepartment)
        .distinct()
        .collect(Collectors.toList());

// or let a Set drop duplicates
Set<String> departments = studentList.stream()
        .map(Student::getDepartment)
        .collect(Collectors.toSet());
```

- **`map`** pulls one field out of each object (e.g. `getFirstName`, `getCity`).

### Q4. Find all the contact numbers.

```java
// map → List<List<String>>  ❌ a list of lists
// flatMap → List<String>    ✅ one flat list
List<String> contacts = studentList.stream()
        .flatMap(s -> s.getContacts().stream())
        .collect(Collectors.toList());
```

- **Rule:** **one-to-one** (a student has one city) → **`map`**. **One-to-many** (a student has many contacts) → **`flatMap`**.

### Q5. Group the students by department.

```java
Map<String, List<Student>> byDept = studentList.stream()
        .collect(Collectors.groupingBy(Student::getDepartment));
```

**Count the students in each department:**

```java
Map<String, Long> countByDept = studentList.stream()
        .collect(Collectors.groupingBy(Student::getDepartment, Collectors.counting()));
// {Mechanical=4, Computer=3, Biotech=1, ...}
```

### Q6. Which department has the most students?

```java
Map.Entry<String, Long> top = countByDept.entrySet().stream()
        .max(Map.Entry.comparingByValue())
        .get();
// Mechanical Engineering=4
```

- Take the count map from Q5, stream its `entrySet()`, and pick the entry with the **max value**.

### Q7. Find the average age of male and female students.

```java
Map<String, Double> avgAgeByGender = studentList.stream()
        .collect(Collectors.groupingBy(Student::getGender,
                 Collectors.averagingInt(Student::getAge)));
// {Female=26.0, Male=30.75}
```

### Q8. Find the highest rank in each department.

A lower rank number is better (rank 20 beats rank 100), so the "highest rank" is the **minimum** value.

```java
Map<String, Optional<Student>> topByDept = studentList.stream()
        .collect(Collectors.groupingBy(Student::getDepartment,
                 Collectors.minBy(Comparator.comparing(Student::getRank))));
// Mechanical → rank 26, Computer → rank 7
```

- Steps: **group by department**, then take the **min rank** in each group.

### Q9. Find the student with the second rank.

```java
Student second = studentList.stream()
        .sorted(Comparator.comparing(Student::getRank))
        .skip(1)                  // skip(2) for third rank
        .findFirst()
        .get();
// rank 12  (ranks: 7, 12, 26, ...)
```

---

### Quick-review questions

1. How do you filter by two conditions?
2. How do you sort by a field in descending order?
3. What are two ways to get a list of unique department names?
4. When do you use `map` vs `flatMap`?
5. What does `map(Student::getContacts)` return, and how do you fix it?
6. How do you group students by department, and count each group?
7. How do you find the department with the most students?
8. How do you average age by gender?
9. Why use `minBy` to find the "highest rank" in each department?
10. How do you find the student with the second (or nth) rank?

<details>
<summary>Answers</summary>

1. `filter(s -> s.getRank() > 50 && s.getRank() < 100)`.
2. `sorted(Comparator.comparing(Student::getFirstName, Comparator.reverseOrder()))`.
3. `map(...).distinct().collect(toList())`, or `map(...).collect(toSet())`.
4. `map` for one-to-one (one field per object); `flatMap` for one-to-many (a list field, flattened).
5. `List<List<String>>`. Use `flatMap(s -> s.getContacts().stream())` to get a flat `List<String>`.
6. `groupingBy(Student::getDepartment)`; count with `groupingBy(Student::getDepartment, counting())`.
7. Build the count map, then `entrySet().stream().max(Map.Entry.comparingByValue())`.
8. `groupingBy(Student::getGender, averagingInt(Student::getAge))`.
9. A lower rank number is better, so the best rank is the minimum value.
10. `sorted(comparing(Student::getRank)).skip(n - 1).findFirst().get()`.

</details>
