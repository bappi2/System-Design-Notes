# Linked List

## Pattern summary

**Signals:** reverse, merge, cycle, middle node, "nth from end", reorder, copy with pointers.

| Variant | Idea | Example |
|---|---|---|
| Dummy head | `ListNode dummy = new ListNode(0, head)` so head changes need no special case | 21, 19, 2 |
| Reverse | `prev`, `curr`, `next` three-pointer loop | 206, 143 |
| Fast/slow pointers | slow moves 1, fast moves 2: middle node or cycle | 141, 876, 143 |
| Gap of n | advance fast n steps, then move both | 19 |
| HashMap of old → new | copy nodes, then wire pointers | 138 |
| LRU | HashMap + doubly linked list | 146 |

```java
ListNode reverse(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}

ListNode middle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```

**Pitfalls:** save `next` before you rewire; check `fast != null && fast.next != null`; return `dummy.next`, not `head`.

## Problems

_Add solved problems here._
