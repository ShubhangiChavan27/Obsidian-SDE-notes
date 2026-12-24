## 1. The Problem

Two loops are used in DFS code, and they look different:

```cpp
// Adjacency list, iterative DFS
for (int i = adj[currentNode].size() - 1; i >= 0; i--)

// Adjacency matrix (Number of Provinces)
for (int neighbor = 0; neighbor < cityCount; neighbor++)
```

Why are they different? And why does the forward loop on an adjacency list give a "wrong answer"?
[[DFS of Graph]]             [[3. Number of Provinces]]

---

## 2. A Correction to the Idea

The reason is **not** that "we do not know whether 0 is a neighbor".

- In an **adjacency list**, `adj[node]` contains only real neighbors. Every item in the list is already a neighbor. The loop index `i` is a **position in the list**, not a vertex number. The vertex is `adj[node][i]`.
- In an **adjacency matrix**, `matrix[node][j]` has one cell for every vertex. A cell may be `0` (not a neighbor) or `1` (neighbor). So we must check every vertex from `0` to `n - 1`.

So the two loops differ because the **data structures are different**.

---

## 3. Why the Backward Loop on the List?

This is only about **the order of the output**, and it applies to **iterative DFS with a stack**.

- A stack is Last In, First Out.
- If we push neighbors from left to right, the **last** neighbor is popped **first**.
- The traversal then visits neighbors from right to left.
- Recursive DFS visits neighbors from left to right.

To make the iterative DFS give the same order as recursive DFS, we push the neighbors in **reverse order**. Then the first neighbor is on top of the stack.

**Why backward on the list:** a stack pops the last item pushed first. Pushing neighbors from left to right makes the traversal go right to left. Pushing in reverse gives the same order as recursive DFS.

> [!tip] Remember Backward loop = stack order fix. It is not about whether `0` is a neighbor.

The forward loop is not a wrong traversal. It is a valid DFS, but it gives a **different order**. When a problem (for example, on GeeksforGeeks) expects the exact order of the adjacency list, the checker marks the forward loop as wrong.

> [!note] If the problem accepts any valid DFS order, both loops are correct.

---

## 4. Code

### 4.1 Adjacency list, iterative DFS (order matches recursive DFS)

```cpp
vector<int> dfsOfGraph(int vertexCount, vector<vector<int>>& adj) {
    vector<int> dfsOrder;
    vector<bool> isVisited(vertexCount, false);
    stack<int> nodeStack;

    nodeStack.push(0);                       // start from vertex 0

    while (!nodeStack.empty()) {
        int currentNode = nodeStack.top();
        nodeStack.pop();

        if (isVisited[currentNode]) continue; // skip if already processed
        isVisited[currentNode] = true;
        dfsOrder.push_back(currentNode);

        // Push neighbors in reverse, so the first neighbor is popped first
        for (int index = adj[currentNode].size() - 1; index >= 0; index--) {
            int neighbor = adj[currentNode][index];
            if (!isVisited[neighbor]) {
                nodeStack.push(neighbor);
            }
        }
    }
    return dfsOrder;
}
```

### 4.2 Adjacency matrix (Number of Provinces)

```cpp
void dfs(int currentCity, vector<vector<int>>& isConnected, vector<bool>& isVisited) {
    isVisited[currentCity] = true;

    int cityCount = isConnected.size();
    // Matrix has one cell for every city, so we must check all of them
    for (int neighbor = 0; neighbor < cityCount; neighbor++) {
        if (isConnected[currentCity][neighbor] == 1 && !isVisited[neighbor]) {
            dfs(neighbor, isConnected, isVisited);
        }
    }
}
```

Here the order does not matter (we only count components), so a forward loop is fine.

---

## 5. Dry Run

Graph (adjacency list):

```
adj[0] = [1, 2]
adj[1] = [0, 3]
adj[2] = [0, 4]
adj[3] = [1]
adj[4] = [2]
```

Expected recursive DFS order from 0: `0 1 3 2 4`

### 5.1 Backward loop (reverse push)

|Step|Pop|Visited?|Output so far|Stack after pushes (top on the right)|
|---|---|---|---|---|
|1|0|no|0|push 2, then 1 gives `[2, 1]`|
|2|1|no|0 1|neighbors `[0, 3]`: 0 visited, push 3 gives `[2, 3]`|
|3|3|no|0 1 3|neighbor `[1]` visited, stack `[2]`|
|4|2|no|0 1 3 2|neighbors `[0, 4]`: push 4 gives `[4]`|
|5|4|no|0 1 3 2 4|stack empty|

Result: `0 1 3 2 4` (same as recursive DFS)

### 5.2 Forward loop (normal push)

|Step|Pop|Visited?|Output so far|Stack after pushes (top on the right)|
|---|---|---|---|---|
|1|0|no|0|push 1, then 2 gives `[1, 2]`|
|2|2|no|0 2|neighbors `[0, 4]`: push 4 gives `[1, 4]`|
|3|4|no|0 2 4|neighbor `[2]` visited, stack `[1]`|
|4|1|no|0 2 4 1|neighbors `[0, 3]`: push 3 gives `[3]`|
|5|3|no|0 2 4 1 3|stack empty|

Result: `0 2 4 1 3` (valid DFS, but a different order, so the answer is marked wrong)

---

## 6. Summary

| Point                    | Adjacency List                                                  | Adjacency Matrix                               |
| ------------------------ | --------------------------------------------------------------- | ---------------------------------------------- |
| What is stored           | Only real neighbors                                             | A cell for every vertex pair (0 or 1)          |
| Loop range               | `0` to `adj[node].size() - 1` (positions)                       | `0` to `n - 1` (all vertices)                  |
| Need to check the value? | No, every item is a neighbor                                    | Yes, check `matrix[node][j] == 1`              |
| Why loop backward?       | Only for iterative DFS, to keep the same order as recursive DFS | Not needed unless a specific order is required |
