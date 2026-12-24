Given a connected undirected graph containing **V** vertices represented by a 2-d adjacency list **adj[][]**, where each adj[i] represents the list of vertices connected to vertex i. Perform a Depth First Search (DFS) traversal starting from vertex 0, visiting vertices from left to right as per the given adjacency list, and return a list containing the DFS traversal of the graph.  
  
**Note**: Do traverse in the same order as they are in the given adjacency list.

**Examples:**

```
**Input:** adj[][] = [[2, 3, 1], [0], [0, 4], [0], [2]]  
```
![](https://media.geeksforgeeks.org/img-practice/prod/addEditProblem/700203/Web/Other/blobid0_1728647807.jpg)  
`**Output:** [0, 2, 4, 3, 1]`  
**Explanation**: Starting from 0, the DFS traversal proceeds as follows:  
Visit 0 → Output: 0   
Visit 2 (the first neighbor of 0) → Output: 0, 2   
Visit 4 (the first neighbor of 2) → Output: 0, 2, 4   
Backtrack to 2, then backtrack to 0, and visit 3 → Output: 0, 2, 4, 3   
Finally, backtrack to 0 and visit 1 → Final Output: 0, 2, 4, 3, 1

`**Input:** adj[][] = [[1, 2], [0, 2], [0, 1, 3, 4], [2], [2]]`
![](https://media.geeksforgeeks.org/img-practice/prod/addEditProblem/700203/Web/Other/blobid1_1728648013.jpg)  
`**Output:** [0, 1, 2, 3, 4]`
**Explanation**: Starting from 0, the DFS traversal proceeds as follows:   
Visit 0 → Output: 0   
Visit 1 (the first neighbor of 0) → Output: 0, 1   
Visit 2 (the first neighbor of 1) → Output: 0, 1, 2   
Visit 3 (the first neighbor of 2) → Output: 0, 1, 2, 3   
Backtrack to 2 and visit 4 → Final Output: 0, 1, 2, 3, 4
## Logic explanation

DFS goes as deep as possible along one path before it comes back. From the current vertex, we pick the first unvisited neighbor and go into it. When a vertex has no unvisited neighbors left, we go back (backtrack) to the vertex before it and try its next neighbor.

- Make a `visited` array so that no vertex is processed twice.
- Write a helper function `explore(vertex)`:
    - Mark the vertex visited and add it to the answer.
    - Go through its neighbors in the same order as the adjacency list.
    - If a neighbor is not visited, call `explore` on it.
- Start by calling `explore(0)`.
- The function call stack does the work of remembering where to come back to.
- ==🟡Unlike BFS, we mark a vertex visited when we **enter** it, because the recursion goes into it at once.==

**Complexity:** Time O(V + E), because each vertex and each edge is handled once. Space O(V) for the visited array, the answer, and the recursion stack (in the worst case, a long chain of vertices).

## Code

```cpp
class Solution {
public:
    // Visits 'vertex' and then goes deeper into its unvisited neighbors
    void explore(int vertex, vector<vector<int>>& adj,
                 vector<bool>& visited, vector<int>& traversalOrder) {
        // Mark as visited and add to the answer
        visited[vertex] = true;
        traversalOrder.push_back(vertex);

        // Go through neighbors in the given adjacency list order
        for (int neighbor : adj[vertex]) {
            if (!visited[neighbor]) {
                // Go deeper before trying the next neighbor
                explore(neighbor, adj, visited, traversalOrder);
            }
        }
    }

    vector<int> dfs(vector<vector<int>>& adj) {
        int vertexCount = adj.size();

        // Stores the final DFS order
        vector<int> traversalOrder;

        // visited[v] = true if vertex v is already processed
        vector<bool> visited(vertexCount, false);

        // Start from vertex 0
        explore(0, adj, visited, traversalOrder);

        return traversalOrder;
    }
};
```

## Dry run

Input: `adj = [[2, 3, 1], [0], [0, 4], [0], [2]]`

Start: `visited = {}`, `traversalOrder = []`

**explore(0)**

- Mark 0 visited. Answer: `[0]`
- Neighbors of 0 are 2, 3, 1. First is 2, not visited, so go into it.

**explore(2)**

- Mark 2 visited. Answer: `[0, 2]`
- Neighbors of 2 are 0 and 4. Vertex 0 is visited, skip. Vertex 4 is new, so go into it.

**explore(4)**

- Mark 4 visited. Answer: `[0, 2, 4]`
- Neighbor of 4 is 2, already visited, skip.
- No more neighbors, so return to `explore(2)`.

**Back in explore(2)**

- No more neighbors left, so return to `explore(0)`.

**Back in explore(0)**

- Next neighbor is 3, not visited, so go into it.

**explore(3)**

- Mark 3 visited. Answer: `[0, 2, 4, 3]`
- Neighbor 0 is visited, skip. Return to `explore(0)`.

**Back in explore(0)**

- Next neighbor is 1, not visited, so go into it.

**explore(1)**

- Mark 1 visited. Answer: `[0, 2, 4, 3, 1]`
- Neighbor 0 is visited, skip. Return to `explore(0)`.

**Back in explore(0)**

- No more neighbors, so the function ends.

**Result:** `[0, 2, 4, 3, 1]`, which matches the expected output.

# Iterative DFS (Depth First Search)
## Logic Explanation

- Recursion uses the call stack. In the iterative version, we use our own `stack`.
- Take a vertex from the top of the stack. If it was already visited, skip it.
- Otherwise, mark it as visited and add it to the answer.
- Push all its neighbors onto the stack, **in reverse order**. A stack gives the last pushed item first, so the first neighbor is processed first, exactly like the recursive code.
- A vertex can be pushed more than once, so we check `visited` when we take it out of the stack.

| **Block 1 — Setup**                      | **Size → Answer → Empty check → Visited → Stack**                                                                                 |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Block 2 — Start DFS from vertex 0**    | **DFS needs a starting point.**                                                                                                   |
| **Block 3 — The main loop**              | **Check → Take → Remove**                                                                                                         |
| **Block 4 — Avoid duplicate processing** | **Skip → Mark → Record.**                                                                                                         |
| **Block 5 — Push neighbors**             | **Reverse → Fetch → Check → Push** The stack reverses the order, so we reverse the push order to preserve the intended traversal. |
| **Block 6 — Return**                     | Return the DFS traversal.                                                                                                         |

## Code (C++)

```cpp
#include <vector>
#include <stack>
using namespace std;

vector<int> dfs(vector<vector<int>>& adj) {
    int vertexCount = adj.size();

    // Stores the final DFS order
    vector<int> traversalOrder;

    if (vertexCount == 0) return traversalOrder;

    // visited[v] = true if vertex v is already processed
    vector<bool> visited(vertexCount, false);

    // Our own stack, used instead of recursion
    stack<int> pendingVertices;

    // Start from vertex 0
    pendingVertices.push(0);

    while (!pendingVertices.empty()) {
        // Take the vertex from the top of the stack
        int vertex = pendingVertices.top();
        pendingVertices.pop();

        // It may have been pushed earlier and visited since then
        if (visited[vertex]) continue;

        // Mark as visited and add to the answer
        visited[vertex] = true;
        traversalOrder.push_back(vertex);

        // Push neighbors in reverse order,
        // so the first neighbor is taken out first
        for (int i = adj[vertex].size() - 1; i >= 0; i--) {
            int neighbor = adj[vertex][i];
            if (!visited[neighbor]) {
                pendingVertices.push(neighbor);
            }
        }
    }

    return traversalOrder;
}
```

## Complexity

- Time: O(V + E), because each vertex is processed once and each edge is looked at a constant number of times.
- Space: O(V + E) in the worst case, because the stack can hold repeated vertices.

## Dry Run

Sample input:

```
adj[0] = {1, 2}
adj[1] = {0, 3}
adj[2] = {0, 3}
adj[3] = {1, 2}
```

(The top of the stack is on the right.)

|Step|Pop|Visited before?|traversalOrder|Stack after pushing|
|---|---|---|---|---|
|Start|-|-|[]|[0]|
|1|0|No|[0]|[2, 1]|
|2|1|No|[0, 1]|[2, 3]|
|3|3|No|[0, 1, 3]|[2, 2]|
|4|2|No|[0, 1, 3, 2]|[2]|
|5|2|Yes, skip|[0, 1, 3, 2]|[]|

In steps 2, 3 and 4, neighbors that were already visited (0, 1, 0 and 3) are not pushed, so they do not appear in the stack column.

The stack is now empty, so the loop ends.

**Result:** `[0, 1, 3, 2]`

This matches the recursive version: 0 → 1 → 3 → 2.

## Note

The code starts only from vertex 0, like your recursive code. If the graph can have disconnected parts, put the loop inside `for (int start = 0; start < vertexCount; start++)` and run it only when `visited[start]` is false.