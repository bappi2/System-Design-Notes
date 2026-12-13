# Heap / Priority Queue

## Pattern summary

**Signals:** "top K", "Kth largest/smallest", "closest K", merge K sorted lists, running median, scheduling by priority.

| Variant | Heap | Example |
|---|---|---|
| K largest | **min**-heap of size k (poll when size > k) | 215, 703, 347 |
| K smallest / closest | **max**-heap of size k | 973 |
| Merge K sorted | min-heap of the current head of each list | 23 |
| Running median | max-heap (lower half) + min-heap (upper half), balance sizes | 295 |
| Greedy scheduling | max-heap by count, with a cooldown queue | 621 |

```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();                 // smallest on top
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
PriorityQueue<int[]> byDist = new PriorityQueue<>((a, b) -> Integer.compare(dist(b), dist(a)));

for (int x : nums) {               // Kth largest
    minHeap.offer(x);
    if (minHeap.size() > k) minHeap.poll();
}
return minHeap.peek();
```

**Pitfalls:** `(a, b) -> a - b` can overflow with large values, so prefer `Integer.compare(a, b)`; `offer`/`poll` are O(log n), `peek` is O(1); iterating a `PriorityQueue` is **not** in sorted order.

## Problems

_Add solved problems here._
