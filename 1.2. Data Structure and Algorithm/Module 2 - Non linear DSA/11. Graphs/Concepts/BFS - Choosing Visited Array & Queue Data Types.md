## 1. How to decide the visited array dimension?

Ask yourself: **How do I identify a node/location?**

|Traversal|Node identification|Visited array|
|---|---|---|
|Graph (Adjacency List)|Single vertex number|1D|
|Grid (Matrix)|Row and column|2D|

### 1D Visited – Graph BFS

Use when each node is identified by a single vertex number.

```
vector<bool> visited(n, false);
```

Examples:

- BFS on adjacency list
    
- DFS on adjacency list
    
- Number of Provinces
    

### 2D Visited – Grid BFS

Use when each cell is identified using two coordinates: row and column.

```
vector<vector<bool>> visited(
    rows, vector<bool>(cols, false)
);
```

Examples:

- Number of Islands
    
- Rotten Oranges
    
- Flood Fill
    
- Surrounded Regions
    

## 2. How to decide the queue data type?

The queue should store the information required to identify and process one node.

|Traversal|Queue declaration|Information stored|
|---|---|---|
|Graph BFS|`queue<int>`|Vertex number|
|Grid BFS|`queue<pair<int,int>>`|Row and column|

### Graph BFS – queue<int>

```
queue<int> pending;
pending.push(0);
int current = pending.front();
pending.pop();
for (int neighbour : adj[current]) {
    // Process neighbour
}

```

Here, the ==🟡vertex number alone is sufficient to identify a node.==

### Grid BFS – queue<pair<int,int>>

```
queue<pair<int,int>> pending;

pending.push({0, 0});

auto [row, col] = pending.front();
pending.pop();
```

Here, ==🟡both row and column are required to identify a ce==ll.

### Important exception: Graph BFS can also use pair

Sometimes we need to store additional information along with the node.

For example, shortest distance from a source:

```
queue<pair<int,int>> pending;

// {node, distance}
pending.push({0, 0});
```

Here:

- `first` = node
    
- `second` = distance
    

Similarly, grid BFS can store additional information such as the number of steps.

**Remember:** The queue data type depends on the information we need to carry, not simply whether BFS is performed on a graph or grid.

## 3. Example: BFS on Adjacency List

```
**Input:**
adj = {
    {2, 3, 1},
    {0},
    {0, 4},
    {0},
    {2}
};
```

There are 5 vertices: `0, 1, 2, 3, 4`.

Each vertex is identified by a single number. Therefore:

- Visited array: 1D
    
- Queue: `queue<int>`
    

### BFS Code

```
vector<int> bfs(vector<vector<int>>& adj) {
    int n = adj.size();

    vector<bool> visited(n, false);
    vector<int> bfsOrder;
    queue<int> pending;

    // Start BFS from vertex 0
    pending.push(0);
    visited[0] = true;

    while (!pending.empty()) {
        int current = pending.front();
        pending.pop();

        bfsOrder.push_back(current);

        // Explore all neighbours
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

**BFS Traversal:**

```
0 → 2 → 3 → 1 → 4
```

## 4. Important BFS observations

1. `adj.size()` gives the number of vertices.
    
2. `adj[current]` gives all neighbours of the current vertex.
    
3. Mark a neighbour visited when pushing it into the queue, not when removing it.
    
4. In ordinary graph BFS, a queue of node numbers is sufficient.
    
5. ==🟡`levelSize` and an inner `for` loop are unnecessary unless level-wise traversal or distance by levels is required.==
    

## 5. Quick revision – Golden Rules

|Question|Graph BFS|Grid BFS|
|---|---|---|
|How to identify a node?|Vertex number|Row + Column|
|Visited array|1D|2D|
|Normal queue|`queue<int>`|`queue<pair<int,int>>`|
|Access neighbours|`adj[node]`|Direction arrays|

**Golden rule:**

- `visited` depends on how a node/location is represented.
    
- `queue` depends on what information we need to carry while processing that node.
    
- Additional information like distance or steps can require a `pair` or a larger structure even in graph BFS.