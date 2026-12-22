# **Top View of Binary Tree – Java DSA Notes**

**Problem:** Return the nodes visible when a binary tree is viewed from the top.

## **1. Core Concept – Horizontal Distance (HD)**

- Root → HD = 0
- Left child → HD - 1
- Right child → HD + 1
- For every HD, select the **topmost node (minimum depth)**.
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

Horizontal distances:

```
          1 (0)
        /       \
     2 (-1)     3 (+1)
        \       /   \
       4 (0)  5 (0)  6 (+2)
         \
         7 (+1)
```

**Top View = [2, 1, 3, 6]**

## **2. Method 1: BFS – Level Order Traversal (Optimal / Preferred)**

**Idea:** BFS visits nodes level by level (top to bottom). Therefore, the first node encountered at each HD is the topmost node.

**Algorithm:**

1. Create a queue storing `(Node, HD)`.
2. Insert root with HD = 0.
3. Create a TreeMap to store `HD → Node value`.
4. While queue is not empty:
   - Remove the front node.
   - If HD is not present in the map, insert it.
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
    public ArrayList<Integer> topView(Node root) {

        ArrayList<Integer> ans = new ArrayList<>();

        if (root == null) return ans;

        TreeMap<Integer, Integer> map = new TreeMap<>();
        Queue<Pair> q = new LinkedList<>();

        q.add(new Pair(root, 0));

        while (!q.isEmpty()) {

            Pair curr = q.poll();

            Node node = curr.node;
            int hd = curr.hd;

            // Store only the first node at this HD
            if (!map.containsKey(hd)) {
                map.put(hd, node.data);
            }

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

- Time: O(N log N) – TreeMap lookup/insertion for N nodes.
- Space: O(N) – Queue + TreeMap.

## **3. Method 2: DFS – Recursion**

**Idea:** DFS does not visit nodes level by level. A deeper node might be visited before a higher node at the same HD.

Therefore, we maintain the **depth** of every node and store the node having minimum depth for each HD.

**Algorithm:**

1. Start DFS with HD = 0 and depth = 0.
2. If HD is not present, insert the node.
3. If HD exists, update only when current depth is smaller.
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

        // Store if HD is new or current node is higher
        if (!map.containsKey(hd) ||
            depth < map.get(hd).depth) {

            map.put(hd, new Pair(root.data, depth));
        }

        // Left subtree
        dfs(root.left, hd - 1, depth + 1);

        // Right subtree
        dfs(root.right, hd + 1, depth + 1);
    }

    ArrayList<Integer> topView(Node root) {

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

- Time: O(N log N) – TreeMap operations for N nodes.
- Space: O(N) – TreeMap + recursion stack (worst case).

## **4. BFS vs DFS – Comparison**

| Feature        | BFS              | DFS                 |
| -------------- | ---------------- | ------------------- |
| Traversal      | Level order      | Recursion           |
| Data structure | Queue            | Call stack          |
| HD tracking    | Yes              | Yes                 |
| Depth tracking | Not required     | Required            |
| Selection      | First node at HD | Minimum depth at HD |
| Time           | O(N log N)       | O(N log N)          |
| Space          | O(N)             | O(N)                |

## **5. Important Interview Concepts**

| Question          | Answer                                            |
| ----------------- | ------------------------------------------------- |
| Why HD?           | To identify the horizontal position of each node. |
| Why TreeMap?      | To maintain HD in sorted order.                   |
| Why BFS?          | It visits upper levels before lower levels.       |
| Why depth in DFS? | To identify the topmost node at each HD.          |
| Why not HashMap?  | It does not maintain sorted HD order.             |

## **6. Quick Revision – Top, Bottom & Vertical View**

| Traversal      | What to store?                                                        |
| -------------- | --------------------------------------------------------------------- |
| Top View       | First/topmost node at each HD                                         |
| Bottom View    | Last/bottommost node at each HD (with appropriate depth/tie handling) |
| Vertical Order | All nodes grouped by HD                                               |

**Remember:**

- Top View → Minimum depth.
- Bottom View → Maximum depth.
- Vertical Order → All nodes.
- BFS → First node at each HD for Top View.
- DFS → Compare depth to find Top View.



Interview takeaway

&#x20;BFS is generally preferred for Top View because its level-order traversal makes selecting the topmost node straightforward. DFS is also valid when we track depth.
