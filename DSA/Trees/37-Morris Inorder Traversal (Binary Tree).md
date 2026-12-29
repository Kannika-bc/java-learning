# **Morris Inorder Traversal (Binary Tree)**

**Problem:** Print the inorder traversal of a binary tree without using recursion or a stack.

**Inorder:** Left → Root → Right

### **1. Intuition**

Normally, we use:

- Recursion (uses an internal stack).
- Iteration (uses an explicit stack).

Morris Traversal achieves inorder traversal using **O(1) auxiliary space** by temporarily modifying the tree.

**Core idea:** Instead of using a stack to return to the parent node, create a temporary link (thread) from the rightmost node of the left subtree back to the current node.

### **2. How does it work?**

For every current node (`root`), there are two cases.

**Case 1: Left subtree does not exist**

- Print the current node.
- Move to the right child.

```java
if (root.left == null) {
    ans.add(root.val);
    root = root.right;
}
```

**Case 2: Left subtree exists**

- Find the rightmost node in the left subtree (Inorder Predecessor).
- Check whether a temporary thread exists.

There are two possibilities:

**A. Thread does not exist (**`curr.right == null`**)**

- Create a temporary link from the predecessor to the current node.
- Move to the left subtree.

```java
curr.right = root;
root = root.left;
```

**B. Thread already exists (**`curr.right == root`**)**

- It means the left subtree has been traversed.
- Remove the temporary link.
- Print the current node.
- Move to the right subtree.

```java
curr.right = null;
ans.add(root.val);
root = root.right;
```

### **3. Pseudocode**

```plaintext
1. Create an empty answer list.

2. While root != NULL:

   A. If root.left == NULL:
      - Add root.val to answer.
      - Move root to root.right.

   B. Else:
      - Set curr = root.left.

      - Find the rightmost node:
        While curr.right != NULL AND curr.right != root:
            curr = curr.right.

      - If curr.right == NULL:
            Create thread: curr.right = root.
            Move root to root.left.

      - Else:
            Remove thread: curr.right = NULL.
            Add root.val to answer.
            Move root to root.right.

3. Return answer.
```

### **4. Java Code**

```java

class Solution {
    public List<Integer> inorderTraversal(TreeNode root) {

        ArrayList<Integer> ans = new ArrayList<>();

        while (root != null) {

            if (root.left == null) {
                ans.add(root.val);
                root = root.right;
            }
            else {
                TreeNode curr = root.left;

                // Find inorder predecessor
                while (curr.right != null && curr.right != root) {
                    curr = curr.right;
                }

                // First visit: Create thread
                if (curr.right == null) {
                    curr.right = root;
                    root = root.left;
                }

                // Second visit: Remove thread
                else {
                    curr.right = null;
                    ans.add(root.val);
                    root = root.right;
                }
            }
        }

        return ans;
    }
}

```

### **5. Dry Run**

Consider this tree:

```plaintext
          1
         / \
        2   3
       / \
      4   5
```

Expected inorder: `4 2 5 1 3`

| Current root | Operation                      | Answer          |
| ------------ | ------------------------------ | --------------- |
| 1            | Create thread 5 → 1, move left | []              |
| 2            | Create thread 4 → 2, move left | []              |
| 4            | Left is null, print 4          | [4]             |
| 2            | Remove thread 4 → 2, print 2   | [4, 2]          |
| 5            | Left is null, print 5          | [4, 2, 5]       |
| 1            | Remove thread 5 → 1, print 1   | [4, 2, 5, 1]    |
| 3            | Left is null, print 3          | [4, 2, 5, 1, 3] |

### **6. Complexity Analysis**

- **Time Complexity:** \\(O(N)\\)
  - Every node is visited a constant number of times.
- **Auxiliary Space Complexity:** \\(O(1)\\)
  - No recursion or stack is used.
  - Temporary threads are created within the existing tree.
- **Output Space:** \\(O(N)\\) for storing the answer list.

### **7. Important Interview Points**

1. **What is an Inorder Predecessor?**

   The rightmost node in the left subtree of the current node.
2. **Why do we create a thread?**

   To return to the current node after completing its left subtree without using a stack or recursion.
3. **Why do we check&#x20;**`curr.right != root`**?**

   To identify whether the temporary thread already exists and avoid traversing beyond it.
4. **Does Morris Traversal modify the original tree?**

   Temporarily, yes. But every created thread is removed before traversal finishes, restoring the original tree.
5. **What is the key condition?**

```java
while (curr.right != null && curr.right != root)
```

### **Quick Revision — Remember This!**

**Morris Inorder = Left → Root → Right**

| Situation            | Action                              |
| -------------------- | ----------------------------------- |
| `root.left == null`  | Print and move right                |
| `curr.right == null` | Create thread and move left         |
| `curr.right == root` | Remove thread, print and move right |

**Key trick:** Use the rightmost node of the left subtree to create a temporary link back to the current node.

**TC:** O(N) | **Auxiliary SC:** O(1)
