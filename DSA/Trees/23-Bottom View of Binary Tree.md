# **Bottom View of Binary Tree – Java DSA Notes**

## **1. Core Concept – Horizontal Distance (HD)**

**Problem:** Return the nodes visible when a binary tree is viewed from the bottom.

- Root → HD = 0
- Left child → HD - 1
- Right child → HD + 1
- For every HD, select the **bottommost node (maximum depth)**.
- Return nodes from left to right (sorted HD).

Example:

```
          1
        /   \
       2     3
        \   / \
         4 5   6
          \
           7
```

**Bottom View = [2, 4, 7, 6]**

| HD | Bottommost node |
| -- | --------------- |
| -1 | 2               |
| 0  | 4               |
| +1 | 7               |
| +2 | 6               |

## **2. Method 1: BFS – Level Order Traversal (Preferred)**

**Idea:** BFS visits nodes level by level. Every time we encounter a node at an existing HD, update the map with the new node.

`map.put()` automatically replaces the old value if the key already exists. No deletion is required.

**Algorithm:**

1. Create a queue storing `(Node, HD)`.
2. Insert root with HD = 0.
3. Create a TreeMap: `HD → Node value`.
4. While queue is not empty:
   - Remove the front node.
   - Update the map using `map.put(hd, node.data)`.
   - Add left child with HD - 1.
   - Add right child with HD + 1.
5. Return map values in sorted HD order.

**Java Code:**

```
class Pair {
    Node node;
    int hd;

    Pair(Node node, int hd) {
        this.node = node;
        this.hd = hd;
    }
}

class Solution {
    public ArrayList<Integer> bottomView(Node root) {

        ArrayList<Integer> ans = new ArrayList<>();

        if (root == null) return ans;

        TreeMap<Integer, Integer> map = new TreeMap<>();
        Queue<Pair> q = new LinkedList<>();

        q.add(new Pair(root, 0));

        while (!q.isEmpty()) {

            Pair curr = q.poll();

            Node node = curr.node;
            int hd = curr.hd;

            // Always update the value at this HD
            map.put(hd, node.data);

            if (node.left != null) {
                q.add(new Pair(node.left, hd - 1));
            }

            if (node.right != null) {
                q.add(new Pair(node.right, hd + 1));
            }
        }

        // TreeMap automatically sorts HD
        for (int val : map.values()) {
            ans.add(val);
        }

        return ans;
    }
}
```

**Complexity:**

- Time: O(N log N) – N nodes, TreeMap operations take O(log N).
- Space: O(N) – Queue + TreeMap.

## **3. Method 2: DFS – Recursion**

**Idea:** DFS does not visit nodes level by level. Therefore, we maintain the depth of each node and store the node having maximum depth at every HD.

**Algorithm:**

1. Start DFS with HD = 0 and depth = 0.
2. If HD is not present, insert the node.
3. If HD exists, update only when current depth is greater than or equal to stored depth.
4. Go left with HD - 1 and depth + 1.
5. Go right with HD + 1 and depth + 1.
6. Return values in sorted HD order.

**Java Code:**

```
class Pair {
    int val;
    int depth;

    Pair(int val, int depth) {
        this.val = val;
        this.depth = depth;
    }
}

class Solution {

    TreeMap<Integer, Pair> map = new TreeMap<>();

    void dfs(Node root, int hd, int depth) {

        if (root == null) return;

        // Store if HD is new or current node is deeper
        if (!map.containsKey(hd) ||
            depth >= map.get(hd).depth) {

            map.put(hd, new Pair(root.data, depth));
        }

        // Left subtree
        dfs(root.left, hd - 1, depth + 1);

        // Right subtree
        dfs(root.right, hd + 1, depth + 1);
    }

    ArrayList<Integer> bottomView(Node root) {

        map.clear();

        ArrayList<Integer> ans = new ArrayList<>();

        if (root == null) return ans;

        dfs(root, 0, 0);

        for (Pair p : map.values()) {
            ans.add(p.val);
        }

        return ans;
    }
}
```

**Complexity:**

- Time: O(N log N) – TreeMap operations.
- Space: O(N) – TreeMap + recursion stack (worst case).

**Note:** `>=` means that when two nodes have the same HD and depth, the later visited node replaces the earlier one. This follows the common right-side tie-breaking convention.

## **4. BFS vs DFS**

| Feature        | BFS               | DFS           |
| -------------- | ----------------- | ------------- |
| Traversal      | Level order       | Recursion     |
| Data structure | Queue             | Call stack    |
| Depth tracking | Not required      | Required      |
| Selection      | Update every time | Maximum depth |
| Time           | O(N log N)        | O(N log N)    |
| Space          | O(N)              | O(N)          |

## **5. Top View vs Bottom View**

| Top View                   | Bottom View                 |
| -------------------------- | --------------------------- |
| Minimum depth              | Maximum depth               |
| First node at each HD      | Bottommost node at each HD  |
| BFS: Insert only if absent | BFS: Always update          |
| DFS: `depth < storedDepth` | DFS: `depth >= storedDepth` |

## **6. Important Java Concept – Map.put()**

```
map.put(0, 1);  // HD 0 → 1
map.put(0, 4);  // HD 0 → 4 (replaces 1)
map.put(0, 7);  // HD 0 → 7 (replaces 4)
```

- Existing key → Value gets replaced.
- New key → New entry gets inserted.
- `TreeMap` → Automatically maintains sorted keys.
- No need to delete the previous entry.

## **7. Quick Revision**

**Bottom View = Maximum depth at every HD.**

Remember:

1. Root HD = 0.
2. Left = HD - 1.
3. Right = HD + 1.
4. BFS → Always use `map.put(hd, node.data)`.
5. DFS → Compare depth and keep the maximum.
6. TreeMap → Maintains left-to-right ordering.

**Interview tip:** Prefer BFS for Bottom View because level-order traversal naturally processes upper levels before lower levels, allowing us to overwrite previous values as we encounter deeper nodes.
