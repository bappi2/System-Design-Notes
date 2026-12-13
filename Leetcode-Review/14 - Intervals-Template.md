# Intervals

## Pattern summary

**Signals:** meetings, ranges `[start, end]`, overlap, merge, insert, "minimum rooms", "remove to make non-overlapping".

| Variant | Sort by | Idea | Example |
|---|---|---|---|
| Merge overlapping | start | extend the last merged end while `start <= lastEnd` | 56 |
| Insert one | (already sorted) | add before, merge overlapping, add after | 57 |
| Remove fewest to stop overlap | **end** | keep the interval that ends first | 435, 452 |
| Rooms / max overlap | start (min-heap of ends) or sweep over sorted starts and ends | 253 |
| Intersections | two pointers on two sorted lists | 986 |

```java
int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
    List<int[]> merged = new ArrayList<>();
    for (int[] cur : intervals) {
        if (merged.isEmpty() || merged.get(merged.size() - 1)[1] < cur[0]) {
            merged.add(cur);
        } else {
            merged.get(merged.size() - 1)[1] = Math.max(merged.get(merged.size() - 1)[1], cur[1]);
        }
    }
    return merged.toArray(new int[0][]);
}
```

**Pitfalls:** decide whether touching intervals (`[1,2]` and `[2,3]`) overlap; sort by start to merge but by end for the greedy "keep the most" problems; `a[0] - b[0]` can overflow, so use `Integer.compare`.

## Problems

_Add solved problems here._
