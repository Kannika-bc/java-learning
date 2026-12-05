# **LeetCode 844 – Backspace String Compare**

**Approach: Stack**

**Problem:** Given two strings `s` and `t`, compare them after processing backspaces (`#`).

- `#` means delete the previous character.
- If there is no previous character, ignore `#`.
- Return `true` if both processed strings are equal; otherwise return `false`.

## **1. Intuition – Why Stack?**

A stack follows **LIFO (Last In, First Out)**.

Whenever we encounter:

- A normal character → Push it into the stack.
- `#` → Pop the previous character.
- Stack is empty and we encounter `#` → Ignore it.

After processing both strings, compare their stacks.

## **2. Your approach – Step-by-step**

**Step 1: Create two stacks**

```
Stack<Character> s1 = new Stack<>();
Stack<Character> s2 = new Stack<>();
```

Each stack stores the final characters after processing backspaces.

**Step 2: Process the first string**

```
for (char ch : s.toCharArray()) {

    if (s1.isEmpty() && ch == '#') {
        continue;
    }

    if (ch == '#') {
        s1.pop();
    } else {
        s1.push(ch);
    }
}
```

**Step 3: Process the second string**

Apply the same logic to `t` using `s2`.

**Step 4: Compare the stacks**

- If sizes are different → Return `false`.
- Otherwise, pop characters from both stacks and compare them.
- If any character differs → Return `false`.
- If all characters match → Return `true`.

## **3. Dry Run**

Consider:

```
s = "ab#c"
t = "ad#c"
```

**Processing string s = "ab#c"**

| Character | Operation | Stack  |
| --------- | --------- | ------ |
| a         | Push      | [a]    |
| b         | Push      | [a, b] |
| #         | Pop b     | [a]    |
| c         | Push      | [a, c] |

**Processing string t = "ad#c"**

| Character | Operation | Stack  |
| --------- | --------- | ------ |
| a         | Push      | [a]    |
| d         | Push      | [a, d] |
| #         | Pop d     | [a]    |
| c         | Push      | [a, c] |

**Final stack s**

[a, c]

**Final stack t**

[a, c]

# **true**

## **4. Clean implementation**

Your implementation is logically correct for the usual LeetCode input. However, there are two small improvements:

1. You don't need the `result` variable. If all characters match, simply return `true`.
2. Use `.equals()` when comparing `Character` objects rather than relying on `==` reference comparison.

Here is a cleaner implementation:

```
class Solution {
    public boolean backspaceCompare(String s, String t) {

        Stack<Character> s1 = new Stack<>();
        Stack<Character> s2 = new Stack<>();

        // Process first string
        for (char ch : s.toCharArray()) {

            if (ch == '#') {
                if (!s1.isEmpty()) {
                    s1.pop();
                }
            } else {
                s1.push(ch);
            }
        }

        // Process second string
        for (char ch : t.toCharArray()) {

            if (ch == '#') {
                if (!s2.isEmpty()) {
                    s2.pop();
                }
            } else {
                s2.push(ch);
            }
        }

        // Compare stacks
        if (s1.size() != s2.size()) {
            return false;
        }

        while (!s1.isEmpty()) {

            if (!s1.pop().equals(s2.pop())) {
                return false;
            }
        }

        return true;
    }
}
```

## **5. Complexity Analysis**

Let:

- `n` = length of string `s`
- `m` = length of string `t`

| Operation        | Complexity   |
| ---------------- | ------------ |
| Process string s | O(n)         |
| Process string t | O(m)         |
| Compare stacks   | O(min(n,m))  |
| Total time       | **O(n + m)** |
| Auxiliary space  | **O(n + m)** |

Each character is pushed or popped at most once.

## **6. Interview explanation**

You can explain your approach like this:

"I will use two stacks to process both strings independently. Whenever I encounter a normal character, I push it into the stack. Whenever I encounter a backspace character, I pop the top element if the stack is not empty. After processing both strings, I compare their sizes and then compare their elements by popping them one by one. If all elements match, I return true; otherwise, false."

## **Quick Revision Notes**

**Backspace String Compare**

Stack

**Core logic**

- Normal character → `push()`
- `#` → `pop()` if stack is not empty
- Empty stack + `#` → Ignore
- Compare both stacks.

**Important code pattern**

```
if (ch == '#') {
    if (!st.isEmpty()) {
        st.pop();
    }
} else {
    st.push(ch);
}
```

**Comparison**

```
if (s1.size() != s2.size()) return false;

while (!s1.isEmpty()) {
    if (!s1.pop().equals(s2.pop())) {
        return false;
    }
}

return true;
```

**Complexity**

- Time: `O(n + m)`
- Space: `O(n + m)`

**Key interview takeaway:** Stack is useful when the most recently added element needs to be removed first.



**One more thing to learn:** This problem can also be solved using two pointers from the end of both strings, achieving O(1) auxiliary space. That's a useful follow-up interview optimization.
