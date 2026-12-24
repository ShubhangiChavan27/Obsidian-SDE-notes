---

## tags: [graphs, dsa, theory] section: "11. Graphs"

# Graph - Introduction and Terminology

Related notes: [[Adjacency List in C++]]

---
## 1. What is a Graph?

A graph is a way to show **connections between pairs of objects**.

- The objects are called **vertices** (or nodes).
- The connections are called **edges**.

A graph can represent many real networks:

- Roads between cities
- Airline flights from city to city
- How computers are connected on the Internet
- Friends and followers on social media

> Formal form: G = (V, E), where V is the set of vertices and E is the set of edges.

---

## 2. Why was the Graph introduced?

Many real problems are about **relations**, and a simple list or array cannot show them well. A graph models these relations, so we can use standard graph algorithms to solve them.

|Use|Example|
|---|---|
|Finding communities|Friend suggestions on social media, spread of an infection through contacts|
|Ranking|Ordering web links in a search engine|
|Shortest path|GPS and Google Maps finding the shortest way home|
|Chemistry|Study of atoms and molecules|
|Biology|DNA sequencing|
|Security|Computer network security|

---

## 3. Terminology

### 3.1 Basic terms

|Term|Meaning|
|---|---|
|Vertex (node)|A basic unit of a graph|
|Edge|A connection between two vertices. The two vertices are its **endpoints**|
|Adjacent vertices|Two vertices that are endpoints of the same edge|
|Outgoing edge|A directed edge that starts at the vertex|
|Incoming edge|A directed edge that ends at the vertex|
|Degree|Total number of edges connected to a vertex|
|Out-degree|Number of outgoing edges (directed graph)|
|In-degree|Number of incoming edges (directed graph)|
|Source vertex|A vertex with in-degree 0|
|Sink vertex|A vertex with out-degree 0|
|Isolated vertex|A vertex with degree 0 (no edge is connected to it)|

### 3.2 Paths and cycles

|Term|Meaning|
|---|---|
|Path|A sequence of vertices and edges, where each edge connects the next vertex|
|Simple path|A path in which all vertices are different|
|Cycle|A path that starts and ends at the same vertex|
|Acyclic graph|A graph with no cycles|
|DAG|Directed Acyclic Graph: a directed graph with no directed cycle|

### 3.3 Connectivity

|Term|Meaning|
|---|---|
|Connected graph (undirected)|There is a path between every pair of vertices|
|Strongly connected (directed)|For every pair u, v there is a directed path from u to v **and** from v to u|
|Weakly connected (directed)|If we change all directed edges to undirected edges, the graph becomes connected|
|Connected component|The largest connected part (subgraph) of a graph that is not fully connected|
|Bridge|An edge that, if removed, disconnects the graph|

### 3.4 Trees and forests

|Term|Meaning|
|---|---|
|Tree|A connected graph with no cycles|
|Forest|A graph with no cycles (it can have many separate trees)|
|Spanning tree|A subgraph of an undirected graph that is a tree and contains **all** the vertices|

Useful facts:

- A tree with N vertices has exactly **N - 1** edges.
- If we remove any edge from a tree, it becomes a forest (two separate trees).
- Every tree is a connected acyclic graph, so it is also a special kind of acyclic graph.

---

## 4. Types of Graph

### 4.1 Undirected graph

- Edges have **no direction**.
- Edge A - B is the same as edge B - A.
- Example: friendship on Facebook.

### 4.2 Directed graph (DiGraph)

- Edges have a **direction**.
- Edge A -> B means we can go only from A to B.
- Example: following someone on Twitter.

### 4.3 Weighted graph

- Each edge has a **weight** (a number), such as cost, distance or quantity.
- A weighted graph can be directed or undirected.
- Example: roads with distance between cities.

### 4.4 Cyclic and acyclic graph

- A **cycle** is a trail where only the first and last vertices are the same.
- A graph with no cycles is **acyclic**.
- A directed graph with no directed cycles is a **DAG**.
- A connected graph with no cycles is a **tree**.

---

## 5. Representation of Graph

### 5.1 Adjacency Matrix

For a simple unweighted graph with vertex set V, the adjacency matrix A is a square matrix of size |V| x |V|.

- `A[i][j] = 1` when there is an edge from vertex i to vertex j
- `A[i][j] = 0` when there is no edge

Rules:

- Each **row** is a source vertex. Each **column** is a destination vertex.
- The diagonal is all 0, because a simple graph has no loops (no edge from a vertex to itself).
- For an **undirected** graph, the matrix is **symmetric**.
- For a **weighted** graph, `A[i][j]` stores the edge weight.

### 5.2 Example: undirected graph

Vertices: 0, 1, 2, 3 Edges: 0-1, 0-2, 1-2, 2-3

```
     0  1  2  3
0 [  0  1  1  0 ]
1 [  1  0  1  0 ]
2 [  1  1  0  1 ]
3 [  0  0  1  0 ]
```

Check:

- The matrix is symmetric.
- Degree of each vertex = sum of its row: 0 -> 2, 1 -> 2, 2 -> 3, 3 -> 1.
- Sum of all degrees = 8 = 2 x (number of edges = 4).

### 5.3 Example: directed graph

Edges: 0->1, 0->2, 1->2, 2->3

```
     0  1  2  3
0 [  0  1  1  0 ]
1 [  0  0  1  0 ]
2 [  0  0  0  1 ]
3 [  0  0  0  0 ]
```

Check:

- Out-degree = sum of the row: 0 -> 2, 1 -> 1, 2 -> 1, 3 -> 0.
- In-degree = sum of the column: 0 -> 0, 1 -> 1, 2 -> 2, 3 -> 1.
- Vertex 0 is a **source** (in-degree 0). Vertex 3 is a **sink** (out-degree 0).

### 5.4 Weighted example

If edge 0-1 has weight 5, then `A[0][1] = 5`. A value of 0 (or a very large number, depending on the problem) shows that there is no edge.

### 5.5 Adjacency matrix in C++

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    int vertexCount = 4;

    // Matrix of size vertexCount x vertexCount, filled with 0
    vector<vector<int>> adjacencyMatrix(vertexCount, vector<int>(vertexCount, 0));

    // Edges of the undirected graph
    vector<pair<int, int>> edges = {{0, 1}, {0, 2}, {1, 2}, {2, 3}};

    for (auto edge : edges) {
        int u = edge.first;
        int v = edge.second;
        adjacencyMatrix[u][v] = 1;
        adjacencyMatrix[v][u] = 1;   // remove this line for a directed graph
    }

    for (int i = 0; i < vertexCount; i++) {
        for (int j = 0; j < vertexCount; j++) {
            cout << adjacencyMatrix[i][j] << " ";
        }
        cout << endl;
    }
    return 0;
}
```

### 5.6 Cost of an adjacency matrix

|Item|Cost|
|---|---|
|Space|O(V x V)|
|Check if edge u-v exists|O(1)|
|Visit all neighbours of a vertex|O(V)|

Good for **dense** graphs (many edges). For graphs with few edges, an adjacency list uses less space. See [[Adjacency List in C++]].

---

## 6. Quick Summary

- A graph = vertices + edges.
- Types: undirected, directed, weighted.
- Tree = connected + no cycles. Forest = no cycles. DAG = directed + no directed cycles.
- Strongly connected needs paths in both directions. Weakly connected ignores direction.
- Adjacency matrix: `A[i][j] = 1` if there is an edge from i to j. It is symmetric for undirected graphs.