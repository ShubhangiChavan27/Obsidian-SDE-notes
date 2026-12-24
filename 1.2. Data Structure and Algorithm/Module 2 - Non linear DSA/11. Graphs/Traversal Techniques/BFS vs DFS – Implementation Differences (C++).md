## 1. Core difference

|Concept|BFS|DFS (Iterative)|
|---|---|---|
|Data structure|Queue|Stack|
|Processing order|FIFO|LIFO|
|Traversal|Level by level|Go deep first|
|Neighbour iteration|Usually forward|Often reverse|
|Starting node|Usually 0|Usually 0|

## 2. BFS Implementation

### Key logic

1. Push starting node into the queue.
2. Mark it visited immediately when pushing.
3. Pop a node and add it to the output.
4. Explore all its unvisited neighbours.
5. Mark each neighbour visited and push it into the queue.
### Code

```c++
vector<int> bfs(vector<vector<int>>& adj) {
    int n = adj.size();

    vector<bool> visited(n, false);
    vector<int> bfsOrder;
    queue<int> pending;

    if (n == 0) return bfsOrder;

    pending.push(0);
    visited[0] = true;

    while (!pending.empty()) {
        int current = pending.front();
        pending.pop();

        bfsOrder.push_back(current);

        for (int neighbour : adj[current]) {
            if (!visited[neighbour]) {
                visited[neighbour] = true;
                pending.push(neighbour);
            }
        }
    }

    return bfsOrder;
}
```

### Why mark visited while pushing?

Suppose two different nodes have the same neighbour.

If we mark visited only when popping, that neighbour might be inserted into the queue multiple times.

Marking visited immediately when pushing prevents duplicate insertions.

## 3. Iterative DFS – Two Implementation Approaches

### Approach 1: Mark visited while pushing

```c++
vector<int> dfs(vector<vector<int>>& adj) {
    int n = adj.size();

    vector<bool> visited(n, false);
    vector<int> dfsOrder;

    if (n == 0) return dfsOrder;

    stack<int> pending;
    pending.push(0);
    visited[0] = true;

    while (!pending.empty()) {
        int current = pending.top();
        pending.pop();

        dfsOrder.push_back(current);

        for (int i = adj[current].size() - 1; i >= 0; i--) {
            int neighbour = adj[current][i];

            if (!visited[neighbour]) {
                visited[neighbour] = true;
                pending.push(neighbour);
            }
        }
    }

    return dfsOrder;
}
```

**Limitation:**

==🟠This is a valid iterative DFS, but it may not reproduce recursive DFS order.==

Why?

When a node has multiple unvisited neighbours, we mark all of them visited while pushing them onto the stack.

This can prevent the first processed neighbour from exploring another neighbour that was already marked visited.

### Approach 2: Mark visited while popping (GFG recursive-order matching) 

```c++
vector<int> dfs(vector<vector<int>>& adj) {
    int n = adj.size();

    vector<bool> visited(n, false);
    vector<int> dfsOrder;

    if (n == 0) return dfsOrder;

    stack<int> pending;
    pending.push(0);

    while (!pending.empty()) {
        int current = pending.top();
        pending.pop();

        // Skip if already processed
        if (visited[current]) continue;

        // Mark visited when processing
        visited[current] = true;

        dfsOrder.push_back(current);

        // Push neighbours in reverse order
        for (int i = adj[current].size() - 1; i >= 0; i--) {
            int neighbour = adj[current][i];

            if (!visited[neighbour]) {
                pending.push(neighbour);
            }
        }
    }

    return dfsOrder;
}
```

**Why this approach?**

1. ==🟡We push neighbours in reverse order because stack follows LIFO.==
    
2. ==🟡We mark a node visited when popping and processing it.==
    
3. Multiple copies of a node may enter the stack.
    
4. `if (visited[current]) continue;` skips duplicate entries.
    
5. This approach reproduces recursive DFS order for standard adjacency-list traversal.
    

## 4. Why reverse loop in DFS?

Suppose the adjacency list of node 0 is:

```
adj[0] = {1, 2, 3};
```

A stack follows LIFO (Last In, First Out).

**Forward pushing:**

```
for (int neighbour : adj[0]) {
    pending.push(neighbour);
}
```

Push order: `1 → 2 → 3`

Pop order: `3 → 2 → 1`

**Reverse pushing:**

```
for (int i = adj[0].size() - 1; i >= 0; i--) {
    pending.push(adj[0][i]);
}
```

Push order: `3 → 2 → 1`

Pop order: `1 → 2 → 3`

Reverse pushing helps match the neighbour processing order of recursive DFS.

## 5. Final comparison – Important for revision

| Operation                  | BFS                 | Iterative DFS (GFG approach)       |
| -------------------------- | ------------------- | ---------------------------------- |
| Data structure             | Queue               | Stack                              |
| Insert                     | `push()`            | `push()`                           |
| Remove                     | `front()` + `pop()` | `top()` + `pop()`                  |
| Push starting node         | Before loop         | Before loop                        |
| Mark starting node visited | Before loop         | When popped                        |
| Mark neighbours visited    | When pushing        | When processing after popping      |
| Duplicate protection       | Mark on insertion   | `if (visited[current]) continue;`  |
| Neighbour loop             | Forward             | Reverse                            |
| Output insertion           | After popping       | After popping and checking visited |

## 6. Important distinction: Recursive DFS

In recursive DFS, marking happens immediately when entering the function:

```
void dfs(int node, vector<bool>& visited,
         vector<vector<int>>& adj,
         vector<int>& dfsOrder) {

    visited[node] = true;
    dfsOrder.push_back(node);

    for (int neighbour : adj[node]) {
        if (!visited[neighbour]) {
            dfs(neighbour, visited, adj, dfsOrder);
        }
    }
}
```

This is equivalent to processing one neighbour completely before moving to the next neighbour.

The iterative DFS with delayed marking and duplicate skipping simulates this traversal order.

## 7. Quick memory rules

- **BFS:** Queue + mark visited on pushing + usually forward loop.
    
- **Recursive DFS:** Call stack + mark visited on entering the function + usually forward loop.
    
- **Iterative DFS (GFG order):** Explicit stack + mark visited on popping + skip duplicates + reverse loop.
    

**Golden rule:** The visited-marking strategy and neighbour insertion order together determine the traversal order. Reverse iteration is not mandatory for every DFS; it is used when we want to match recursive DFS order with a stack.