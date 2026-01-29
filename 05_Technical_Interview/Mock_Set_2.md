# Technical Interview - Mock Set 2

## Focus: Data Structures & Algorithms

---

### Q1: Explain different types of data structures.

**Answer:**

**Linear:**
- Array, Stack, Queue, Linked List

**Non-Linear:**
- Tree, Graph

**Hash-based:**
- HashMap, HashSet

---

### Q2: What is the difference between Stack and Queue?

**Answer:**
| Aspect | Stack | Queue |
|--------|-------|-------|
| Order | LIFO | FIFO |
| Operations | push, pop | enqueue, dequeue |
| Access | Top only | Front and Rear |
| Use cases | Undo, recursion | BFS, scheduling |

---

### Q3: Explain different tree traversals.

**Answer:**
```
       1
      / \
     2   3
    / \
   4   5
```

| Traversal | Order | Result |
|-----------|-------|--------|
| Inorder | Left-Root-Right | 4,2,5,1,3 |
| Preorder | Root-Left-Right | 1,2,4,5,3 |
| Postorder | Left-Right-Root | 4,5,2,3,1 |
| Level | BFS | 1,2,3,4,5 |

---

### Q4: Write code to check if a binary tree is BST.

**Answer:**
```java
public boolean isValidBST(TreeNode root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

private boolean validate(TreeNode node, long min, long max) {
    if (node == null) return true;
    if (node.val <= min || node.val >= max) return false;
    return validate(node.left, min, node.val) && 
           validate(node.right, node.val, max);
}
```

---

### Q5: Explain different sorting algorithms and their complexities.

**Answer:**
| Algorithm | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Bubble | O(n) | O(n²) | O(n²) | O(1) |
| Selection | O(n²) | O(n²) | O(n²) | O(1) |
| Insertion | O(n) | O(n²) | O(n²) | O(1) |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) |

---

### Q6: Write Merge Sort algorithm.

**Answer:**
```java
void mergeSort(int[] arr, int left, int right) {
    if (left < right) {
        int mid = left + (right - left) / 2;
        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);
        merge(arr, left, mid, right);
    }
}

void merge(int[] arr, int l, int m, int r) {
    int[] left = Arrays.copyOfRange(arr, l, m + 1);
    int[] right = Arrays.copyOfRange(arr, m + 1, r + 1);
    
    int i = 0, j = 0, k = l;
    while (i < left.length && j < right.length)
        arr[k++] = left[i] <= right[j] ? left[i++] : right[j++];
    while (i < left.length) arr[k++] = left[i++];
    while (j < right.length) arr[k++] = right[j++];
}
```

---

### Q7: What is a Hash Table and how to handle collisions?

**Answer:**
Hash table maps keys to values using hash function.

**Collision Handling:**
1. **Chaining**: Linked list at each bucket
2. **Open Addressing**: Find next empty slot
   - Linear probing
   - Quadratic probing
   - Double hashing

---

### Q8: Find the middle element of a linked list.

**Answer:**
```java
public ListNode findMiddle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```
**Technique**: Floyd's tortoise and hare

---

### Q9: Detect cycle in a linked list.

**Answer:**
```java
public boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

---

### Q10: Explain BFS vs DFS.

**Answer:**
| Aspect | BFS | DFS |
|--------|-----|-----|
| Approach | Level by level | Deep first |
| Data Structure | Queue | Stack/Recursion |
| Memory | More (all children) | Less (single path) |
| Shortest Path | Yes (unweighted) | No |
| Use cases | Shortest path, level order | Topological sort, cycle detection |

---

### Q11: Write code for level order traversal of a tree.

**Answer:**
```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```

---

### Q12: What is Dynamic Programming?

**Answer:**
DP solves complex problems by breaking into overlapping subproblems and storing results.

**Approaches:**
1. **Top-down (Memoization)**: Recursion + cache
2. **Bottom-up (Tabulation)**: Iterative, build from base case

**Example**: Fibonacci
```java
// Memoization
int fib(int n, int[] memo) {
    if (n <= 1) return n;
    if (memo[n] != 0) return memo[n];
    memo[n] = fib(n-1, memo) + fib(n-2, memo);
    return memo[n];
}
```

---

### Q13: Find the longest common subsequence.

**Answer:**
```java
public int lcs(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    int[][] dp = new int[m + 1][n + 1];
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (s1.charAt(i-1) == s2.charAt(j-1))
                dp[i][j] = dp[i-1][j-1] + 1;
            else
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
        }
    }
    return dp[m][n];
}
```

---

### Q14: Explain Dijkstra's algorithm.

**Answer:**
Finds shortest path from source to all vertices in weighted graph.

**Steps:**
1. Initialize distances (source = 0, others = ∞)
2. Use priority queue (min-heap)
3. Pick minimum distance vertex
4. Update distances of adjacent vertices
5. Repeat until all processed

**Complexity**: O((V + E) log V)

---

### Q15: What is the difference between Array and Linked List?

**Answer:**
| Feature | Array | Linked List |
|---------|-------|-------------|
| Memory | Contiguous | Non-contiguous |
| Size | Fixed | Dynamic |
| Access | O(1) random | O(n) sequential |
| Insert/Delete | O(n) | O(1) at known position |
| Memory overhead | Less | More (pointers) |

---

*Practice implementing these algorithms from scratch!*
