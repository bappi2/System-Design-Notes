# Java Weekend Q&A — Javatechie

**Source:** [Javatechie](https://www.youtube.com/@Javatechie) — Weekend Q&A series (viewer-submitted interview questions)

| Part | Question |
|---|---|
| 1 | *Not added yet* |
| [2](#part-2) | Why isn't `Comparable` a functional interface, even though it has one abstract method? |

---

## Part 2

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

### Part 2 quick-review questions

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
