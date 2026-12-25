# Ceil in BST

### 1. Definition
Ceil of a number X in a BST is the **smallest value greater than or equal to X**.

Ceil = smallest node value >= X.

Example:
- BST values: 2, 4, 6, 8, 10
- X = 5
- Ceil = 6

If no value is greater than or equal to X, return -1.

### 2. Algorithm (Iterative)

1. Initialize `ceil = -1`.
2. Traverse the BST from root.
3. If `root.val == X`:
   - Exact match found → return X.
4. If `root.val > X`:
   - Current node can be a possible ceil.
   - Store `root.val` in ceil.
   - Move left to find a smaller valid value.
5. If `root.val < X`:
   - Current node is too small.
   - Move right.
6. Return ceil.

### 3. Java Code

```java
public int findCeil(TreeNode root, int X) {

    int ceil = -1;

    while(root != null) {

        // Exact match
        if(root.val == X) {
            return root.val;
        }

        // Current node is a possible ceil
        if(root.val > X) {
            ceil = root.val;
            root = root.left;
        }

        // Current node is smaller than X
        else {
            root = root.right;
        }
    }

    return ceil;
}
```

### 4. Dry Run

BST values: 10, 5, 15, 2, 7, 12, 20

Search X = 6.

| Current node | Condition | Action | Ceil |
|---|---|---|---|
| 10 | 10 > 6 | Go left | 10 |
| 5 | 5 < 6 | Go right | 10 |
| 7 | 7 > 6 | Go left | 7 |
| NULL | End | Return | 7 |

Answer = 7.

### 5. Complexity

- Time Complexity: O(H), where H is the height of BST.
  - Balanced BST: O(log N)
  - Skewed BST: O(N)
- Space Complexity: O(1), iterative approach.

### 6. Important Intuition

- If node value is greater than X → possible answer, store it and go LEFT.
- If node value is smaller than X → go RIGHT.
- If equal → return immediately.

**Remember:** We move LEFT after finding a possible ceil because we want an even smaller value that is still >= X.
