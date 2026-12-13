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
for (int i = 0; i < n; i++) {                       // next greater element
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