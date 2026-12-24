
# Algorithms MCQ Set - 15 Questions

## Quick Answer Table

|No.|Topic|Answer|
|---|---|---|
|1|Recurrence T(n) = 3T(n/3) + n / log n|**2. O(n log log n)**|
|2|Randomized algorithm, expected O(n)|**1. Its average-case is always O(n)**|
|3|Quadratic probing at load factor 0.7|**1. O(1)**|
|4|Persistent array|**1. Segment Tree with path copying**|
|5|Maximum sum submatrix|**2. DP + Kadane's Algorithm**|
|6|Aho-Corasick|**2. KMP + Trie + BFS**|
|7|Binary search on empty array|**4. Depends on implementation**|
|8|Circular queue, front == rear, not empty|**2. 1**|
|9|Subset-sum approximation heuristic|**2. Greedy**|
|10|High-entropy / low-entropy partitioning|**4. Information Theoretic Partitioning**|
|11|Bipartite check in linear time|**2. BFS with coloring**|
|12|O(n) tree traversal, constant stack|**3. Morris Inorder**|
|13|Median of a stream|**3. Max + Min Heap**|
|14|Range frequency queries, static data|**2. Persistent Segment Tree**|
|15|Nested loop output|**2. 0 -1 -2 ... (triangular pattern)**|

> [!note] Confidence Questions 1, 3, 4, 5, 6, 11, 12, 13, 15 are standard results. Questions 2, 7, 8, 9, 10, 14 depend on how the question writer defines terms. I explain the reason for each, so you can judge.

---

## 1. T(n) = 3T(n/3) + n / log n

**Answer: O(n log log n)**

### Logic

- Here a = 3 and b = 3, so n^(log_3 3) = n.
- f(n) = n / log n is smaller than n, but only by a log factor. It is **not** polynomially smaller, so Master Theorem case 1 does not apply. The basic Master Theorem cannot solve this one. Use the recursion tree.
- At level i there are 3^i subproblems, each of size n / 3^i. The cost of one level is:

```
3^i * (n / 3^i) / log(n / 3^i)  =  n / (log n - i * log 3)
```

- There are about log_3 n levels. Adding them gives n times a harmonic series:

```
T(n) = n * (1/log n + 1/(log n - c) + ... + 1/c)  ~  n * ln(log n)
```

- The harmonic sum of k terms is about log k. Here k = log n, so the sum is log log n.
- The leaf level costs Theta(n), which is smaller than n log log n.

### Dry run (n = 3^k, using log base 3 for simplicity)

Take n = 3^4 = 81, so log n = 4.

|Level|Subproblems|Size each|Cost per level|
|---|---|---|---|
|0|1|81|81 / 4 = 20.25|
|1|3|27|81 / 3 = 27|
|2|9|9|81 / 2 = 40.5|
|3|27|3|81 / 1 = 81|
|4 (leaves)|81|1|81|

Sum of the first four levels = 81 x (1/4 + 1/3 + 1/2 + 1) = 81 x H(4), where H is the harmonic number. This matches n x (log log n) growth.

---

## 2. Randomized algorithm: expected O(n), worst-case O(n^2)

**Answer: Option 1 - Its average-case is always O(n)**

### Logic

- "Expected time" for a randomized algorithm is measured over the **algorithm's own random choices**. The bound holds for **every input**.
- Because it holds for every input, it also holds when averaged over any input distribution. So the average-case is O(n).
- Option 2 is false: worst-case is O(n^2), so there is no guarantee of O(n) in each run.
- Option 3 is false: amortized cost is about a sequence of operations, and nothing here says O(n log n).
- Option 4 is false in the usual definition: expected time does **not** depend on the input distribution. It depends only on the random bits. (Example: randomized quicksort.)

> [!warning] Exam note Some question writers treat option 4 as true. By the standard definition, option 1 is the safer answer.

---

## 3. Quadratic probing insert at load factor about 0.7

**Answer: O(1)**

### Logic

- Expected probes depend on the load factor alpha, not on n.
- At alpha = 0.7 (below 1), the expected number of probes is a small constant. A useful estimate for open addressing is about 1 / (1 - alpha) = 1 / 0.3, about 3.3 probes.
- A constant number of probes means O(1) expected time.
- Note: quadratic probing is only guaranteed to find an empty slot if the table size is prime and alpha is at most 0.5. At 0.7, it can fail to find a slot in theory. But the expected-time answer in exams is still O(1).

### Dry run (table size 7, h(k) = k mod 7, probe step i^2)

Insert 10: slot 3, empty, placed. (1 probe) Insert 17: slot 3 is full. Try (3 + 1) mod 7 = 4, empty, placed. (2 probes) Insert 24: slot 3 full, slot 4 full, try (3 + 4) mod 7 = 0, empty, placed. (3 probes) The number of probes stays small and does not grow with table size.

---

## 4. Persistent array with O(log n) update and access

**Answer: Segment Tree with path copying**

### Logic

- Persistent means old versions stay available after an update.
- Store the array in the leaves of a balanced binary tree (segment tree). The tree has height log n.
- To update one position, copy **only the nodes on the path from root to that leaf** (log n nodes). All other nodes are shared with the old version.
- Each update returns a new root. Access walks one path, O(log n).
- A Hash Map and a Skip List do not give this guarantee simply. An AVL tree can also be made persistent with path copying, but the segment tree is the standard answer for arrays.

### Dry run (array of 4 values: [5, 8, 2, 9], update index 2 to 7)

```
Version 1 root: [0-3]
   left [0-1] -> leaves 5, 8
   right [2-3] -> leaves 2, 9
```

Update index 2:

1. Copy leaf 2, new value 7.
2. Copy its parent [2-3], pointing to new leaf 7 and the old leaf 9.
3. Copy the root [0-3], pointing to old left [0-1] and new right [2-3].

Version 2 shares [0-1] with Version 1. Only 3 nodes were created (log n + 1).

---

## 5. Maximum sum submatrix in a 2D grid

**Answer: DP + Kadane's Algorithm**

### Logic

- Fix a top row and a bottom row. Add the rows together column by column to make a 1D array.
- The best submatrix between these two rows is the maximum subarray of this 1D array. Kadane's algorithm solves that in O(cols).
- Try all pairs of rows: O(rows^2 x cols). This is O(n^3) for an n x n grid.
- Brute force with prefix sums is O(n^4), slower.

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;

// Kadane: maximum sum of a contiguous subarray
int kadane(const vector<int>& values) {
    int bestSum = values[0];
    int currentSum = values[0];
    for (int i = 1; i < (int)values.size(); i++) {
        currentSum = max(values[i], currentSum + values[i]); // extend or restart
        bestSum = max(bestSum, currentSum);
    }
    return bestSum;
}

int maxSumSubmatrix(const vector<vector<int>>& grid) {
    int rowCount = grid.size();
    int colCount = grid[0].size();
    int answer = INT_MIN;

    for (int topRow = 0; topRow < rowCount; topRow++) {
        vector<int> columnSum(colCount, 0);       // sums of rows topRow..bottomRow
        for (int bottomRow = topRow; bottomRow < rowCount; bottomRow++) {
            for (int col = 0; col < colCount; col++) {
                columnSum[col] += grid[bottomRow][col];   // add the new row
            }
            answer = max(answer, kadane(columnSum));      // best strip for these rows
        }
    }
    return answer;
}
```

### Dry run

Grid:

```
 1  2 -1
-3  4  2
```

|topRow|bottomRow|columnSum|Kadane result|
|---|---|---|---|
|0|0|[1, 2, -1]|3|
|0|1|[-2, 6, 1]|7 (6 + 1)|
|1|1|[-3, 4, 2]|6 (4 + 2)|

Answer = 7. This is the submatrix of columns 1-2 in both rows: 2 + (-1) + 4 + 2 = 7.

---

## 6. Aho-Corasick string matching

**Answer: KMP + Trie + BFS**

### Logic

- Put all patterns into a **Trie**.
- Add **failure links** to each node. A failure link points to the longest proper suffix of the current text that is also a prefix in the Trie. This is the same idea as the KMP failure function.
- Build the failure links level by level using **BFS**.
- Then scan the text once. Total time is O(text length + total pattern length + matches).
- Rabin-Karp uses hashing, and a suffix tree is a different structure.

### Dry run (patterns "he" and "she", text "ushe")

Trie:

```
root -> h -> e          (pattern "he")
root -> s -> h -> e     (pattern "she")
```

Failure links (built by BFS): s -> root, s-h -> h, s-h-e -> h-e.

Scan "ushe":

1. `u`: no edge from root, stay at root.
2. `s`: go to node s.
3. `h`: go to node s-h.
4. `e`: go to node s-h-e. This is the end of "she", so report "she". Follow the failure link to h-e, the end of "he", so also report "he".

Both patterns are found in one pass.

---

## 7. Binary search on an empty array

**Answer: Depends on implementation**

### Logic

- With an empty array, low = 0 and high = size - 1 = -1. The loop condition `low <= high` is false at once, so the loop does not run.
- The standard "not found" return is -1. But different libraries return different things:
    - Java `Arrays.binarySearch`: returns -(insertion point) - 1, which is -1 for an empty array.
    - C++ `lower_bound`: returns an iterator to the end (position 0).
    - Some custom code returns 0 or the insertion index.
- Segmentation fault happens only with a bad implementation that reads `arr[mid]` without checking.
- So the correct answer to a general question is "depends on implementation". If the question had said "returns the index or -1", the answer would be -1.

### Code

```cpp
// Returns index of target, or -1 if not found
int binarySearch(const vector<int>& sortedArray, int target) {
    int low = 0;
    int high = (int)sortedArray.size() - 1;   // -1 for an empty array

    while (low <= high) {
        int mid = low + (high - low) / 2;     // avoids integer overflow
        if (sortedArray[mid] == target) return mid;
        if (sortedArray[mid] < target) low = mid + 1;
        else high = mid - 1;
    }
    return -1;                                // not found
}
```

### Dry run (empty array, target 5)

1. low = 0, high = -1.
2. Check `0 <= -1`: false. The loop is skipped.
3. Return -1.

---

## 8. Circular queue with front == rear but not empty

**Answer: 1**

### Logic

- In a circular queue, front == rear can mean **empty** or **full**.
- If the queue is not empty and front == rear, then the queue is **full**. This is possible only when the queue tracks its size with a separate counter (or a flag).
- The smallest capacity for which a queue can be full and non-empty is **1**: one slot, holding one element. Capacity 0 cannot hold anything.
- "Impossible without sentinel" is true only for the design that leaves one slot unused. In that design, front == rear always means empty. But the question does not say this, so 1 is the minimum.

### Code

```cpp
class CircularQueue {
    vector<int> data;
    int frontIndex = 0;
    int rearIndex = 0;     // next position to write
    int count = 0;         // separate counter allows front == rear when full
public:
    CircularQueue(int capacity) : data(capacity) {}

    bool enqueue(int value) {
        if (count == (int)data.size()) return false;   // full
        data[rearIndex] = value;
        rearIndex = (rearIndex + 1) % data.size();
        count++;
        return true;
    }
};
```

### Dry run (capacity 1)

1. Start: frontIndex = 0, rearIndex = 0, count = 0. This is empty, front == rear.
2. enqueue(10): data[0] = 10, rearIndex = (0 + 1) % 1 = 0, count = 1.
3. Now frontIndex == rearIndex == 0 and count = 1, so the queue is not empty. Minimum capacity = 1.

---

## 9. Heuristic for subset-sum approximation

**Answer: Greedy**

### Logic

- Meet-in-the-middle and Tabulation DP are **exact** methods. They are not heuristics. Meet-in-the-middle takes O(2^(n/2)). DP takes O(n x target), which is slow when the target is large.
- Random sampling gives no useful guarantee.
- A **greedy** method (sort in descending order, add an item if it still fits) is a fast, simple heuristic. It runs in O(n log n) and gives a close sum.
- For a proven guarantee, the real tool is an FPTAS (trimming the list of sums), but it is not in the options.

### Dry run (values [8, 7, 5, 3], target 12)

Sort descending: [8, 7, 5, 3].

1. Take 8. Sum = 8 (fits, 8 <= 12).
2. Try 7: 8 + 7 = 15 > 12, skip.
3. Try 5: 8 + 5 = 13 > 12, skip.
4. Try 3: 8 + 3 = 11 <= 12, take. Sum = 11.

Result 11. The exact best is 12 (7 + 5), so greedy is close but not always optimal. This is the typical trade-off of a heuristic.

---

## 10. Divide and conquer using high-entropy and low-entropy regions

**Answer: Information Theoretic Partitioning**

### Logic

- Entropy measures how mixed or unpredictable the data is.
- Splitting a problem by entropy, with regions of high entropy handled separately from regions of low entropy, is a partitioning based on information theory.
- Bitmasking is a state-encoding method. Entropy Pruning removes branches and does not divide the problem. Adaptive Sampling chooses where to sample.
- This question is not a standard textbook topic. The name "Information Theoretic Partitioning" matches the description best.

> [!warning] Low confidence This is a matching-by-meaning answer. Check the "Show Solution" text on the quiz site to confirm.

---

## 11. Is a graph bipartite, in linear time

**Answer: BFS with coloring**

### Logic

- A graph is bipartite if its nodes can be split into two groups so that every edge joins nodes from different groups. This is the same as 2-coloring the graph.
- Start BFS from a node and give it color 0. Every neighbor gets the opposite color.
- If you meet a neighbor that already has the **same** color as the current node, the graph is not bipartite (it has an odd cycle).
- Each node and edge is visited once, so the time is O(V + E).
- DFS can do the same job. BFS with coloring is the standard answer because the colors follow the BFS levels. Topological sort and Eulerian check solve different problems.
- For a graph with several components, start a new BFS from every unvisited node.

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;

// Returns true if the graph can be 2-colored
bool isBipartite(const vector<vector<int>>& adjacency) {
    int nodeCount = adjacency.size();
    vector<int> color(nodeCount, -1);          // -1 means not colored yet

    for (int start = 0; start < nodeCount; start++) {
        if (color[start] != -1) continue;      // already handled in an earlier component

        queue<int> bfsQueue;
        bfsQueue.push(start);
        color[start] = 0;

        while (!bfsQueue.empty()) {
            int current = bfsQueue.front();
            bfsQueue.pop();

            for (int neighbor : adjacency[current]) {
                if (color[neighbor] == -1) {
                    color[neighbor] = 1 - color[current];   // opposite color
                    bfsQueue.push(neighbor);
                } else if (color[neighbor] == color[current]) {
                    return false;                           // same color on an edge
                }
            }
        }
    }
    return true;
}
```

### Dry run

Graph A (square): edges 0-1, 1-2, 2-3, 3-0.

1. Color node 0 = 0. Queue: [0].
2. Pop 0. Neighbors 1 and 3 are uncolored, so both get color 1. Queue: [1, 3].
3. Pop 1. Neighbor 0 has color 0 (different from 1, fine). Neighbor 2 is uncolored, so it gets color 0. Queue: [3, 2].
4. Pop 3. Neighbor 2 has color 0 (different from 1, fine). Neighbor 0 has color 0 (fine).
5. Pop 2. Neighbors 1 and 3 have color 1 (different from 0, fine).
6. Result: true.

Graph B (triangle): edges 0-1, 1-2, 2-0.

1. Node 0 = 0. Nodes 1 and 2 get color 1.
2. Pop 1. Neighbor 2 has color 1, the same as node 1. Return false.

---

## 12. Tree traversal with O(n) time and constant extra stack

**Answer: Morris Inorder**

### Logic

- Recursive DFS uses the call stack, which is O(h) deep (h = tree height). Iterative BFS uses a queue of size up to O(n). Iterative DFS with a visited set uses O(n) memory.
- **Morris traversal** uses no stack. It makes a temporary link from the **inorder predecessor** (the rightmost node of the left subtree) back to the current node. After the left subtree is done, the link is used to come back, and then it is removed.
- Each edge is walked at most twice, so the time is O(n) and the extra space is O(1). The tree is restored to its original shape at the end.

### Code

```cpp
struct TreeNode {
    int value;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int v) : value(v), left(nullptr), right(nullptr) {}
};

vector<int> morrisInorder(TreeNode* root) {
    vector<int> result;
    TreeNode* current = root;

    while (current != nullptr) {
        if (current->left == nullptr) {
            result.push_back(current->value);       // no left child: visit and go right
            current = current->right;
        } else {
            // find the inorder predecessor
            TreeNode* predecessor = current->left;
            while (predecessor->right != nullptr && predecessor->right != current) {
                predecessor = predecessor->right;
            }

            if (predecessor->right == nullptr) {
                predecessor->right = current;       // make the temporary link
                current = current->left;
            } else {
                predecessor->right = nullptr;       // remove the link
                result.push_back(current->value);   // left side is done: visit
                current = current->right;
            }
        }
    }
    return result;
}
```

### Dry run

Tree:

```
    2
   / \
  1   3
```

1. current = 2. It has a left child. Predecessor = 1 (rightmost of the left subtree). 1's right is null, so set 1.right = 2 (link). Move current = 1.
2. current = 1. No left child. Visit 1. Move current = 1.right = 2 (using the link).
3. current = 2. Left child exists. Predecessor = 1, and 1.right == 2, so the link exists. Remove the link (1.right = null). Visit 2. Move current = 3.
4. current = 3. No left child. Visit 3. Move current = null. Stop.

Output: [1, 2, 3]. The tree is back to normal.

---

## 13. Median of a data stream

**Answer: Max Heap + Min Heap**

### Logic

- Keep the smaller half of the numbers in a **max heap** (top = largest of the small half).
- Keep the larger half in a **min heap** (top = smallest of the large half).
- Keep the sizes equal, or let the max heap have one extra element.
- The median is the top of the max heap (odd count) or the average of both tops (even count).
- Insert is O(log n). Reading the median is O(1).
- An AVL tree also works but is heavier, and finding the median needs extra size information. A single heap cannot give the middle value.

### Code

```cpp
class MedianFinder {
    priority_queue<int> smallerHalf;                              // max heap
    priority_queue<int, vector<int>, greater<int>> largerHalf;    // min heap
public:
    void addNumber(int number) {
        smallerHalf.push(number);                  // step 1: put in the small half
        largerHalf.push(smallerHalf.top());        // step 2: move its largest to the large half
        smallerHalf.pop();

        if (largerHalf.size() > smallerHalf.size()) {   // step 3: rebalance
            smallerHalf.push(largerHalf.top());
            largerHalf.pop();
        }
    }

    double findMedian() {
        if (smallerHalf.size() > largerHalf.size()) return smallerHalf.top();
        return (smallerHalf.top() + largerHalf.top()) / 2.0;
    }
};
```

### Dry run (stream: 5, 2, 8, 1)

1. Add 5: smaller = {5}, push 5 to larger = {5}, pop smaller = {}. Larger is bigger, so move 5 back. smaller = {5}, larger = {}. Median = 5.
2. Add 2: smaller = {5, 2}. Move top 5 to larger: larger = {5}, smaller = {2}. Sizes are equal. Median = (2 + 5) / 2 = 3.5.
3. Add 8: smaller = {2, 8}. Move top 8 to larger: larger = {5, 8}, smaller = {2}. Larger is bigger, so move 5 back: smaller = {5, 2}, larger = {8}. Median = 5.
4. Add 1: smaller = {5, 2, 1}. Move top 5 to larger: larger = {5, 8}, smaller = {2, 1}. Sizes are equal. Median = (2 + 5) / 2 = 3.5.

Check: sorted [1, 2, 5, 8], median = (2 + 5) / 2 = 3.5. Correct.

---

## 14. Range frequency queries on static data

**Answer: Persistent Segment Tree**

### Logic

- A range frequency query asks: "how many times does value x (or how many values in a value range) appear in positions L to R?"
- Build a persistent segment tree over the **values**, with one version per array position. Version i holds the counts for the first i elements.
- The answer for positions L to R is: count from version R minus count from version L - 1. Each query is O(log n).
- A Fenwick tree is best when the data **changes** (point updates), and it does not answer position-range questions about values easily. A hash map cannot answer range questions. A trie is for strings.
- Another valid method for one value: store the sorted list of positions for each value and use binary search.

### Dry run (array [3, 1, 3, 2, 3], query: how many 3s in positions 2 to 5, 1-indexed)

1. Count of value 3 in version 5 (first 5 elements) = 3.
2. Count of value 3 in version 1 (first 1 element) = 1.
3. Answer = 3 - 1 = 2. Check: positions 3 and 5 hold the value 3. Correct.

---

## 15. Output of the nested loop

```cpp
for (int i = 0; i < n; i++)
    for (int j = i; j < n; j++)
        cout << i - j << " ";
```

**Answer: Option 2 - 0 -1 -2 ... (triangular pattern)**

### Logic

- The inner loop starts at j = i, so the first value in each row is i - i = 0.
- Then j grows, so i - j becomes 0, -1, -2, and so on, down to i - (n - 1).
- The inner loop gets shorter as i grows: row 0 has n values, row 1 has n - 1 values, ... the last row has 1 value. Total values = n(n + 1) / 2. This is a triangle shape.
- It compiles without errors. It is not n^2 zeros, because the values change with j.
- Options 1 and 2 look alike. Option 2 is the complete one because it names the triangular pattern.

### Dry run (n = 3)

|i|j values|Printed|
|---|---|---|
|0|0, 1, 2|0 -1 -2|
|1|1, 2|0 -1|
|2|2|0|

Full output: `0 -1 -2 0 -1 0`

---

## Review Checklist

- [ ] Recurrence with n / log n: master theorem fails, use the recursion tree (harmonic sum gives log log n)
- [ ] Randomized expected time is over random choices, not over the input
- [ ] Open addressing cost depends on load factor, not on n
- [ ] Persistent structure = path copying, new root for each version
- [ ] Max submatrix = fix two rows + Kadane on column sums, O(n^3)
- [ ] Aho-Corasick = Trie + failure links (KMP idea) built by BFS
- [ ] Bipartite = 2-coloring with BFS; same color on an edge means not bipartite
- [ ] Morris traversal = temporary links to the inorder predecessor, O(1) extra space
- [ ] Running median = max heap (small half) + min heap (large half)
- [ ] Range frequency on static data = persistent segment tree, version R minus version L - 1
- [ ] Loop with j starting at i prints a triangle: n(n + 1) / 2 values