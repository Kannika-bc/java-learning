# **Flatten Binary Tree to Linked List (LeetCode 114)**

**Approach: Iterative – In-place (Without Stack or Recursion)**

### **1. Problem Statement**

Convert a binary tree into a flattened linked list following **Preorder Traversal**.

- Preorder = Root → Left → Right.
- Every node's `left` pointer must be `null`.
- Every node's `right` pointer should point to the next node.

Example:

**Before:**

```plaintext
          1
         / \
        2   5
       / \   \
      3   4   6
```

**After:**

```plaintext
1
 \
  2
   \
    3
     \
      4
       \
        5
         \
          6
```

### **2. Intuition**

We need to rearrange the tree into preorder order without creating new nodes.

**Main idea:**

For every node having a left subtree:

1. Find the rightmost node of the left subtree.
2. Connect that rightmost node to the original right subtree.
3. Move the left subtree to the right side.
4. Set the left pointer to `null`.
5. Move to the next right node.

Why do we find the rightmost node?

Because we need to attach the original right subtree after the entire left subtree to preserve preorder traversal.

### **3. Algorithm**

Maintain a pointer `root` and traverse the tree.

**Case 1: Left child does not exist**

```java
if (root.left == null) {
    root = root.right;
}
```

Nothing needs to be rearranged. Move right.

**Case 2: Left child exists**

```java
TreeNode curr = root.left;
```

Step 1: Find the rightmost node in the left subtree.

```java
while (curr.right != null) {
    curr = curr.right;
}
```

Step 2: Connect it to the original right subtree.

```java
curr.right = root.right;
```

Step 3: Move the left subtree to the right.

```java
root.right = root.left;
```

Step 4: Remove the left connection.

```java
root.left = null;
```

Step 5: Move forward.

```java
root = root.right;
```

### **4. Pseudocode**

```plaintext
1. Start from root.

2. While root != NULL:

   If root.left == NULL:
       Move root to root.right.

   Else:
       curr = root.left

       Find rightmost node in left subtree:
           While curr.right != NULL:
               curr = curr.right

       Connect rightmost node to original right subtree:
           curr.right = root.right

       Move left subtree to right:
           root.right = root.left

       Remove left connection:
           root.left = NULL

       Move root to root.right.

3. End.
```

### **5. Java Code**

```java

class Solution {
    public void flatten(TreeNode root) {

        while (root != null) {

            // Case 1: Left subtree does not exist
            if (root.left == null) {
                root = root.right;
            }

            // Case 2: Left subtree exists
            else {

                TreeNode curr = root.left;

                // Find rightmost node of left subtree
                while (curr.right != null) {
                    curr = curr.right;
                }

                // Attach original right subtree
                curr.right = root.right;

                // Move left subtree to right
                root.right = root.left;

                // Remove left connection
                root.left = null;

                // Move forward
                root = root.right;
            }
        }
    }
}

```

### **6. Dry Run**

Consider:

```plaintext
        1
       / \
      2   5
     / \   \
    3   4   6
```

| Step | Operation                               | Result            |
| ---- | --------------------------------------- | ----------------- |
| 1    | Find rightmost node of 1's left subtree | 4                 |
| 2    | Connect 4 → 5                           | 4.right = 5       |
| 3    | Move 2 to right of 1                    | 1.right = 2       |
| 4    | Set 1.left = null                       | Left removed      |
| 5    | Move to 2 and repeat                    | Find 3's position |
| 6    | 2 has left child 3                      | Connect 3 → 4     |
| 7    | Move 3 to right of 2                    | 2.right = 3       |

Final result:

```plaintext
1 → 2 → 3 → 4 → 5 → 6
```

### **7. Complexity Analysis**

- **Time Complexity: O(N²) worst case**
  - We visit each node.
  - Finding the rightmost node can take O(N) for a node.
  - In a skewed arrangement, repeated searches can result in O(N²).
  - For balanced trees, the behavior is generally better.
- **Auxiliary Space Complexity: O(1)**
  - No recursion.
  - No stack.
  - No additional data structure.
  - We modify the existing tree.

### **8. Interview-Ready Explanation**

If the interviewer asks you to explain your approach:

"I use an iterative in-place approach to flatten the binary tree into preorder traversal.

For every node, if the left child exists, I find the rightmost node of its left subtree. Then I connect this node to the original right subtree, move the left subtree to the right, and set the left pointer to null.

This ensures that the preorder sequence is maintained without using recursion or an additional stack."

### **9. Important Interview Questions**

**Q1. Why do we find the rightmost node of the left subtree?**

To attach the original right subtree after the entire left subtree, preserving preorder.

**Q2. Why do we set&#x20;**`root.left = null`**?**

Because the flattened structure must have only right pointers.

**Q3. Why do we use&#x20;**`root = root.right`**?**

To process the next node in the flattened structure.

**Q4. Is this Morris Traversal?**

It uses a similar idea of rearranging pointers in-place, but this is the iterative flattening algorithm, not Morris Inorder Traversal.

**Q5. Does this create new nodes?**

No. It rearranges the existing tree nodes.

### **Quick Revision Sheet**

**Flatten Binary Tree = Preorder Linked List**

Root → Left → Right

**5 Steps to Remember:**

1. Find rightmost node of left subtree.
2. Connect it to original right subtree.
3. Move left subtree to right.
4. Set left pointer to null.
5. Move to right.

**Key Code:**

```java
curr.right = root.right;
root.right = root.left;
root.left = null;
root = root.right;
```

**Time:** O(N²) worst case

**Auxiliary Space:** O(1)

**Technique:** In-place pointer manipulation.
