# **Palindrome Linked List – Quick Revision Notes**

**Problem:** Given the head of a singly linked list, check whether it is a palindrome.

A palindrome reads the same forward and backward.

Example:

```
1 → 2 → 2 → 1
Output: true

1 → 2 → 3
Output: false
```

## **1. Brute Force – ArrayList Approach**

**Idea:** Store all linked list elements in an ArrayList and compare from both ends.

**Steps:**

1. Traverse the linked list and store values in an ArrayList.
2. Use two pointers: `left = 0` and `right = size - 1`.
3. Compare `arr[left]` and `arr[right]`.
4. If they differ, return false.
5. Move left forward and right backward.
6. If all elements match, return true.

```
public boolean isPalindrome(ListNode head) {
    ArrayList<Integer> arr = new ArrayList<>();

    while (head != null) {
        arr.add(head.val);
        head = head.next;
    }

    int left = 0;
    int right = arr.size() - 1;

    while (left < right) {
        if (!arr.get(left).equals(arr.get(right))) {
            return false;
        }
        left++;
        right--;
    }

    return true;
}
```

**Complexity:**

- Time: O(n)
- Space: O(n)

## **2. Stack Approach**

**Idea:** A stack follows LIFO (Last In First Out). It reverses the order of elements, allowing us to compare the original list with its reverse.

**Steps:**

1. Traverse the linked list and push all values into a stack.
2. Traverse the linked list again.
3. Pop an element from the stack.
4. Compare it with the current node's value.
5. If they differ, return false.
6. If all match, return true.

```
public boolean isPalindrome(ListNode head) {
    Stack<Integer> stack = new Stack<>();

    ListNode temp = head;

    while (temp != null) {
        stack.push(temp.val);
        temp = temp.next;
    }

    temp = head;

    while (temp != null) {
        if (temp.val != stack.pop()) {
            return false;
        }
        temp = temp.next;
    }

    return true;
}
```

**Complexity:**

- Time: O(n)
- Space: O(n)

## **3. Optimal Approach – Find Middle + Reverse Second Half**



Optimal

**Your submitted approach**



**Idea:** Find the middle of the linked list, reverse the second half, and compare both halves.

### **Step 1: Initialize slow and fast pointers**

```
ListNode slow = head;
ListNode fast = head;
ListNode temp = head;
```

- `slow` moves one step.
- `fast` moves two steps.
- `temp` is used to traverse the original first half during comparison.

### **Step 2: Find the middle**

```
while (fast.next != null && fast.next.next != null) {
    slow = slow.next;
    fast = fast.next.next;
}
```

When the loop ends, `slow` points to the middle node (for odd length) or the first middle node (for even length).

### **Step 3: Reverse the second half**

```
ListNode newNode = reverseLinkedList(slow.next);
```

Example:

Before:

```
1 → 2 → 3 → 2 → 1
        ↑
       slow
```

After reversing the second half:

```
1 → 2 → 3     1 → 2
                    ↑
                 newNode
```

### **Step 4: Compare both halves**

```
while (newNode != null) {
    if (temp.val != newNode.val) {
        return false;
    }

    temp = temp.next;
    newNode = newNode.next;
}
```

- Compare the first half with the reversed second half.
- If any values differ, return false.
- Otherwise, return true.

### **Step 5: Reverse function**

```
private ListNode reverseLinkedList(ListNode head) {
    ListNode temp = head;
    ListNode prev = null;

    while (temp != null) {
        ListNode next = temp.next;
        temp.next = prev;
        prev = temp;
        temp = next;
    }

    return prev;
}
```

This reverses the linked list using three pointers:

- `temp`: Current node.
- `next`: Saves the next node.
- `prev`: Points to the previous node.

## **4. Complexity Comparison**

| Approach              | Time | Space |
| --------------------- | ---- | ----- |
| ArrayList             | O(n) | O(n)  |
| Stack                 | O(n) | O(n)  |
| Find middle + reverse | O(n) | O(1)  |

## **5. Important Interview Points**

- **Why slow and fast pointers?** To find the middle in a single traversal.
- **Why reverse the second half?** To compare both halves in forward order.
- **Why use&#x20;**`slow.next`**?** The second half starts immediately after the middle.
- **Why compare only while&#x20;**`newNode != null`**?** The reversed second half is equal to or shorter than the first half.
- **Why O(1) space?** We reverse the existing linked list without using an additional data structure.

## **6. Dry Run**

Input:

```
1 → 2 → 2 → 1
```

| Step            | slow | fast |
| --------------- | ---- | ---- |
| Initial         | 1    | 1    |
| First iteration | 2    | 2    |

Reverse second half:

```
Original first half: 1 → 2
Reversed second half: 1 → 2
```

Comparison:

| First half | Second half | Match |
| ---------- | ----------- | ----- |
| 1          | 1           | Yes   |
| 2          | 2           | Yes   |

Output: true

**One important improvement:** Your code returns early when a mismatch is found, leaving the original linked list modified. In interviews, you can mention that a good implementation restores the second half by reversing it again before returning.

**Remember the optimal pattern:**

`Find Middle → Reverse Second Half → Compare Both Halves`

This is a very common linked-list interview pattern.
