# **Intersection of Two Linked Lists – Quick Revision Notes**

**Problem:** Find the intersection node of two singly linked lists.

**Important:** Intersection means both lists point to the exact same node in memory (reference), not just nodes with equal values.

## **1. Brute Force Approach**

**Logic:**

- Take each node from Linked List A.
- Traverse the entire Linked List B.
- Compare node references using `==`.
- If both references are equal, return that node.
- Otherwise, return `null`.

```
public ListNode getIntersectionNode(ListNode headA, ListNode headB) {

    ListNode tempA = headA;

    while (tempA != null) {

        ListNode tempB = headB;

        while (tempB != null) {

            if (tempA == tempB) {
                return tempA;
            }

            tempB = tempB.next;
        }

        tempA = tempA.next;
    }

    return null;
}
```

- **Time Complexity:** O(N × M)
- **Space Complexity:** O(1)

## **2. Better Approach – HashSet**

**Logic:**

1. Store all nodes of List A in a HashSet.
2. Traverse List B.
3. Check whether the current node exists in the HashSet.
4. If found, return that node.

```
public ListNode getIntersectionNode(ListNode headA, ListNode headB) {

    HashSet<ListNode> set = new HashSet<>();

    ListNode temp = headA;

    while (temp != null) {
        set.add(temp);
        temp = temp.next;
    }

    temp = headB;

    while (temp != null) {

        if (set.contains(temp)) {
            return temp;
        }

        temp = temp.next;
    }

    return null;
}
```

- **Time Complexity:** O(N + M) average
- **Space Complexity:** O(N)

## **3. Optimal Approach – Two Pointers**

Most important for interviews

**Logic:**

1. Initialize pointer `a = headA` and `b = headB`.
2. Move both pointers one step at a time.
3. If `a` reaches null, redirect it to `headB`.
4. If `b` reaches null, redirect it to `headA`.
5. Continue until `a == b`.
6. Return the intersection node or null.

```
public ListNode getIntersectionNode(ListNode headA, ListNode headB) {

    ListNode a = headA;
    ListNode b = headB;

    while (a != b) {

        a = (a == null) ? headB : a.next;

        b = (b == null) ? headA : b.next;
    }

    return a;
}
```

**Why does it work?**

- Pointer A travels A + B.
- Pointer B travels B + A.
- Both travel the same total distance.
- The difference in list lengths gets automatically compensated.
- If an intersection exists, both meet at the same node.
- If no intersection exists, both eventually become `null`.

**Complexity:**

- Time: O(N + M)
- Space: O(1)

## **4. Comparison**

| Approach     | Time     | Space |
| ------------ | -------- | ----- |
| Brute Force  | O(N × M) | O(1)  |
| HashSet      | O(N + M) | O(N)  |
| Two Pointers | O(N + M) | O(1)  |

## **5. Interview Script**

"I use two pointers, one starting at each linked list's head. Both move one step at a time. Whenever a pointer reaches the end of its list, I redirect it to the head of the other list. This ensures both pointers travel the same total distance. If an intersection exists, they meet at the exact intersection node. Otherwise, both become null. The time complexity is O(N + M), and space complexity is O(1)."

**Remember:** Always use `a == b`, not `a.val == b.val`, because we need to find the same node in memory, not just equal values.
