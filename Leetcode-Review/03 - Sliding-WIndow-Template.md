# Sliding Window

## Pattern summary

**Signals:** contiguous subarray or substring, "longest/shortest/max/min window", "at most K", "without repeating", fixed window size k.

| Variant | Rule | Example |
|---|---|---|
| Fixed size k | add `right`, remove `right - k` | 643, 239 (with deque) |
| Variable, grow then shrink | expand `right`; while invalid, shrink `left` | 3, 424, 209 |
| Variable with counts | `int[26]`/map of counts, compare to target counts | 567, 76 |
| Max/min in window | monotonic `Deque<Integer>` of indices | 239 |

```java
int left = 0, best = 0;
Map<Character, Integer> count = new HashMap<>();
for (int right = 0; right < s.length(); right++) {
    count.merge(s.charAt(right), 1, Integer::sum);        // 1. expand
    while (windowIsInvalid(count)) {                       // 2. shrink until valid
        count.merge(s.charAt(left), -1, Integer::sum);
        left++;
    }
    best = Math.max(best, right - left + 1);              // 3. record answer
}
```

**Pitfalls:** window length is `right - left + 1`; update the answer at the right moment (after shrinking for "longest", inside the shrink loop for "shortest"); 3 Longest Substring is in `01 - Array-HashMap-Template.md` too.

---

### 3. Longest Substring Without Repeating Characters
```java
    public int lengthOfLongestSubstring(String s) {
        int max = 0; 
        int left = 0; 
        Map<Character, Integer> seen = new HashMap<>(); 

        for (int right = 0; right < s.length(); right++) {
            char current = s.charAt(right); 
            // window broken? 
            if (seen.containsKey(current)) {
                left = Math.max(left, seen.get(current));
            }
            seen.put(current, right + 1);
            // update result 
            max = Math.max(max, right - left + 1);
        }
        return max; 
    }
```
