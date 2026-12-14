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

### 76. Minimum Window Substring (Hard)
Count what `t` needs (`tMap`) and track how many characters are still `required`.
- **Expand:** add `s[right]`. If that character is still needed (`window count <= t count`), `required--`.
- **Shrink while valid** (`required == 0`): record the window, remove `s[left]`; if that drops it below what `t` needs, `required++`. Then `left++`.
- Extra copies of a character don't change `required`, which is why the `<=` and `<` checks matter.

O(|s| + |t|) time. Return `""` if no window was ever valid.
```java
class Solution {
    public String minWindow(String s, String t) {
        int minWindow = Integer.MAX_VALUE; 
        int minStart = 0; 
        Map<Character, Integer> tMap = new HashMap<>(); 
        for (int i = 0; i < t.length(); i++) {
            tMap.put(t.charAt(i), tMap.getOrDefault(t.charAt(i), 0) + 1);
        } 
        int required = t.length(); 
        int left = 0; 
        Map<Character, Integer> windowMap = new HashMap<>(); 
        for (int right = 0; right < s.length(); right++) {
            char current = s.charAt(right); 
            windowMap.put(current, windowMap.getOrDefault(current, 0) + 1);

            if (tMap.containsKey(current) && windowMap.get(current) <= tMap.get(current)) {
                required--;
            }
            while (required == 0) {
                // update result 
                if (minWindow > right - left + 1) {
                    minWindow = right - left + 1; 
                    minStart = left; 
                }
                // shrink window
                char leftChar = s.charAt(left); 
                windowMap.put(leftChar, windowMap.get(leftChar) - 1); 
                if (tMap.containsKey(leftChar) && windowMap.get(leftChar) < tMap.get(leftChar)) {
                    required++; 
                }
                left++; 

            }

        }
        return minWindow == Integer.MAX_VALUE ? "" : s.substring(minStart, minStart + minWindow);
    }
}
```

### 424. Longest Repeating Character Replacement
A window is valid if the characters that are **not** the most frequent one can all be replaced:
`windowLength - maxFreq <= k`. Expand `right`; while the window is invalid, shrink from `left`.
- `maxFreq` is never decreased when shrinking. That's fine: a stale (too high) `maxFreq` can only keep the window the same size, never report a longer answer than really exists, because `max` only grows when a truly higher `maxFreq` appears.
- With uppercase letters only, `int[26]` works in place of the HashMap.

O(n) time, O(26) space.
```java
class Solution {
    public int characterReplacement(String s, int k) {
        int max = 0; 
        Map<Character, Integer> freq = new HashMap<>();
        int maxFreq = 0; 
        int left = 0; 
        for (int right = 0; right < s.length(); right++) {
            freq.put(s.charAt(right), freq.getOrDefault(s.charAt(right), 0) + 1);
            maxFreq = Math.max(maxFreq, freq.get(s.charAt(right)));
            // valid window: right - left + 1 - maxFreq <= k 

            while (!(right - left + 1 - maxFreq <= k)) {
                // not valid window .. shrink from left 
                char leftC = s.charAt(left); 
                freq.put(leftC, freq.get(leftC) - 1);
                left++;
            }

            max = Math.max(max, right - left + 1);
        }
        return max; 
    }
}
```

### 904. Fruit Into Baskets
Longest subarray with **at most 2 distinct values** (same as "longest substring with at most K distinct characters", k = 2).
Count each value in the window; when there are more than k distinct values, drop from the left and remove a value once its count hits 0.

**`if` instead of `while`:** this window never shrinks, it only slides. When it becomes invalid, it moves right by one and keeps its size, so `max` is never raised by an invalid window. The answer is still correct; a `while` version is also correct and easier to explain in an interview.

O(n) time, O(k) space.
```java
class Solution {
    public int totalFruit(int[] fruits) {
        int max = 0; 
        int k = 2; 
        Map<Integer, Integer> freq = new HashMap<>(); 
        int left = 0; 
        for (int right = 0; right < fruits.length; right++) {
            freq.put(fruits[right], freq.getOrDefault(fruits[right], 0) + 1);
            if (freq.size() > k) {
                // shrink window
                int leftF = fruits[left]; 
                freq.put(leftF, freq.get(leftF) -1);
                if (freq.get(leftF) == 0){
                    freq.remove(leftF);
                }
                left++;
            }
            // window is valid, or the same size as the best valid one so far
            max = Math.max(max, right - left + 1);
        }
        return max;
    }
}
```

### 239. Sliding Window Maximum (Hard)
Monotonic **decreasing deque of indices**: the front is always the index of the window's maximum.
For each `i`:
1. **Front:** drop the front index if it has left the window (`< i - k + 1`). An `if` is enough, since only one index leaves per step.
2. **Back:** pop smaller values from the back. They can never be a maximum while `nums[i]` is in the window.
3. Add `i` at the back.
4. Once the first full window is reached (`i >= k - 1`), the answer is `nums[deque.peekFirst()]`.

O(n) time: each index enters and leaves the deque once. O(k) space.
```java
class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        int [] result = new int[nums.length - k + 1]; 
        // for index monotonically decreasing 
        Deque<Integer> deque = new LinkedList<>(); 
        for (int i = 0; i < nums.length; i++) {
            // check index in the window 
            if (!deque.isEmpty() && deque.peekFirst() < i - k + 1) {
                deque.pollFirst();
            }
            // check monotonically decreasing 
            while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i]) {
                deque.pollLast();
            }
            // add index at the end  
            deque.offerLast(i); 
            // add to result if window 
            if (i - k + 1 >= 0) {
                result[i - k + 1] = nums[deque.peekFirst()];
            }
        } 
        return result;
    }
}
```
