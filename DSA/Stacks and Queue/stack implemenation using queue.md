

1. Using **Two Queues**
2. Using **One Queue**

First, remember the key concept:

- Stack follows **LIFO** (Last In, First Out).
- Queue follows **FIFO** (First In, First Out).

Our goal is to use a queue to behave like a stack.

# **1. Stack using Two Queues**

We use:

- `q1` – Main queue.
- `q2` – Temporary queue.

**Approach: Push operation is costly (O(n)).**

### **How does it work?**

Suppose we push `10`, `20`, `30`.

**Step 1: Push 10**

Add 10 to q1.

Q1

10

**Step 2: Push 20**

1. Move all elements from q1 to q2.
2. Add 20 to q1.
3. Move everything from q2 back to q1.

Q1 — FRONT TO REAR

20

10

**Step 3: Push 30**

Repeat the same process.

Q1 — FRONT TO REAR

30

20

10

Now, the front element is always the top of our stack!

### **Java implementation**

```

import java.util.Queue;
import java.util.LinkedList;

class MyStack {

    Queue<Integer> q1 = new LinkedList<>();
    Queue<Integer> q2 = new LinkedList<>();

    // Push operation
    public void push(int x) {

        // Move q1 elements to q2
        while (!q1.isEmpty()) {
            q2.offer(q1.poll());
        }

        // Insert new element into q1
        q1.offer(x);

        // Move everything back to q1
        while (!q2.isEmpty()) {
            q1.offer(q2.poll());
        }
    }

    // Pop operation
    public int pop() {
        if (q1.isEmpty()) {
            return -1;
        }

        return q1.poll();
    }

    // Top operation
    public int top() {
        if (q1.isEmpty()) {
            return -1;
        }

        return q1.peek();
    }

    // Is empty
    public boolean empty() {
        return q1.isEmpty();
    }
}

```

### **Time complexity**

| Operation | Complexity |
| --------- | ---------- |
| Push      | O(n)       |
| Pop       | O(1)       |
| Top       | O(1)       |
| Empty     | O(1)       |

# **2. Stack using One Queue**

Here we use only one queue.

**Approach: Push operation is costly (O(n)).**

### **How does it work?**

Suppose we push 10, 20, 30.

**Step 1: Push 10**

Queue: `10`

**Step 2: Push 20**

1. Insert 20.
2. Rotate the previous elements to the back.

Before rotation:

`10 → 20`

After rotation:

`20 → 10`

**Step 3: Push 30**

1. Insert 30.
2. Rotate the previous 2 elements.

Before rotation:

`20 → 10 → 30`

After rotation:

`30 → 20 → 10`

Now the front element is always the stack top.

### **Java implementation**

```

import java.util.Queue;
import java.util.LinkedList;

class MyStack {

    Queue<Integer> q = new LinkedList<>();

    // Push operation
    public void push(int x) {

        q.offer(x);

        int size = q.size();

        // Rotate previous elements
        for (int i = 0; i < size - 1; i++) {
            q.offer(q.poll());
        }
    }

    // Pop operation
    public int pop() {

        if (q.isEmpty()) {
            return -1;
        }

        return q.poll();
    }

    // Top operation
    public int top() {

        if (q.isEmpty()) {
            return -1;
        }

        return q.peek();
    }

    // Empty
    public boolean empty() {
        return q.isEmpty();
    }
}

```

### **Time complexity**

| Operation | Complexity |
| --------- | ---------- |
| Push      | O(n)       |
| Pop       | O(1)       |
| Top       | O(1)       |
| Empty     | O(1)       |

# **3. Comparison**

| Feature     | Two Queues | One Queue |
| ----------- | ---------- | --------- |
| Space       | O(n)       | O(n)      |
| Push        | O(n)       | O(n)      |
| Pop         | O(1)       | O(1)      |
| Top         | O(1)       | O(1)      |
| Queues used | 2          | 1         |

**Important interview point:** You can also implement these approaches by making `pop()` costly and `push()` O(1).

# **4. Test your understanding**

Try answering these before moving to the next stack problem.

**1. In the two-queue approach, why do we move all elements from q1 to q2 before inserting a new element?**

To make the new element appear at the front

To sort the elements

To remove duplicate elements

**2. In the one-queue approach, after pushing 10, 20, 30, what is the queue order (front to rear)?**

10, 20, 30

30, 20, 10

20, 10, 30

**3. What is the time complexity of pop() in both implementations?**

O(n)

O(log n)

O(1)

Check answers

After this, a good next problem is **Implement Queue using Stacks**. It's the reverse of what we just learned and is a common interview question.
