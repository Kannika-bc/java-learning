# Floor in Binary Search Tree (BST)

### 1. Definition
Floor of a number X in a BST is the **largest value smaller than or equal to X**.

Floor = largest node value <= X.

Example:
- BST values: 2, 4, 6, 8, 10
- X = 7
- Floor = 6

If no value is smaller than or equal to X, return -1.

### 2. Algorithm (Iterative)

1. Initialize `floor = -1`.
2. Traverse the BST from root.
3. If `root.val == X`:
   - Exact match found → return X.
4. If `root.val < X`:
   - Current node can be a possible floor.
   - Store `root.val` in floor.
   - Move RIGHT to find a larger valid value.
5. If `root.val > X`:
   - Current node is too large.
   - Move LEFT.
6. Return floor.

### 3. Java Code

```java
public int findFloor(TreeNode root, int X) {

    int floor = -1;

    while(root != null) {

        // Exact match
        if(root.val == X) {
            return root.val;
        }

        // Current node is a possible floor
        if(root.val < X) {
            floor = root.val;
            root = root.right;
        }

        // Current node is greater than X
        else {
            root = root.left;
        }
    }

    return floor;
}
```

### 4. Dry Run

BST values: 10, 5, 15, 2, 7, 12, 20

Search X = 8.

| Current node | Condition | Action | Floor |
|---|---|---|---|
| 10 | 10 > 8 | Go left | -1 |
| 5 | 5 < 8 | Go right | 5 |
| 7 | 7 < 8 | Go right | 7 |
| NULL | End | Return | 7 |

Answer = 7.

### 5. Complexity

- Time Complexity: O(H), where H is the height of BST.
  - Balanced BST: O(log N)
  - Skewed BST: O(N)
- Space Complexity: O(1), iterative approach.

### 6. Important Intuition

- If node value is smaller than X → possible answer, store it and go RIGHT.
- If node value is greater than X → go LEFT.
- If equal → return immediately.

**Remember the difference:**

| Ceil | Floor |
|---|---|
| Smallest value >= X | Largest value <= X |
| If node > X, go LEFT | If node < X, go RIGHT |
| Search for smaller valid candidate | Search for larger valid candidate |
