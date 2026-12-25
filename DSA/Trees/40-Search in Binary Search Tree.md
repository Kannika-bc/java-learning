# Search in Binary Search Tree (BST)

### 1. Concept
BST properties:
- Left subtree contains values smaller than root.
- Right subtree contains values greater than root.
- Both subtrees must follow BST properties.

### 2. Algorithm
1. If root == null, element not found → return false.
2. If root.val == target, element found → return true.
3. If target < root.val → search left subtree.
4. If target > root.val → search right subtree.
5. Repeat until element is found or root becomes NULL.

### 3. Recursive Approach

```java
public boolean searchBST(TreeNode root, int val) {

    if(root == null)
        return false;

    // Element found
    if(root.val == val)
        return true;

    // Search left subtree
    if(val < root.val)
        return searchBST(root.left, val);

    // Search right subtree
    return searchBST(root.right, val);
}
```

**Explanation:**
- Base case: NULL means element not found.
- If current node equals target, return true.
- If target is smaller, recursively search left.
- Otherwise, recursively search right.

### 4. Iterative Approach

```java
public boolean searchBST(TreeNode root, int val) {

    while(root != null) {

        if(root.val == val)
            return true;

        else if(val < root.val)
            root = root.left;

        else
            root = root.right;
    }

    return false;
}
```

**Explanation:**
- Run loop until root becomes NULL.
- Compare target with current node.
- Move left if target is smaller.
- Move right if target is greater.
- If found, return true; otherwise return false.

### 5. Dry Run

Search target = 7.

BST: Root 8 → Left 3 → Right 6 → Right 7

| Current node | Comparison | Action |
|---|---|---|
| 8 | 7 < 8 | Go left |
| 3 | 7 > 3 | Go right |
| 6 | 7 > 6 | Go right |
| 7 | 7 == 7 | Found |

### 6. Complexity

Let H = height of the tree.

| Case | Time Complexity |
|---|---|
| Best | O(1) |
| Average (balanced BST) | O(log N) |
| Worst (skewed BST) | O(N) |

| Approach | Space Complexity |
|---|---|
| Recursive | O(H) – recursion stack |
| Iterative | O(1) – no extra space |

### 7. Important Interview Points
- Smaller target → LEFT.
- Greater target → RIGHT.
- Equal target → FOUND.
- NULL → NOT FOUND.
- BST search eliminates one subtree at every step.
- Iterative approach is space-efficient (O(1)).
