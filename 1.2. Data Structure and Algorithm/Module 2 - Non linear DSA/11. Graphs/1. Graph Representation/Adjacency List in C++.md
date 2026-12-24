## Problem

Store a graph using an adjacency list. For each node, keep a list of the nodes connected to it.

## Graph Used in This Note

5 nodes (0 to 4) and 6 undirected edges: `(0,1) (0,2) (1,3) (2,3) (3,4) (1,4)`

```mermaid
graph LR
    0((0)) --- 1((1))
    0 --- 2((2))
    1 --- 3((3))
    2 --- 3
    3 --- 4((4))
    1 --- 4
```

## How the Adjacency List Looks in Memory

|Node|Neighbours|
|---|---|
|0|1, 2|
|1|0, 3, 4|
|2|0, 3|
|3|1, 2, 4|
|4|3, 1|

## Logic

1. Make a `vector<vector<int>>` with one inner list for each node.
2. For each edge `(from, to)`, add `to` into the list of `from`.
3. If the graph is **undirected**, also add `from` into the list of `to`.
4. For a **directed** graph, skip step 3.

An adjacency list uses O(V + E) memory. An adjacency matrix uses O(V^2) memory, so the list is better for sparse graphs.

## Code

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    int numberOfNodes = 5;

    // Each index is a node; the inner vector holds its neighbours
    vector<vector<int>> adjacencyList(numberOfNodes);

    // Each pair is one edge: (from, to)
    vector<pair<int, int>> edgeList = {
        {0, 1}, {0, 2}, {1, 3}, {2, 3}, {3, 4}, {1, 4}
    };

    for (const auto& edge : edgeList) {
        int fromNode = edge.first;
        int toNode = edge.second;

        adjacencyList[fromNode].push_back(toNode);
        adjacencyList[toNode].push_back(fromNode); // remove this line for a directed graph
    }

    // Print the adjacency list
    for (int node = 0; node < numberOfNodes; node++) {
        cout << node << " -> ";
        for (int neighbour : adjacencyList[node]) {
            cout << neighbour << " ";
        }
        cout << "\n";
    }

    return 0;
}
```

### Weighted Graph Version

Store a pair `(neighbour, weight)` instead of only the neighbour.

```cpp
vector<vector<pair<int, int>>> weightedList(numberOfNodes);

// Edge from 0 to 1 with weight 7 (undirected)
weightedList[0].push_back({1, 7});
weightedList[1].push_back({0, 7});
```

The graph has 5 nodes and 6 edges. These are two different counts.

- **Nodes:** 0, 1, 2, 3, 4. That is 5 nodes, so `numberOfNodes = 5`.
- **Edges:** (0,1), (0,2), (1,3), (2,3), (3,4), (1,4). That is 6 edges, so the `edgeList` has 6 pairs.

The number 6 comes from the edges, not the nodes. The vector size depends on the number of nodes only.

Many DSA problems use nodes numbered **1 to n** instead of 0 to n-1. In that case, node 5 needs index 5, so you make the vector one larger:

```cpp
int numberOfNodes = 5;

// Nodes are 1 to 5, so index 0 is unused
vector<vector<int>> adjacencyList(numberOfNodes + 1);
```

In this note the nodes start from 0, so size 5 is correct. Index 4 is the last valid index.
## Dry Run

Sample input: 5 nodes, edges `(0,1) (0,2) (1,3) (2,3) (3,4) (1,4)`.

|Step|Edge|Change in adjacencyList|
|---|---|---|
|Start|none|all lists empty|
|1|(0,1)|0: [1], 1: [0]|
|2|(0,2)|0: [1,2], 2: [0]|
|3|(1,3)|1: [0,3], 3: [1]|
|4|(2,3)|2: [0,3], 3: [1,2]|
|5|(3,4)|3: [1,2,4], 4: [3]|
|6|(1,4)|1: [0,3,4], 4: [3,1]|

Final output:

```
0 -> 1 2
1 -> 0 3 4
2 -> 0 3
3 -> 1 2 4
4 -> 3 1
```

## Complexity

- **Time to build:** O(E)
- **Space:** O(V + E)
- **Check if an edge exists:** O(degree of node)
- **Visit all neighbours of a node:** O(degree of node)