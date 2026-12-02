
# **LeetCode 567: Permutation in String**



Medium

Fixed Size Sliding Window



## **1. Problem statement**

Given two strings `s1` and `s2`, return `true` if `s2` contains a permutation of `s1`. Otherwise, return `false`.

A permutation means:

- Same characters.
- Same character frequencies.
- Order can be different.

**Example 1**

```
Input:
s1 = "ab"
s2 = "eidbaooo"

Output: true
```

Explanation: `"ba"` is a permutation of `"ab"`.

**Example 2**

```
Input:
s1 = "ab"
s2 = "eidboaoo"

Output: false
```

No substring contains exactly one `a` and one `b`.

## **2. Brute force approach**

**Intuition:**

We know that every permutation of `s1` must have exactly `s1.length()` characters.

So, we can:

1. Generate every substring of `s2` having length `s1.length()`.
2. Calculate the frequency of characters in that substring.
3. Compare its frequency with the frequency of `s1`.
4. If both frequencies match, return `true`.
5. If no substring matches, return `false`.

**Java code:**

```

import java.util.Arrays;

class Solution {
    public boolean checkInclusion(String s1, String s2) {

        int k = s1.length();

        if (k > s2.length()) {
            return false;
        }

        int[] mapS1 = new int[256];

        for (char ch : s1.toCharArray()) {
            mapS1[ch]++;
        }

        for (int i = 0; i <= s2.length() - k; i++) {

            int[] window = new int[256];

            for (int j = i; j < i + k; j++) {
                window[s2.charAt(j)]++;
            }

            if (Arrays.equals(mapS1, window)) {
                return true;
            }
        }

        return false;
    }
}

```

### **Brute force dry run**

```
s1 = "ab"
s2 = "eidbaooo"
```

Window size = 2.

| Window | Frequency matches? |
| ------ | ------------------ |
| ei     | No                 |
| id     | No                 |
| db     | No                 |
| ba     | Yes                |

We find `"ba"`, so return `true`.

### **Complexity analysis**

Let:

- `n` = length of `s2`
- `k` = length of `s1`

| Complexity | Value           | Reason                                    |
| ---------- | --------------- | ----------------------------------------- |
| Time       | O(n × k + 256n) | Build each window and compare frequencies |
| Space      | O(256)          | Frequency arrays                          |

Since the character set is fixed, this is O(n × k) time.

## **3. Optimized approach – Fixed Size Sliding Window**

Optimal

### **Intuition**

In brute force, we create a new frequency array for every window and calculate frequencies from scratch.

But notice something:

When we move the window one position to the right:

- One character enters from the right.
- One character leaves from the left.

Instead of rebuilding the frequency array, we can update it.

This is where sliding window helps.

### **Step 1: Initialize variables**

```
int left = 0;
int k = s1.length();

int[] mapS1 = new int[256];
int[] window = new int[256];
```

- `left`: Starting index of the window.
- `k`: Required window size.
- `mapS1`: Frequency of characters in `s1`.
- `window`: Frequency of characters in the current window.

### **Step 2: Build frequency of s1**

```
for (char ch : s1.toCharArray()) {
    mapS1[ch]++;
}
```

For example:

```
s1 = "aab"
```

Frequency:

| Character | Frequency |
| --------- | --------- |
| a         | 2         |
| b         | 1         |

### **Step 3: Expand the window**

```
for (int right = 0; right < s2.length(); right++) {
    window[s2.charAt(right)]++;
}
```

Every time `right` moves forward, we add the new character to our frequency array.

### **Step 4: Shrink the window**

```
if (right - left + 1 > k) {
    window[s2.charAt(left++)]--;
}
```

Why?

Because we need a fixed-size window.

If the window size becomes greater than `k`, remove the leftmost character and move `left` forward.

### **Step 5: Compare frequencies**

```
if (right - left + 1 == k) {
    if (Arrays.equals(mapS1, window)) {
        return true;
    }
}
```

If the window size is exactly `k` and both frequency arrays match, we found a permutation.

### **Step 6: Return false**

```
return false;
```

If no window matches, return `false`.

## **4. Complete optimized Java solution**

```

import java.util.Arrays;

class Solution {
    public boolean checkInclusion(String s1, String s2) {

        int left = 0;
        int k = s1.length();

        if (k > s2.length()) {
            return false;
        }

        int[] mapS1 = new int[256];
        int[] window = new int[256];

        // Build frequency of s1
        for (char ch : s1.toCharArray()) {
            mapS1[ch]++;
        }

        // Sliding window
        for (int right = 0; right < s2.length(); right++) {

            // Add right character
            window[s2.charAt(right)]++;

            // Shrink if window exceeds k
            if (right - left + 1 > k) {
                window[s2.charAt(left++)]--;
            }

            // Compare frequencies
            if (right - left + 1 == k) {
                if (Arrays.equals(mapS1, window)) {
                    return true;
                }
            }
        }

        return false;
    }
}

```

## **5. Dry run – Optimized approach**

Input:

```
s1 = "ab"
s2 = "eidbaooo"
```

Required frequency:

| Character | Frequency |
| --------- | --------- |
| a         | 1         |
| b         | 1         |

Window size = 2.

| Right | Character added | Current window | Action   |
| ----- | --------------- | -------------- | -------- |
| 0     | e               | e              | Expand   |
| 1     | i               | ei             | Compare  |
| 2     | d               | id             | Remove e |
| 3     | b               | db             | Remove i |
| 4     | a               | ba             | Match!   |

Answer found

# **true**

**Matching substring:&#x20;**`ba`

Frequency of ba = Frequency of ab.

## **6. Complexity comparison**

| Approach       | Time complexity   | Space complexity |
| -------------- | ----------------- | ---------------- |
| Brute force    | O(n × k)          | O(1)             |
| Sliding window | O(256 × n) = O(n) | O(1)             |

The optimized approach avoids recalculating the entire frequency array for every window.

*Note: These implementations assume ASCII characters because they use arrays of size 256.*

## **7. Important interview concepts to remember**

| Concept              | Explanation                    |
| -------------------- | ------------------------------ |
| Window type          | Fixed size                     |
| Window size          | `s1.length()`                  |
| Data structure       | Two frequency arrays           |
| Expand               | `window[s2.charAt(right)]++`   |
| Shrink               | `window[s2.charAt(left++)]--`  |
| Compare              | `Arrays.equals(mapS1, window)` |
| Shrinking condition  | `window size > k`              |
| Comparison condition | `window size == k`             |

### **Why do we use&#x20;**`if`**&#x20;instead of&#x20;**`while`**?**

Because `right` moves only one position per iteration. Therefore, the window size can increase by at most one each time.

Removing one character is sufficient to bring the window back to size `k`.

## **8. Interview explanation**

You can explain your solution like this:

> First, I calculate the frequency of all characters in s1.
>
> Since every permutation has the same length as s1, I use a fixed-size sliding window.
>
> I expand the window by moving the right pointer and updating the frequency of the newly added character.
>
> Whenever the window size exceeds the required size, I remove the leftmost character and move the left pointer.
>
> Once the window size becomes equal to the length of s1, I compare the frequency arrays.
>
> If both arrays are equal, I return true. Otherwise, I continue sliding the window.
>
> If no matching window is found, I return false.

## **9. Revision challenge**

Before moving to another problem, make sure you can answer these without looking at the notes:

1. Why is this a fixed-size sliding window problem?
2. Why do we compare frequencies instead of sorting strings?
3. Why do we remove the left character when window size exceeds `k`?
4. Why is `Arrays.equals()` used?
5. Why is `if` sufficient instead of `while`?

**Your next practice problem:** LeetCode 438 – Find All Anagrams in a String.

It uses almost the same logic, but instead of returning `true` or `false`, you need to return all starting indices of matching windows. This is an excellent next step to strengthen fixed-size sliding window.
