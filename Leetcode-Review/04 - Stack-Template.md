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
                    result[stack.peek()] += t - prev;
                }
                stack.push(id);
                prev = t;
            }
            else {
                result[stack.pop()] += t - prev + 1;
                prev = t + 1;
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
