# Stack (and Queue)

## Pattern summary

**Signals:** matching brackets, "most recent", undo, nested structure, "next greater/smaller element", evaluate an expression, function call logs.

| Variant | Idea | Example |
|---|---|---|
| Matching pairs | push opens, pop and compare on close | 20 |
| Monotonic stack | keep indices in increasing/decreasing order; pop while the new value breaks it | 739, 84, 853 |
| Expression evaluation | push operands, pop two on an operator | 150 |
| Stack of state | push (value, min) or a frame per call | 155, 636 |
| Stack ↔ queue | stack from queues: rotate on push; queue from stacks: in/out stacks | 225, 232 |

```java
Deque<Integer> stack = new ArrayDeque<>();          // prefer ArrayDeque over Stack
int[] answer = new int[n];
for (int i = 0; i < n; i++) {                       // monotonic DECREASING stack → next greater element
    while (!stack.isEmpty() && nums[i] > nums[stack.peek()]) {
        int j = stack.pop();
        answer[j] = i - j;                          // distance to next greater (739)
    }
    stack.push(i);
}
```

**Pitfalls:** check `isEmpty()` before `pop()`/`peek()`; `java.util.Stack` is synchronized and legacy, so use `ArrayDeque`; store **indices** in a monotonic stack when you need distances.

---

### 636. Exclusive Time of Functions
**Key idea:** a timestamp is a **unit of time**, not a point. `start:t` begins at the *start* of unit t; `end:t` finishes at the *end* of unit t (unit t is included).
`prev` = the first time unit not yet credited to anyone.
- On `start:t`: the running function (stack top) owns units `prev .. t-1` → `t - prev` units. Then `prev = t`.
- On `end:t`: the ending function owns units `prev .. t` **inclusive** → `t - prev + 1` units. Unit t is now used, so the next free unit is `prev = t + 1`.

Trace: `n=2, ["0:start:0","1:start:2","1:end:5","0:end:6"]` → `[3, 4]`

| Log | Action | Credit | prev after |
|---|---|---|---|
| 0:start:0 | stack empty, push 0 | — | 0 |
| 1:start:2 | fn 0 ran units 0–1 | result[0] += 2 − 0 = **2** | 2 |
| 1:end:5 | fn 1 ran units 2–5 (inclusive) | result[1] += 5 − 2 + 1 = **4** | 6 |
| 0:end:6 | fn 0 ran unit 6 | result[0] += 6 − 6 + 1 = **1** → 3 | 7 |

Trace 2 (recursive calls of the same function): `n=1, ["0:start:0","0:start:2","0:end:5","0:start:6","0:end:6","0:end:7"]` → `[8]`

| Log | Action | Credit | prev after |
|---|---|---|---|
| 0:start:0 | stack empty, push 0 (outer call) | — | 0 |
| 0:start:2 | outer call ran units 0–1, push 0 (inner call) | result[0] += 2 − 0 = **2** | 2 |
| 0:end:5 | inner call ran units 2–5 (inclusive), pop | result[0] += 5 − 2 + 1 = **4** → 6 | 6 |
| 0:start:6 | outer call ran no units (6 − 6 = 0), push 0 (second inner call) | result[0] += 6 − 6 = **0** → 6 | 6 |
| 0:end:6 | second inner call ran unit 6, pop | result[0] += 6 − 6 + 1 = **1** → 7 | 7 |
| 0:end:7 | outer call ran unit 7, pop | result[0] += 7 − 7 + 1 = **1** → 8 | 8 |

Every unit 0–7 is credited exactly once, so the total is 8. A function that calls itself still works, because the stack holds one entry per active call, not one per function id.

```java
    public int[] exclusiveTime(int n, List<String> logs) {
        int[] result = new int[n]; 
        Stack<Integer> stack = new Stack<>(); 
        int prev = 0; 

        for (String log: logs) {
            String[] parts = log.split(":"); 
            int id = Integer.parseInt(parts[0]); 
            String type = parts[1]; 
            int t = Integer.parseInt(parts[2]);

            if (type.equals("start")) {
                if (!stack.isEmpty()) {
                    result[stack.peek()] += t - prev;      // paused fn ran units prev..t-1
                }
                stack.push(id);
                prev = t;
            }
            else {
                result[stack.pop()] += t - prev + 1;   // ending fn ran units prev..t (end is inclusive)
                prev = t + 1;                          // unit t is used; next free unit is t+1
            }
        }
       
        return result;
    }
```

### 20. Valid Parentheses
```java
    public boolean isValid(String s) {
        Map<Character, Character> seen = new HashMap<>(); 
        seen.put('(', ')');
        seen.put('{', '}');
        seen.put('[', ']');

        Stack<Character> stack = new Stack<>(); 
        for (char c : s.toCharArray()) {
            if (seen.containsKey(c)) {
                stack.push(seen.get(c));
            }
            else {
                char curr = stack.isEmpty() ? '#' : stack.pop();
                if (c != curr) {
                    return false;
                }
            }
        }
        return stack.isEmpty();

    }
```

### 225. Implement Stack using Queues
Rotate on every push so the newest element is always at the front of the queue.
Push O(n), pop/top/empty O(1).
```java
class MyStack {
    private final Queue<Integer> q = new LinkedList<>();

    public void push(int x) {
        q.offer(x);
        for (int i = 0; i < q.size() - 1; i++) {   // move the older elements behind x
            q.offer(q.poll());
        }
    }

    public int pop()       { return q.poll(); }
    public int top()       { return q.peek(); }
    public boolean empty() { return q.isEmpty(); }
}

// Two-queue version: push into the empty q2, pour q1 in behind it, then swap
class MyStackTwoQueues {
    private Queue<Integer> q1 = new LinkedList<>();
    private Queue<Integer> q2 = new LinkedList<>();

    public void push(int x) {
        q2.offer(x);
        while (!q1.isEmpty()) q2.offer(q1.poll());
        Queue<Integer> tmp = q1; q1 = q2; q2 = tmp;
    }

    public int pop()       { return q1.poll(); }
    public int top()       { return q1.peek(); }
    public boolean empty() { return q1.isEmpty(); }
}
```

Trace (two-queue version): push 1, push 2, push 3, pop, top. Queues are shown front → back.

| Call | Step 1: `q2.offer(x)` | Step 2: pour q1 into q2 | Step 3: swap | Returns |
|---|---|---|---|---|
| push(1) | q2 = [1] | q1 is empty, nothing to pour | q1 = [1], q2 = [] | — |
| push(2) | q2 = [2] | q2 = [2, 1] | q1 = [2, 1], q2 = [] | — |
| push(3) | q2 = [3] | q2 = [3, 2, 1] | q1 = [3, 2, 1], q2 = [] | — |
| pop() | `q1.poll()` | | q1 = [2, 1] | **3** |
| top() | `q1.peek()` | | q1 = [2, 1] | **2** |

The newest element always ends up at the **front** of q1, so `poll()` and `peek()` behave like a stack's `pop()` and `peek()`. q2 is always empty between calls.

### 232. Implement Queue using Stacks
Push onto `in`. Pop from `out`; only when `out` is empty, pour all of `in` into it (this reverses the order).
Amortized O(1): each element moves from `in` to `out` once.
```java
class MyQueue {
    private final Deque<Integer> in = new ArrayDeque<>();
    private final Deque<Integer> out = new ArrayDeque<>();

    public void push(int x) { in.push(x); }

    public int pop() {
        peek();
        return out.pop();
    }

    public int peek() {
        if (out.isEmpty()) {
            while (!in.isEmpty()) out.push(in.pop());
        }
        return out.peek();
    }

    public boolean empty() { return in.isEmpty() && out.isEmpty(); }
}
```

### 155. Min Stack
Store the current minimum with every value, so `getMin()` is O(1) even after pops.
```java
class MinStack {
    private final Deque<int[]> stack = new ArrayDeque<>();   // {value, minSoFar}

    public void push(int val) {
        int min = stack.isEmpty() ? val : Math.min(val, stack.peek()[1]);
        stack.push(new int[]{val, min});
    }

    public void pop()    { stack.pop(); }
    public int top()     { return stack.peek()[0]; }
    public int getMin()  { return stack.peek()[1]; }
}
```

Trace: push(-2), push(0), push(-3), getMin, pop, top, getMin. Stack shown **top → bottom** as `{value, minSoFar}`.

| Call | Stack after | Returns |
|---|---|---|
| push(-2) | {-2, -2} | — |
| push(0) | {0, **-2**}, {-2, -2} | — (min stays -2) |
| push(-3) | {-3, **-3**}, {0, -2}, {-2, -2} | — (new min -3) |
| getMin() | unchanged | **-3** |
| pop() | {0, -2}, {-2, -2} | — |
| top() | unchanged | **0** |
| getMin() | unchanged | **-2** (old min comes back for free) |

### 150. Evaluate Reverse Polish Notation
Push numbers. On an operator, pop two: the **first pop is the right operand**.
```java
    public int evalRPN(String[] tokens) {
        Deque<Integer> stack = new ArrayDeque<>();
        for (String t : tokens) {
            switch (t) {
                case "+" -> stack.push(stack.pop() + stack.pop());
                case "*" -> stack.push(stack.pop() * stack.pop());
                case "-" -> { int b = stack.pop(), a = stack.pop(); stack.push(a - b); }
                case "/" -> { int b = stack.pop(), a = stack.pop(); stack.push(a / b); }   // truncates toward zero
                default  -> stack.push(Integer.parseInt(t));
            }
        }
        return stack.pop();
    }
```
**Caution for interviews:** the arrow syntax (`case "+" ->`) needs Java 14+. If a coding platform runs Java 8 or 11, it won't compile. LeetCode uses a recent Java, but some company assessment platforms don't. The classic version works on any Java version (don't forget each `break`):
```java
switch (t) {
    case "+": stack.push(stack.pop() + stack.pop()); break;
    case "*": stack.push(stack.pop() * stack.pop()); break;
    case "-": { int b = stack.pop(), a = stack.pop(); stack.push(a - b); break; }
    case "/": { int b = stack.pop(), a = stack.pop(); stack.push(a / b); break; }
    default:  stack.push(Integer.parseInt(t));
}
```
**Note: division by zero.** LeetCode 150 guarantees no division by zero, so the solutions above skip the check. In Java, `int / 0` throws `ArithmeticException` (only `double` gives Infinity). In an interview, say "the problem guarantees it, but in production I'd guard it":
```java
case "/": {
    int b = stack.pop(), a = stack.pop();
    if (b == 0) throw new ArithmeticException("Division by zero in expression");
    stack.push(a / b);
    break;
}
```

Trace: `["4","13","5","/","+"]` → `6`. Stack shown bottom → top.

| Token | Action | Stack after |
|---|---|---|
| "4" | push 4 | [4] |
| "13" | push 13 | [4, 13] |
| "5" | push 5 | [4, 13, 5] |
| "/" | b = pop() = **5**, a = pop() = **13**, push 13 / 5 = 2 | [4, 2] |
| "+" | b = 2, a = 4, push 4 + 2 = 6 | [6] |
| end | return pop() | **6** |

The first pop is the **right** operand: 13 / 5, not 5 / 13.

### 739. Daily Temperatures
Monotonic decreasing stack of **indices**. When a warmer day arrives, it is the answer for every colder day still on the stack.
O(n): each index is pushed and popped once.
```java
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] answer = new int[n];
        Deque<Integer> stack = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {
            while (!stack.isEmpty() && temperatures[i] > temperatures[stack.peek()]) {
                int j = stack.pop();
                answer[j] = i - j;
            }
            stack.push(i);
        }
        return answer;   // days with no warmer day stay 0
    }
```

Trace: `[73,74,75,71,69,72,76,73]` → `[1,1,4,2,1,1,0,0]`. Stack holds indices, shown bottom → top as `index(temp)`.

| i | temp | Popped (answer[j] = i − j) | Stack after |
|---|---|---|---|
| 0 | 73 | — | 0(73) |
| 1 | 74 | 0(73) → 1 | 1(74) |
| 2 | 75 | 1(74) → 1 | 2(75) |
| 3 | 71 | — (71 < 75) | 2(75), 3(71) |
| 4 | 69 | — (69 < 71) | 2(75), 3(71), 4(69) |
| 5 | 72 | 4(69) → 1, 3(71) → 2 | 2(75), 5(72) |
| 6 | 76 | 5(72) → 1, 2(75) → 4 | 6(76) |
| 7 | 73 | — | 6(76), 7(73) |

Indices 6 and 7 are never popped, so their answer stays 0. The stack is always decreasing from bottom to top.

### 71. Simplify Path
Split on `/`. `..` pops a folder (if any), `.` and empty strings (from `//`) are skipped, anything else is pushed.
`push` adds to the front of the deque, so `pollLast()` reads the folders back oldest-first to build the path.
O(n) time and space.
```java
class Solution {
    public String simplifyPath(String path) {
        Deque<String> stack = new LinkedList<>(); 

        for (String str : path.split("/")) {
            if ( str.equals("..")) {
                if (!stack.isEmpty()) {
                    stack.pop();
                }
            }
            else if (str.equals(".") || str.equals("")) {
                continue;
            }
            else {
                stack.push(str);
            }
        }

        StringBuilder sb = new StringBuilder(); 
        if (stack.isEmpty()) {
            sb.append("/");
        }
        while (!stack.isEmpty()) {
            sb.append("/")
            .append(stack.pollLast());
        }
        return sb.toString();
    }
}
```

Trace: `"/a/./b/../../c/"` → `"/c"`. Java's `split("/")` gives `["", "a", ".", "b", "..", "..", "c"]` (trailing empty strings are dropped). Stack shown oldest → newest.

| Part | Action | Stack after |
|---|---|---|
| "" | skip (leading `/`) | [] |
| "a" | push | [a] |
| "." | skip (current folder) | [a] |
| "b" | push | [a, b] |
| ".." | pop b | [a] |
| ".." | pop a | [] |
| "c" | push | [c] |
| build | `pollLast()` oldest first: "/" + "c" | **"/c"** |

### 227. Basic Calculator II
Keep the **previous** operator in `sign`. When a number ends, apply that operator:
`+` pushes `num`, `-` pushes `-num`, `*` and `/` combine with the top of the stack right away (higher precedence).
At the end, everything on the stack is added up. O(n) time and space.
- The `i == n - 1` check makes sure the last number is applied.
- Spaces are skipped, except at the last index, so a trailing number is still processed.
- Integer division truncates toward zero, which is what the problem expects.
```java
class Solution {
    public int calculate(String s) {
        Deque<Integer> stack = new ArrayDeque<>(); 
        int num = 0; 
        char sign = '+'; 

        char[] sArray = s.toCharArray(); 
        int n = sArray.length; 
        for (int i = 0; i < n; i++) {
            char c = sArray[i]; 
            if (i != n -1 && c == ' ') {
                continue; 
            }
            if (Character.isDigit(c)) {
                num = num * 10 + c - '0'; 
            }
            if (!Character.isDigit(c) || i == n -1) {
                
                if (sign == '+') {
                    stack.push(num);
                }
                if (sign == '-') {
                    stack.push(-num);
                }
                if (sign == '*') {
                    stack.push(stack.pop() * num);
                }
                if (sign == '/') {
                    stack.push(stack.pop() / num);
                }
                sign = c; 
                num = 0; 
            }
        }
        int result = 0; 
        for (int val : stack) {
            result += val; 
        }
        return result; 
    }
}
```

Trace: `"14-3/2"` → `13`. `sign` is the operator **before** the current number; it's applied when the number ends.

| i | char | num when applied | sign applied | Stack after | sign becomes |
|---|---|---|---|---|---|
| 0–1 | '1','4' | (building 14) | — | [] | + |
| 2 | '-' | 14 | + → push 14 | [14] | - |
| 3 | '3' | (building 3) | — | [14] | - |
| 4 | '/' | 3 | - → push -3 | [14, -3] | / |
| 5 | '2' (last index) | 2 | / → pop -3, push -3 / 2 = **-1** | [14, -1] | — |
| end | sum the stack | | | 14 + (-1) = **13** | |

`-3 / 2` is `-1` in Java (truncates toward zero), which is what the problem expects.
