# Greedy

## Pattern summary

**Signals:** "maximum/minimum number of", "can you reach", local choice that never needs undoing, intervals, gas/jump problems. If a counterexample breaks the local choice, it's DP instead.

| Variant | Idea | Example |
|---|---|---|
| Kadane (max subarray) | keep `current = max(x, current + x)` | 53, 152 |
| Reachability | track the farthest index reachable | 55, 45 |
| Running balance | reset the start when the tank goes negative | 134 |
| Sort then pick | sort by end (or value), take what fits | 435, 452, 621 |
| Two choices per step | track best-so-far of both | 122 |

```java
int maxSubArray(int[] nums) {                  // Kadane
    int current = nums[0], best = nums[0];
    for (int i = 1; i < nums.length; i++) {
        current = Math.max(nums[i], current + nums[i]);
        best = Math.max(best, current);
    }
    return best;
}

boolean canJump(int[] nums) {
    int farthest = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > farthest) return false;
        farthest = Math.max(farthest, i + nums[i]);
    }
    return true;
}
```

**Pitfalls:** be able to say *why* the greedy choice is safe (exchange argument); initialize with `nums[0]`, not 0, when all values can be negative.

## Problems

_Add solved problems here._
