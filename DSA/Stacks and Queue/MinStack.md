# **Min Stack – Quick Revision Notes + Interview Explanation**

**LeetCode 155 – Min Stack**

Problem: Design a stack that supports the following operations in O(1) time:

1. `push(val)` – Push an element.
2. `pop()` – Remove the top element.
3. `top()` – Return the top element.
4. `getMin()` – Return the minimum element currently in the stack.

All operations O(1)

## **1. Approach: Using Two Stacks**

**Intuition:**

We maintain two stacks:

- `st` – Stores all the elements.
- `minSt` – Stores the minimum element at each level of the stack.

Whenever we push an element, we compare it with the current minimum.

- If the new element is smaller than or equal to the current minimum, push it into `minSt`.
- Otherwise, don't push it into `minSt`.

Whenever we pop an element, if it is equal to the top of `minSt`, pop from `minSt` too.

### **Dry run**

Operations:

`push(5), push(3), push(7), push(2)`

| Operation | Main stack | Min stack |
| --------- | ---------- | --------- |
| push(5)   | 5          | 5         |
| push(3)   | 5, 3       | 5, 3      |
| push(7)   | 5, 3, 7    | 5, 3      |
| push(2)   | 5, 3, 7, 2 | 5, 3, 2   |

Now:

- `getMin()` → 2
- `pop()` → removes 2 from both stacks.
- `getMin()` → 3

Stacks shown bottom to top in the table.

## **2. Java implementation**

```

import java.util.Stack;

class MinStack {

    Stack<Integer> st;
    Stack<Integer> minSt;

    public MinStack() {
        st = new Stack<>();
        minSt = new Stack<>();
    }

    public void push(int val) {

        st.push(val);

        if (minSt.isEmpty() || val <= minSt.peek()) {
            minSt.push(val);
        }
    }

    public void pop() {

        int removed = st.pop();

        if (removed == minSt.peek()) {
            minSt.pop();
        }
    }

    public int top() {
        return st.peek();
    }

    public int getMin() {
        return minSt.peek();
    }
}

```

**Important interview point:** Why do we use `val <= minSt.peek()` instead of just `val < minSt.peek()`?

Because duplicate minimum values are possible.

Example:

`push(2), push(2), push(3)`

If we pop one `2`, we must still have another `2` available as the minimum.

Using `<=` ensures both minimum occurrences are stored.

## **3. Time and Space Complexity**

| Operation | Time complexity |
| --------- | --------------- |
| Push      | O(1)            |
| Pop       | O(1)            |
| Top       | O(1)            |
| GetMin    | O(1)            |

- Auxiliary space: O(n)
- We use two stacks, each potentially storing up to n elements.

## **4. Interview explanation script**

Use this when the interviewer asks you to explain your approach.

"The problem requires us to implement a stack that supports retrieving the minimum element in constant time.

A normal stack supports push, pop and top in O(1), but finding the minimum by traversing the stack would take O(n).

To optimize this, I use two stacks.

The first stack stores all the elements, and the second stack maintains the minimum elements.

Whenever I push a new element, I compare it with the current minimum. If it is smaller than or equal to the current minimum, I push it into the minimum stack as well.

During pop, I check whether the removed element is equal to the current minimum. If yes, I also pop from the minimum stack.

This allows me to retrieve the minimum directly from the top of the minimum stack in O(1) time.

Therefore, all four operations take O(1) time, with O(n) auxiliary space."

&#x20;Copy script

## **5. Common interview questions**

| Question                                   | Answer                                                            |
| ------------------------------------------ | ----------------------------------------------------------------- |
| Why two stacks?                            | To maintain minimum without traversing all elements.              |
| Why `<=` instead of `<`?                   | To handle duplicate minimum values.                               |
| Why not use a normal variable for minimum? | When the minimum is popped, we need to know the previous minimum. |
| Can we solve it using one stack?           | Yes, using an encoded-value technique.                            |
| What is the complexity?                    | O(1) for every operation.                                         |

## **6. Quick self-test**

**1. Why do we maintain a separate minStack?**

To sort the stack

To retrieve minimum in O(1)

To reduce push complexity



**2. Why do we use <= during push?**

To handle duplicate minimum values

To avoid stack overflow

To sort elements



**3. What happens when we pop the current minimum?**

Pop only from main stack

Clear both stacks

Pop from both stacks



Check answers

**Revision takeaway:** Min Stack = Normal Stack + Auxiliary Min Stack. The trick is maintaining the previous minimum whenever the current minimum gets removed.
