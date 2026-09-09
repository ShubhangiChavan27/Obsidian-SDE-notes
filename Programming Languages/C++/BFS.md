# BFS (Breadth First Search)

### Core Idea

BFS visits a graph level by level. It goes to all the ==immediate neighbors of a node first==, before moving further away. There is no backtracking or hierarchy to maintain, so we do not need recursion or a stack. A **queue** is enough.

### Tools Needed

- **Queue** — decides the order in which nodes are visited (==First In, First Out==)
- **Visited array/set** — makes sure we do not visit or print the same node twice

### Steps

1. Push the starting node into the queue, mark it visited.
2. While the queue is not empty:
    - Remove (pop) the front node from the queue.
    - Print it (this is when we process the node).
    - Look at all its neighbors. For each neighbor that is **not visited**:
        - Mark it visited.
        - Push it into the queue.
3. Repeat until the queue becomes empty.

### Important Point on "Visited"

Mark a node as visited **the moment you push it into the queue**, not when you pop it. If you mark it visited only after popping, the same node can get pushed into the queue multiple times by different neighbors before it is processed — this wastes time and can cause duplicate processing.

### Pseudocode

```
BFS(start):
    queue = empty queue
    visited = array of false, size = number of nodes

    queue.push(start)
    visited[start] = true

    while queue is not empty:
        node = queue.pop_front()
        print(node)

        for each neighbor of node:
            if not visited[neighbor]:
                visited[neighbor] = true
                queue.push(neighbor)
```

### C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

void bfs(int start, vector<vector<int>> &adj, int n) {
    vector<bool> visited(n, false);
    queue<int> q;

    q.push(start);
    visited[start] = true;

    while (!q.empty()) {
        int node = q.front();
        q.pop();
        cout << node << " ";

        for (int neighbor : adj[node]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                q.push(neighbor);
            }
        }
    }
}
```

### Time and Space Complexity

- Time: O(V + E) — every node (V) and every edge (E) is looked at once
- Space: O(V) — for the queue and the visited array

### BFS vs DFS (quick note)

- BFS uses a **queue**, explores level by level, no backtracking needed
- DFS uses a **stack** (or recursion), goes deep into one path before backtracking

### Related

- [[Errors]] — link here if any push_back / vector-of-vectors adjacency list errors come up while implementing BFS