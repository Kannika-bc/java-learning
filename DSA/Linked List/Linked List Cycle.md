# **LeetCode 141 – Linked List Cycle**

**Problem:** Given the head of a linked list, determine whether the linked list contains a cycle.

A cycle exists when a node's `next` pointer points to a previously visited node instead of `null`.

## **1. Understanding the problem**

**Without cycle**

**1**

**2**

**3**

**4**

**NULL**

No cycle

**With cycle**

**1**

**2**

**3**

**4**

**↩ 2**

Cycle exists

Node 4 points back to node 2.

## **2. Brute Force Approach – HashSet**

**Intuition:**

Store every visited node in a HashSet.

1. Start traversing from head.
2. Check whether the current node is already present in the HashSet.
3. If present, a cycle exists. Return `true`.
4. Otherwise, add the current node to the HashSet.
5. Move to the next node.
6. If we reach `null`, there is no cycle. Return `false`.

### **Java Code**

```
public boolean hasCycle(ListNode head) {

    HashSet<ListNode> set = new HashSet<>();

    ListNode temp = head;

    while (temp != null) {

        // Node already visited means cycle exists
        if (set.contains(temp)) {
            return true;
        }

        // Store current node reference
        set.add(temp);

        temp = temp.next;
    }

    return false;
}
```

**Complexity:**

- Time: O(N) – Each node is visited once on average.
- Space: O(N) – HashSet stores visited nodes.

**Important:** Store node references, not node values. Two different nodes can have the same value.

## **3. Optimal Approach – Floyd's Cycle Detection Algorithm**

Optimal – Slow and Fast Pointers

**Intuition:**

Use two pointers:

- Slow pointer moves one step at a time.
- Fast pointer moves two steps at a time.

There are two possibilities:

**Case 1: No cycle**

Fast pointer eventually reaches `null`.

**Case 2: Cycle exists**

Fast pointer eventually catches up with the slow pointer inside the cycle.

Why?

Think of two runners running on a circular track. One runs faster than the other. Eventually, the faster runner catches the slower runner.

### **Java Code**

```
public boolean hasCycle(ListNode head) {

    ListNode slow = head;
    ListNode fast = head;

    while (fast != null && fast.next != null) {

        slow = slow.next;
        fast = fast.next.next;

        if (slow == fast) {
            return true;
        }
    }

    return false;
}
```

### **Dry Run**

Consider:

```
1 → 2 → 3 → 4
    ↑       ↓
    6 ← 5 ←
```

Node 4 eventually connects back to node 2.

| Iteration | Slow | Fast |
| --------- | ---- | ---- |
| Initial   | 1    | 1    |
| 1         | 2    | 3    |
| 2         | 3    | 5    |
| 3         | 4    | 3    |
| 4         | 5    | 5    |

Both pointers meet at node 5.

Therefore, return `true`.

**Complexity:**

- Time: O(N)
- Space: O(1)

## **4. Why do we check&#x20;**`fast != null && fast.next != null`**?**

```
while (fast != null && fast.next != null)
```

We need to check two conditions:

1. `fast != null`: Fast pointer should not be null.
2. `fast.next != null`: Fast pointer should have another node to move two steps.

Otherwise, accessing `fast.next.next` can cause a NullPointerException.

## **5. Comparison of approaches**

| Approach                    | Time | Space |
| --------------------------- | ---- | ----- |
| Brute Force (HashSet)       | O(N) | O(N)  |
| Optimal (Floyd's Algorithm) | O(N) | O(1)  |

## **6. Important interview points**

- Cycle means a node points back to an already visited node.
- HashSet identifies repeated node references.
- Floyd's algorithm uses slow and fast pointers.
- Slow moves one step; fast moves two steps.
- If they meet, a cycle exists.
- If fast reaches null, no cycle exists.
- Always compare nodes using `slow == fast`, not `slow.val == fast.val`.

## **7. Interview explanation**

"I would solve this problem using Floyd's Cycle Detection Algorithm. I initialize two pointers, slow and fast, at the head. The slow pointer moves one step, while the fast pointer moves two steps. If a cycle exists, the fast pointer will eventually catch up with the slow pointer, and both will point to the same node. If there is no cycle, the fast pointer will eventually reach null. This solution takes O(N) time and O(1) auxiliary space."

## **8. Related LeetCode problems**

After understanding this problem, practice these in order:

1. Linked List Cycle – 141 (Current problem)
2. Linked List Cycle II – 142 (Find the starting node of the cycle)
3. Find the Duplicate Number – 287 (Apply Floyd's algorithm to an array)

**Remember:** LeetCode 141 asks whether a cycle exists. LeetCode 142 asks where the cycle starts.
