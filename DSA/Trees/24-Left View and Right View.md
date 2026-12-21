I've combined **Left View and Right View**, including both Queue (BFS) and Recursion (DFS) approaches, with the same logic and coding style you've been using.

# Binary Tree – Left View & Right View

## 1. Left View of Binary Tree

**Core Idea:** Nodes visible when looking at the binary tree from the left side. Pick the first node at every level.

### A. Using Queue (BFS – Level Order Traversal)

**Algorithm:**

1. Create an empty result list and queue.
2. If root is null, return an empty list.
3. Add root to the queue.
4. While queue is not empty:
   - Store current level size: `size = q.size()`.
   - Process all nodes at that level.
   - Remove node using `q.poll()`.
   - If `i == 0`, add `curr.val` to result.
   - Add left child first, then right child.
5. Return result.

**Java Code:**

```
class Solution {
    public List<Integer> leftSideView(TreeNode root) {

        List<Integer> result = new ArrayList<>();

        if (root == null) {
            return result;
        }

        Queue<TreeNode> q = new LinkedList<>();
        q.add(root);

        while (!q.isEmpty()) {

            int size = q.size();

            for (int i = 0; i < size; i++) {

                TreeNode curr = q.poll();

                // First node of every level
                if (i == 0) {
                    result.add(curr.val);
                }

                if (curr.left != null) {
                    q.add(curr.left);
                }

                if (curr.right != null) {
                    q.add(curr.right);
                }
            }
        }

        return result;
    }
}
```

### B. Using Recursion (DFS – Preorder)

**Algorithm:**

1. Create an empty result list.
2. Call `solve(root, 0, result)`.
3. If root is null, return.
4. If `level == result.size()`, add `root.val`.
5. Recursively visit left subtree first.
6. Recursively visit right subtree.
7. Return result.

**Java Code:**

```
class Solution {

    public List<Integer> leftSideView(TreeNode root) {

        List<Integer> result = new ArrayList<>();

        solve(root, 0, result);

        return result;
    }

    void solve(TreeNode root, int level, List<Integer> result) {

        if (root == null) {
            return;
        }

        // First node encountered at this level
        if (level == result.size()) {
            result.add(root.val);
        }

        solve(root.left, level + 1, result);
        solve(root.right, level + 1, result);
    }
}
```

**Important Logic:**

`level == result.size()`

- `level` → Current level of the node.
- `result.size()` → Number of levels for which we have already added a node.
- If both are equal, it means no node has been added at this level yet.
- Since we visit left first, the first node encountered is the leftmost node.

---

## 2. Right View of Binary Tree

**Core Idea:** Nodes visible when looking at the binary tree from the right side. Pick the rightmost node at every level.

### A. Using Queue (BFS – Level Order Traversal)

**Algorithm:**

1. Create an empty result list and queue.
2. If root is null, return an empty list.
3. Add root to the queue.
4. While queue is not empty:
   - Store current level size: `size = q.size()`.
   - Process all nodes at that level.
   - Remove node using `q.poll()`.
   - If `i == size - 1`, add `curr.val` to result.
   - Add left child, then right child.
5. Return result.

**Java Code:**

```
class Solution {
    public List<Integer> rightSideView(TreeNode root) {

        List<Integer> result = new ArrayList<>();

        if (root == null) {
            return result;
        }

        Queue<TreeNode> q = new LinkedList<>();
        q.add(root);

        while (!q.isEmpty()) {

            int size = q.size();

            for (int i = 0; i < size; i++) {

                TreeNode curr = q.poll();

                // Last node of every level
                if (i == size - 1) {
                    result.add(curr.val);
                }

                if (curr.left != null) {
                    q.add(curr.left);
                }

                if (curr.right != null) {
                    q.add(curr.right);
                }
            }
        }

        return result;
    }
}
```

**Alternative (Your Approach):**

Instead of adding left child first, add right child first and use `i == 0`.

```
if (curr.right != null) {
    q.add(curr.right);
}

if (curr.left != null) {
    q.add(curr.left);
}

if (i == 0) {
    result.add(curr.val);
}
```

Both approaches give the same right view.

### B. Using Recursion (DFS – Preorder)

**Algorithm:**

1. Create an empty result list.
2. Call `solve(root, 0, result)`.
3. If root is null, return.
4. If `level == result.size()`, add `root.val`.
5. Recursively visit right subtree first.
6. Recursively visit left subtree.
7. Return result.

**Java Code:**

```
class Solution {

    public List<Integer> rightSideView(TreeNode root) {

        List<Integer> result = new ArrayList<>();

        solve(root, 0, result);

        return result;
    }

    void solve(TreeNode root, int level, List<Integer> result) {

        if (root == null) {
            return;
        }

        // First node encountered at this level
        if (level == result.size()) {
            result.add(root.val);
        }

        // Visit right subtree first
        solve(root.right, level + 1, result);

        // Then visit left subtree
        solve(root.left, level + 1, result);
    }
}
```

**Important Logic:**

`level == result.size()`

- Visit right subtree first.
- The first node encountered at each level is the rightmost node.
- Add only that first node to the result.

---

## 3. Quick Comparison – Left View vs Right View

| Approach        | Left View                | Right View               |
| --------------- | ------------------------ | ------------------------ |
| BFS (Queue)     | `i == 0`                 | `i == size - 1`          |
| BFS insertion   | Left → Right             | Left → Right             |
| Alternative BFS | —                        | Right → Left, `i == 0`   |
| DFS (Recursion) | Left → Right             | Right → Left             |
| DFS condition   | `level == result.size()` | `level == result.size()` |

## 4. Time and Space Complexity

**For both BFS and DFS:**

- Time Complexity: `O(N)` – Every node is visited once.
- BFS Auxiliary Space: `O(N)` – Queue can hold up to O(N) nodes.
- DFS Auxiliary Space: `O(H)` – Recursion stack, where H is tree height.
  - Balanced tree: `O(log N)`
  - Skewed tree: `O(N)`

## 5. One-Minute Revision

**LEFT VIEW**

- BFS → First node of every level → `i == 0`
- DFS → Root → Left → Right
- Add when → `level == result.size()`

**RIGHT VIEW**

- BFS → Last node of every level → `i == size - 1`
- DFS → Root → Right → Left
- Add when → `level == result.size()`

**Remember:**

- Queue approach → Use level size to identify first/last node.
- Recursion approach → Use `level == result.size()` to identify the first node visited at each level.
- The traversal order decides whether that first node is the leftmost or rightmost node.

**Important:** In LeetCode, the method name is `rightSideView()` / `leftSideView()` (for the left view, commonly `leftSideView` isn't a standard LeetCode problem method). On GFG, use the exact method signature given in the problem.
