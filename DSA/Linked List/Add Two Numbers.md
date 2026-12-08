# **Add Two Numbers – Quick Revision Notes (LeetCode 2)**

**Problem:** Add two numbers represented by two linked lists. Each node contains one digit, and digits are stored in reverse order.

Example:

```
l1 = 2 -> 4 -> 3
l2 = 5 -> 6 -> 4

Output = 7 -> 0 -> 8

342 + 465 = 807
```

## **1. Core Logic**

- Use a `dummy` node to simplify result creation.
- Use `curr` to build the result list.
- Use `carry` to store overflow.
- Traverse both lists until both are exhausted and carry is zero.
- Calculate digit using `% 10`.
- Calculate carry using `/ 10`.

## **2. Important Code**

```
ListNode dummy = new ListNode(-1);
ListNode curr = dummy;

int carry = 0;

while (l1 != null || l2 != null || carry != 0) {

    int sum = carry;

    if (l1 != null) {
        sum += l1.val;
        l1 = l1.next;
    }

    if (l2 != null) {
        sum += l2.val;
        l2 = l2.next;
    }

    carry = sum / 10;

    curr.next = new ListNode(sum % 10);
    curr = curr.next;
}

return dummy.next;
```

## **3. Dry Run**

| l1 | l2 | Carry | Sum | Digit |
| -- | -- | ----- | --- | ----- |
| 2  | 5  | 0     | 7   | 7     |
| 4  | 6  | 0     | 10  | 0     |
| 3  | 4  | 1     | 8   | 8     |

Result: `7 → 0 → 8`

## **4. Interview Important Points**

\| Concept | Explanation |\
\|---|---|\
\| `dummy` | Avoids special handling of first node |\
\| `curr` | Tracks result's last node |\
\| `carry` | Stores overflow |\
\| `sum % 10` | Extracts digit |\
\| `sum / 10` | Calculates carry |\
\| `||` | Continue if either list has nodes |\
\| `carry != 0` | Handles remaining carry |

## **5. Complexity**

- **Time:** O(max(n, m))
- **Auxiliary Space:** O(1)
- **Output Space:** O(max(n, m) + 1)

## **6. Common Mistakes**

1. Forgetting to check `null` before accessing `l1.val` or `l2.val`.
2. Forgetting to advance pointers independently.
3. Forgetting the remaining carry.
4. Returning `dummy` instead of `dummy.next`.

**Remember this pattern:**

```
digit = sum % 10;
carry = sum / 10;
```

This is the key mathematical logic behind the problem.
