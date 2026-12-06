# **Stack: Next Greater Element and Next Smaller Element**

Both problems use the **Monotonic Stack** pattern. The important idea is that we can solve both by traversing the array from **left to right**.

## **1. Next Greater Element (NGE)**

**Problem:** For every element, find the first element to its right that is greater than it. If no such element exists, return `-1`.

Example:

```
arr = [4, 8, 5, 2, 25]
```

**Output**

# **[8, 25, 25, 25, -1]**

Each element's first greater element on its right.

| Element | Next greater |
| ------- | ------------ |
| 4       | 8            |
| 8       | 25           |
| 5       | 25           |
| 2       | 25           |
| 25      | -1           |

### **Intuition**

Imagine that we are moving from left to right.

- The stack stores indices of elements for which we haven't found the next greater element yet.
- When we encounter a new element, check whether it is greater than the element at the top of the stack.
- If it is greater, we have found the next greater element for that previous index.
- Pop that index and update its answer.
- Continue until the stack is empty or the condition becomes false.
- Finally, push the current index.

### **Java code**

```
static ArrayList<Integer> nextGreaterElement(int[] arr) {

    Stack<Integer> st = new Stack<>();
    ArrayList<Integer> result = new ArrayList<>();

    for (int i = 0; i < arr.length; i++) {

        result.add(-1);

        while (!st.isEmpty() && arr[i] > arr[st.peek()]) {

            int index = st.pop();

            result.set(index, arr[i]);
        }

        st.push(i);
    }

    return result;
}
```

### **Dry run**

Input: `[4, 8, 5, 2, 25]`

| Current element | Stack (indices) | Action                                         |
| --------------- | --------------- | ---------------------------------------------- |
| 4               | [0]             | Push 4's index                                 |
| 8               | [1]             | 8 is greater than 4, update result[0] = 8      |
| 5               | [1, 2]          | 5 is smaller than 8, push                      |
| 2               | [1, 2, 3]       | 2 is smaller than 5, push                      |
| 25              | [4]             | Pop 2, 5, 8 and update all their answers to 25 |

Final result: `[8, 25, 25, 25, -1]`

## **2. Next Smaller Element (NSE)**

**Problem:** For every element, find the first element to its right that is smaller than it. If no such element exists, return `-1`.

Example:

```
arr = [4, 8, 5, 2, 25]
```

**Output**

# **[2, 5, 2, -1, -1]**

Each element's first smaller element on its right.

| Element | Next smaller |
| ------- | ------------ |
| 4       | 2            |
| 8       | 5            |
| 5       | 2            |
| 2       | -1           |
| 25      | -1           |

### **Intuition**

The logic is exactly the same as Next Greater Element.

The only difference is the comparison condition.

- Store unresolved indices in the stack.
- If the current element is smaller than the element at the top index, we found its next smaller element.
- Pop the index and update its answer.
- Push the current index.

### **Java code**

```
static ArrayList<Integer> nextSmallerEle(int[] arr) {

    Stack<Integer> st = new Stack<>();
    ArrayList<Integer> result = new ArrayList<>();

    for (int i = 0; i < arr.length; i++) {

        result.add(-1);

        while (!st.isEmpty() && arr[i] < arr[st.peek()]) {

            int index = st.pop();

            result.set(index, arr[i]);
        }

        st.push(i);
    }

    return result;
}
```

### **Dry run**

Input: `[4, 8, 5, 2, 25]`

| Current element | Stack (indices) | Action                                         |
| --------------- | --------------- | ---------------------------------------------- |
| 4               | [0]             | Push 4's index                                 |
| 8               | [0, 1]          | 8 is greater than 4, push                      |
| 5               | [0, 2]          | 5 is smaller than 8, update result[1] = 5      |
| 2               | [3]             | 2 is smaller than 5 and 4, update both answers |
| 25              | [3, 4]          | 25 is greater than 2, push                     |

Final result: `[2, 5, 2, -1, -1]`

## **3. Important differences for quick revision**

| Concept        | Next Greater                | Next Smaller                |
| -------------- | --------------------------- | --------------------------- |
| What we find   | First greater on right      | First smaller on right      |
| Traversal      | Left to right               | Left to right               |
| Stack stores   | Indices                     | Indices                     |
| Comparison     | `arr[i] > arr[st.peek()]`   | `arr[i] < arr[st.peek()]`   |
| Update         | `result.set(index, arr[i])` | `result.set(index, arr[i])` |
| Default answer | `-1`                        | `-1`                        |

**Remember this:**

```
// Next Greater Element
while (!st.isEmpty() && arr[i] > arr[st.peek()])

// Next Smaller Element
while (!st.isEmpty() && arr[i] < arr[st.peek()])
```

Everything else remains the same.

## **4. Why do we store indices instead of values?**

This is an important interview question.

Suppose:

```
arr = [4, 8, 5, 2]
```

We store indices because we need to update the answer at the original position.

```
int index = st.pop();
result.set(index, arr[i]);
```

If we stored only values, we wouldn't directly know which position in the result list needs to be updated.

**Interview answer:** We store indices so that we can access both the original array element using `arr[index]` and its corresponding result position using `result.set(index, ...)`.

## **5. Why do we initialize the result with -1 inside the loop?**

```
result.add(-1);
```

Every element initially has no known answer, so we assume its answer is `-1`.

If we later find a greater or smaller element, we update that position.

```
result.set(index, arr[i]);
```

This avoids needing a separate initialization loop.

## **6. Time and space complexity**

| Complexity | Explanation |
| ---------- | ----------- |
| Time       | O(n)        |
| Space      | O(n)        |

**Why is the time O(n), even though there is a while loop inside a for loop?**

Every index is pushed into the stack exactly once and popped at most once.

Therefore, across the entire algorithm, the total number of stack operations is at most proportional to `2n`.

So the overall time complexity is **O(n)**, not O(n²).

## **7. Interview explanation script**

You can explain either problem using this script:

"I will solve this problem using a monotonic stack.

I will traverse the array from left to right and store the indices of elements whose next greater/smaller element has not yet been found.

For every current element, I will compare it with the element at the index present at the top of the stack.

If the current element satisfies the required condition, I will pop the previous index and update its answer in the result array.

I will repeat this until the stack becomes empty or the condition is no longer satisfied.

After processing the previous elements, I will push the current index into the stack.

I initialize every answer with -1, so any element that never gets updated has no valid next greater/smaller element.

Since every index is pushed once and popped at most once, the time complexity is O(n), and the auxiliary space complexity is O(n)."

&#x20;Copy script

## **8. Quick self-test**

Try these without looking at the code.

**1. For Next Greater Element, what condition do we use?**

arr[i] < arr[st.peek()]

arr[i] > arr[st.peek()]

arr[i] == arr[st.peek()]



**2. What does the stack store?**

Array values

Result values

Array indices



**3. What is the time complexity?**

O(n²)

O(n log n)

O(n)



**4. For Next Smaller Element, what changes?**

Traversal direction

Comparison operator

Result update method



Check answers

**Next concept to learn:** Previous Greater Element and Previous Smaller Element. These four problems form a useful foundation for monotonic stack interview questions.
