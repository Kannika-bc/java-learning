# **Quick Revision Notes – Queue Using Stacks (Java)**

Queue follows **FIFO** (First In, First Out).

Stack follows **LIFO** (Last In, First Out).

We have two approaches to implement a Queue using two Stacks.

## **1. Approach 1: Costly Push – O(n)**

**Intuition:** Always maintain the oldest element at the top of `st1`.

**Steps:**

1. Move all elements from `st1` to `st2`.
2. Push the new element into `st1`.
3. Move all elements back from `st2` to `st1`.
4. Pop and peek directly from `st1`.

### **Java code**

```

import java.util.Stack;

class MyQueue {

    Stack<Integer> st1 = new Stack<>();
    Stack<Integer> st2 = new Stack<>();

    public void push(int x) {

        while (!st1.empty()) {
            st2.push(st1.pop());
        }

        st1.push(x);

        while (!st2.empty()) {
            st1.push(st2.pop());
        }
    }

    public int pop() {
        if (st1.empty()) return -1;
        return st1.pop();
    }

    public int peek() {
        if (st1.empty()) return -1;
        return st1.peek();
    }

    public boolean empty() {
        return st1.empty();
    }
}

```

### **Complexity**

| Operation | Time |
| --------- | ---- |
| Push      | O(n) |
| Pop       | O(1) |
| Peek      | O(1) |
| Empty     | O(1) |
| Space     | O(n) |

## **2. Approach 2: Costly Pop – Amortized O(1)**

**Intuition:**

- `st1` → Used for inserting elements.
- `st2` → Used for removing elements.

**Steps:**

1. Push elements directly into `st1`.
2. Before pop/peek, check whether `st2` is empty.
3. If `st2` is empty, transfer all elements from `st1` to `st2`.
4. If `st2` already has elements, don't transfer.
5. Pop or peek directly from `st2`.

### **Java code**

```

import java.util.Stack;

class MyQueue {

    Stack<Integer> st1 = new Stack<>();
    Stack<Integer> st2 = new Stack<>();

    public void push(int x) {
        st1.push(x);
    }

    public void transfer() {
        if (st2.empty()) {
            while (!st1.empty()) {
                st2.push(st1.pop());
            }
        }
    }

    public int pop() {
        transfer();

        if (st2.empty()) return -1;

        return st2.pop();
    }

    public int peek() {
        transfer();

        if (st2.empty()) return -1;

        return st2.peek();
    }

    public boolean empty() {
        return st1.empty() && st2.empty();
    }
}

```

### **Complexity**

| Operation | Time                            |
| --------- | ------------------------------- |
| Push      | O(1)                            |
| Pop       | O(1) amortized, O(n) worst case |
| Peek      | O(1) amortized, O(n) worst case |
| Empty     | O(1)                            |
| Space     | O(n)                            |

## **3. Comparison – Both Approaches**

| Operation | Costly Push | Costly Pop     |
| --------- | ----------- | -------------- |
| Push      | O(n)        | O(1)           |
| Pop       | O(1)        | O(1) amortized |
| Peek      | O(1)        | O(1) amortized |
| Empty     | O(1)        | O(1)           |

## **4. Most important interview points**

1. **Costly Push:** Oldest element is always at the top of `st1`.
2. **Costly Pop:** New elements go into `st1`; old elements are transferred to `st2` only when `st2` is empty.
3. Why only transfer when `st2` is empty? Because `st2` already contains elements in the correct FIFO removal order.
4. Amortized O(1): Each element is transferred at most once from `st1` to `st2`.

**LeetCode practice:** [232. Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/?utm_source=chatgpt.com).
