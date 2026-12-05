# **LeetCode 921: Minimum Add to Make Parentheses Valid**

**Problem:** Given a string containing `(` and `)`, find the minimum number of parentheses we need to add to make the string valid.

## **1. Optimal approach – Without Stack (Greedy)**



Optimal approach

O(n) time



**Code:**

```
class Solution {
    public int minAddToMakeValid(String s) {
        int open = 0;
        int add = 0;

        for (char ch : s.toCharArray()) {

            if (ch == '(') {
                open++;
            }
            else if (open > 0 && ch == ')') {
                open--;
            }
            else {
                add++;
            }
        }

        return open + add;
    }
}
```

### **Intuition**

We maintain two variables:

- `open`: Number of unmatched opening brackets.
- `add`: Number of unmatched closing brackets that need an opening bracket.

**How it works:**

1. If we encounter `(`, increment `open`.
2. If we encounter `)` and `open > 0`, we have a matching opening bracket. Decrement `open`.
3. If we encounter `)` and `open == 0`, there is no opening bracket to match it. Increment `add`.
4. At the end, remaining `open` represents unmatched opening brackets.

Therefore:

\\[ \boxed{Answer = open + add} \\]

### **Dry run**

Input: `()))((`

| Character | open | add | Explanation       |
| --------- | ---- | --- | ----------------- |
| `(`       | 1    | 0   | Unmatched opening |
| `)`       | 0    | 0   | Matched           |
| `)`       | 0    | 1   | Needs `(`         |
| `)`       | 0    | 2   | Needs `(`         |
| `(`       | 1    | 2   | Unmatched opening |
| `(`       | 2    | 2   | Unmatched opening |

Final answer:

\\[ 2+2=\boxed{4} \\]

### **Complexity**

- Time: `O(n)` – traverse the string once.
- Space: `O(1)` – only two variables.

## **2. Brute force / Stack approach**

Stack approach

### **Intuition**

Use a stack to keep track of unmatched opening parentheses.

- When we encounter `(`, push it into the stack.
- When we encounter `)`:
  - If stack is not empty, pop because we found a matching pair.
  - Otherwise, increment `add` because this closing bracket has no matching opening bracket.

At the end, whatever remains in the stack represents unmatched opening brackets.

**Code:**

```
class Solution {
    public int minAddToMakeValid(String s) {

        Stack<Character> stack = new Stack<>();
        int add = 0;

        for (char ch : s.toCharArray()) {

            if (ch == '(') {
                stack.push(ch);
            }
            else {
                if (!stack.isEmpty()) {
                    stack.pop();
                }
                else {
                    add++;
                }
            }
        }

        return stack.size() + add;
    }
}
```

### **Complexity**

- Time: `O(n)` – each character is processed once.
- Space: `O(n)` – stack can store up to n opening brackets.

**Important:** This is a stack-based solution, but it is not strictly brute force. It is also an optimal-time solution. The greedy approach simply optimizes the auxiliary space.

## **3. Comparison – Stack vs Greedy**

|                | Stack               | Greedy              |
| -------------- | ------------------- | ------------------- |
| Data structure | Stack               | Two variables       |
| Time           | O(n)                | O(n)                |
| Space          | O(n)                | O(1)                |
| Approach       | Store unmatched `(` | Count unmatched `(` |
| Optimal space  | No                  | Yes                 |

## **4. Interview explanation script**

You can explain your greedy solution like this:

> First, I need to identify how many opening and closing parentheses are unmatched.
>
> I can solve this using a stack, but since I only need to track the number of unmatched opening parentheses, I can optimize the solution using two variables.
>
> I maintain an `open` counter to track unmatched opening parentheses and an `add` counter to track unmatched closing parentheses.
>
> Whenever I encounter an opening bracket, I increment `open`.
>
> Whenever I encounter a closing bracket, if `open` is greater than zero, I decrement it because we have a matching opening bracket.
>
> Otherwise, I increment `add` because this closing bracket needs an opening bracket before it.
>
> Finally, I return `open + add`, because both unmatched opening and closing brackets need to be fixed.
>
> The time complexity is O(n), and the auxiliary space complexity is O(1).

## **5. Quick revision notes**

**Minimum Add to Make Parentheses Valid – LC 921**

**Greedy template:**

```
int open = 0, add = 0;

for (char ch : s.toCharArray()) {
    if (ch == '(') {
        open++;
    }
    else if (open > 0) {
        open--;
    }
    else {
        add++;
    }
}

return open + add;
```

**Remember these three conditions:**

- `(` → `open++`
- `)` with available open → `open--`
- `)` without available open → `add++`

**Final formula:**

\\[ \text{Answer} = \text{unmatched opens} + \text{unmatched closes} \\]

**Complexity:** O(n) time, O(1) space.

## **6. Important interview distinction**

Don't confuse these three problems:

| Problem                                        | What it asks                     |
| ---------------------------------------------- | -------------------------------- |
| Valid Parentheses (LC 20)                      | Check whether brackets are valid |
| Minimum Add to Make Parentheses Valid (LC 921) | Minimum insertions to make valid |
| Minimum Remove to Make Valid (LC 1249)         | Minimum deletions to make valid  |

**Key takeaway:** Whenever a problem only requires counting unmatched opening and closing parentheses, ask yourself whether you actually need a stack. Sometimes two counters are enough.
