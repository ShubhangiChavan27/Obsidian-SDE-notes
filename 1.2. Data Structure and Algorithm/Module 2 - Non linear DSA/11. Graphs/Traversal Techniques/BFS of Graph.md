Given a connected undirected graph containing V vertices, represented by a 2-d adjacency list **adj[][]**, where each adj[i] represents the list of vertices connected to vertex i.

Perform a Breadth First Search (BFS) traversal starting from vertex 0, visiting vertices from left to right according to the given adjacency list, and return a list containing the BFS traversal of the graph.  
  
**Note**: Do traverse in the same order as they are in the given adjacency list.

**Examples:**

**Input:** `adj[][] = [[2, 3, 1], [0], [0, 4], [0], [2]]`  
![](https://media.geeksforgeeks.org/img-practice/prod/addEditProblem/700217/Web/Other/blobid0_1728648582.jpg)  
```
**Output:** [0, 2, 3, 1, 4]  
```
**Explanation:** Starting from 0, the BFS traversal will follow these steps:   
Visit 0 → Output: 0   
Visit 2 (first neighbor of 0) → Output: 0, 2   
Visit 3 (next neighbor of 0) → Output: 0, 2, 3   
Visit 1 (next neighbor of 0) → Output: 0, 2, 3, 1  
Visit 4 (neighbor of 2) → Final Output: 0, 2, 3, 1, 4

```
**Input:** adj[][] = [[1, 2], [0, 2], [0, 1, 3, 4], [2], [2]]  
```
![](https://media.geeksforgeeks.org/img-practice/prod/addEditProblem/700217/Web/Other/blobid1_1728648604.jpg)  
```
**Output:** [0, 1, 2, 3, 4]  
```
**Explanation:** Starting from 0, the BFS traversal proceeds as follows:   
Visit 0 → Output: 0   
Visit 1 (the first neighbor of 0) → Output: 0, 1   
Visit 2 (the next neighbor of 0) → Output: 0, 1, 2   
Visit 3 (the first neighbor of 2 that hasn't been visited yet) → Output: 0, 1, 2, 3   
Visit 4 (the next neighbor of 2) → Final Output: 0, 1, 2, 3, 4

## Logic explanation

BFS visits vertices level by level. First we visit the start vertex, then all its neighbors, then the neighbors of those neighbors, and so on. A **queue** gives this order, because the first vertex added is the first one processed.

- Make a `visited` array so that no vertex is added to the queue twice.
- Put vertex 0 in the queue and mark it visited.
- While the queue is not empty:
    - Take the front vertex out of the queue and add it to the answer.
    - Go through its neighbors in the same order as the adjacency list. If a neighbor is not visited, mark it visited and push it into the queue.
- We mark a vertex visited when we **push** it, not when we pop it. This stops the same vertex from being pushed more than once.

**Complexity:** Time O(V + E), because each vertex and each edge is handled once. Space O(V) for the queue, the visited array, and the answer.

**BFS = Queue + Visited + Traversal**

1. Initialize – answer, visited, queue.
    
2. Start – push starting node and mark visited.
    
3. Process – pop from queue and add to answer.
    
4. Explore – visit unvisited neighbours, mark and push.
    
5. Return – return the traversal.

| Data structure               | Purpose                                   |
| ---------------------------- | ----------------------------------------- |
| `vector<int> traversalOrder` | Stores the BFS result                     |
| `vector<bool> visited`       | Prevents visiting a vertex more than once |
| `queue<int> waiting`         | Stores vertices waiting to be processed   |

==🟡**The queue is the heart of BFS. It follows FIFO – First In, First Out.**==

**INITIALISE**   Size → Answer → Visited → Queue
**Start BFS from vertex 0** → PUSH 1st + MARK 1st
**WHILE QUEUE NOT EMPTY:**  
FRONT → POP → ANSWER  
**NEIGHBOURS:**  
CHECK → MARK → PUSH  
**RETURN ANSWER**
## Code

```cpp
class Solution {
public:
    vector<int> bfs(vector<vector<int>>& adj) {
        int vertexCount = adj.size();

        // Stores the final BFS order
        vector<int> traversalOrder;

        // visited[v] = true if vertex v is already added to the queue
        vector<bool> visited(vertexCount, false);

        // Queue holds vertices that are waiting to be processed
        queue<int> waiting;

        // Start from vertex 0
        waiting.push(0);
        visited[0] = true;

        while (!waiting.empty()) {
            // Take the vertex at the front of the queue
            int current = waiting.front();
            waiting.pop();

            // Add it to the answer
            traversalOrder.push_back(current);

            // Visit neighbors in the given adjacency list order
            for (int neighbor : adj[current]) {
                if (!visited[neighbor]) {
                    // Mark now, so it is never pushed twice
                    visited[neighbor] = true;
                    waiting.push(neighbor);
                }
            }
        }

        return traversalOrder;
    }
};
```

## Dry run

Input: `adj = [[2, 3, 1], [0], [0, 4], [0], [2]]`

Start: `queue = [0]`, `visited = {0}`, `traversalOrder = []`

**Step 1: pop 0**

- Add 0 to the answer: `[0]`
- Neighbors are 2, 3, 1. None is visited, so mark and push all three.
- `queue = [2, 3, 1]`

**Step 2: pop 2**

- Answer: `[0, 2]`
- Neighbors are 0 (already visited, skip) and 4 (new, push).
- `queue = [3, 1, 4]`

**Step 3: pop 3**

- Answer: `[0, 2, 3]`
- Neighbor 0 is already visited, skip.
- `queue = [1, 4]`

**Step 4: pop 1**

- Answer: `[0, 2, 3, 1]`
- Neighbor 0 is already visited, skip.
- `queue = [4]`

**Step 5: pop 4**

- Answer: `[0, 2, 3, 1, 4]`
- Neighbor 2 is already visited, skip.
- `queue = []`

The queue is empty, so we stop.

**Result:** `[0, 2, 3, 1, 4]`, which matches the expected output.

# BFS – Quick Revision Quiz

## 1. Which data structure does BFS use?

- A) Stack
    
- B) Queue
    
- C) Heap  
    **Answer:** B) Queue  
    **Why?** BFS processes vertices in FIFO (First In, First Out) order, allowing level-by-level traversal.
    

## 2. What do we do immediately after pushing the starting vertex into the queue?

- A) Pop it
    
- B) Mark it visited
    
- C) Add it to traversalOrder  
    **Answer:** B) Mark it visited  
    **Why?** Marking it immediately prevents it from being added to the queue again.
    

## 3. Which statement retrieves the front vertex?

- A) `waiting.back()`
    
- B) `waiting.front()`
    
- C) `waiting.top()`  
    **Answer:** B) `waiting.front()`  
    **Why?** A queue provides access to its front element using `front()`. `top()` belongs to a stack/priority queue.
    

## 4. When do we add `current` to `traversalOrder`?

- A) Before popping
    
- B) After popping
    
- C) When marking visited  
    **Answer:** B) After popping  
    **Why?** We first retrieve the front element, pop it, and then add it to the traversal result.
    

## 5. When should a neighbour be marked visited?

- A) When pushed into the queue
    
- B) When popped from the queue
    
- C) After the while loop  
    **Answer:** A) When pushed into the queue  
    **Why?** ==🟡Marking at enqueue time prevents the same vertex from being pushed multiple times by different neighbours.==
    

## 6. What is the condition for exploring a neighbour?

- A) `visited[neighbor]`
    
- B) `!visited[neighbor]`
    
- C) `neighbor == 0`  
    **Answer:** B) `!visited[neighbor]`  
    **Why?** BFS explores a neighbour only if it hasn't been visited yet.
    

---

## Memory Shortcut

- **Queue** → FIFO
    
- **Start** → Push + Mark
    
- **Process** → Front + Pop + Answer
    
- **Explore** → Check + Mark + Push
    
- **Finish** → Return answer