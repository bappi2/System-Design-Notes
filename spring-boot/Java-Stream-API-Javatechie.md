# Java Interview Q&A — Javatechie

**Source:** [Javatechie](https://www.youtube.com/@Javatechie) — Java interview videos

| Section | Topic |
|---|---|
| [Stream API coding questions](#stream-api-coding-questions) | filter, sort, map vs flatMap, distinct, groupingBy, max, skip |
| Weekend Q&A Part 1 | *Not added yet* |
| [Weekend Q&A Part 2](#weekend-qa-part-2-why-isnt-comparable-a-functional-interface) | Why isn't `Comparable` a functional interface? |

---

## Stream API coding questions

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

---

## Weekend Q&A Part 2: Why isn't `Comparable` a functional interface?

> **Core message:** `Comparator.compare(o1, o2)` takes **both** objects, so a lambda works naturally. `Comparable.compareTo(other)` compares **`this`** (the current object) with the argument, and a lambda has no "current object" to compare. That's why Java didn't mark `Comparable` as `@FunctionalInterface`: a lambda would break its design intent and mislead developers.

### Q. Why isn't `Comparable` a functional interface, even though it has one abstract method?

**Answer:** It's built around **`this`**, the current object, and a lambda has no access to it.

**1. What makes an interface functional**

- Exactly **one abstract method**.
- Any number of `default` and `static` methods.
- Methods from `Object` (`equals`, `hashCode`, `toString`) **don't count**.

**2. `Comparator` vs `Comparable`**

| | `Comparator` | `Comparable` |
|---|---|---|
| Annotated `@FunctionalInterface` | ✅ Yes | ❌ No |
| Abstract method | `compare(T o1, T o2)`: **two** arguments | `compareTo(T other)`: **one** argument |
| Its `equals()` | Overrides `Object`, so it doesn't count | — |
| Use for | **Custom** sorting (by ID, age, name…) | **Natural** sorting |

**3. With a lambda, `Comparator` works**

```java
Comparator<Student> byAge = (o1, o2) -> (int) (o1.getAge() - o2.getAge());   // age is a double → cast
students.stream().sorted(byAge).toList();   // ages 20, 22, 23 ✅
```

**4. With a lambda, `Comparable` doesn't really compare**

```java
Comparable<Student> c = o -> (int) o.getAge();   // compare o with... what?
c.compareTo(s1);                                 // returns 22: just the age, no comparison
```

- `compareTo` is meant to compare **`this`** with the argument. Inside a lambda there is no "current student", so the lambda just returns the argument's age.

**5. How `Comparable` is meant to be used: implemented by the class itself**

```java
public class Student implements Comparable<Student> {
    @Override
    public int compareTo(Student otherStudent) {
        return (int) (this.getAge() - otherStudent.getAge());   // this vs the argument
    }
}
```

**Interview answer:** *"Even though `Comparable` has one abstract method, it isn't marked as a functional interface because it relies on the object's own context, `this`, to work. A lambda doesn't give access to that, so marking it functional would break its design intent."*

> **Note:** the video says you *can't* write `Comparable` as a lambda. Strictly, `Comparable<Student> c = o -> ...;` **does compile**, because any interface with a single abstract method can be a lambda target, and the `@FunctionalInterface` annotation is optional. The real point is that such a lambda is **meaningless**: there's no `this` to compare, so Java deliberately left the annotation off.

### Weekend Q&A Part 2 quick-review questions

1. What are the rules for a functional interface?
2. Why doesn't `Comparator`'s `equals()` count as a second abstract method?
3. When do you use `Comparable` vs `Comparator`?
4. Why does a lambda work for `Comparator`?
5. Why doesn't a lambda make sense for `Comparable`?
6. How is `Comparable` meant to be used?
7. Does `Comparable<Student> c = o -> ...;` compile?

<details>
<summary>Answers</summary>

1. Exactly one abstract method; any number of default and static methods; methods from `Object` don't count.
2. It overrides `Object.equals`, and methods from `Object` are excluded.
3. `Comparable` for natural sorting; `Comparator` for custom sorting (by ID, age, name…).
4. `compare(o1, o2)` receives both objects, so the lambda can compare them.
5. `compareTo(other)` compares `this` with the argument, and a lambda has no "current object", so there's nothing to compare.
6. The class implements `Comparable<T>` and overrides `compareTo` to compare `this` with the argument.
7. Yes. It compiles (the annotation is optional), but it's meaningless, which is why Java didn't mark `Comparable` as `@FunctionalInterface`.

</details>
