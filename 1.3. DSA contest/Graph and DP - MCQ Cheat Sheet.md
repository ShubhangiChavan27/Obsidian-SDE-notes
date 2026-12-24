
How to use this note:

1. Read the facts of one topic (about 10 to 15 minutes).
2. Close the note and answer the practice questions.
3. Check the answer key at the end. Mark the wrong ones and read their facts again.

MCQs usually ask for: complexity, which algorithm to use, a small calculation, and a rule or condition. The facts below cover these four types.

---
## Part 1: Graphs

### Basic terms and counts

- A graph has V vertices and E edges. It can be directed or undirected, weighted or unweighted.
- Sum of all degrees in an undirected graph = 2E.
- Maximum edges in a simple undirected graph with n vertices: n(n - 1) / 2. In a simple directed graph: n(n - 1).
- A tree is a connected graph with no cycle. A tree with V vertices has V - 1 edges.
- A DAG is a directed acyclic graph (directed, no cycle).
- A graph is bipartite if you can colour it with 2 colours so that no edge joins the same colour. It is bipartite if and only if it has no odd-length cycle.
- A connected component is a group of vertices that can reach each other (undirected graph).
- A bridge is an edge whose removal increases the number of components. An articulation point is a vertex with the same effect.

### Representation

|Representation|Space|Check if edge (u, v) exists|Go through neighbours of u|
|---|---|---|---|
|Adjacency matrix|O(V squared)|O(1)|O(V)|
|Adjacency list|O(V + E)|O(degree of u)|O(degree of u)|

Use a list for sparse graphs (few edges). Use a matrix for dense graphs or when you need fast edge checks.

### BFS and DFS

- BFS uses a queue. DFS uses a stack (or recursion).
- Both take O(V + E) time with an adjacency list, and O(V) extra space.
- BFS finds the shortest path (fewest edges) in an unweighted graph.
- BFS goes level by level. DFS goes deep first.
- Multi-source BFS: put all starting cells in the queue at the start (Rotting Oranges, 01 Matrix).
- 0-1 BFS: when edge weights are only 0 or 1, use a deque (weight 0 goes to the front, weight 1 goes to the back).
- Grid problems (Number of Islands, Flood Fill): treat each cell as a vertex, with 4 neighbours. Time O(rows * columns).

### Cycle detection

- Undirected graph, DFS: a cycle exists if you reach a visited vertex that is not the parent of the current vertex.
- Undirected graph, DSU: if both ends of an edge already have the same leader, there is a cycle.
- Directed graph, DFS: you need a "currently in recursion stack" marker (or 3 colours: unvisited, visiting, done). A visited vertex alone does not mean a cycle.
- Directed graph, Kahn's algorithm: if the number of processed vertices is less than V, there is a cycle.

### Topological sort

- Possible only for a DAG. The order can be non-unique.
- Kahn's algorithm: compute the in-degree of each vertex, put all vertices with in-degree 0 in a queue, remove them one by one and reduce the in-degree of neighbours. Time O(V + E).
- DFS method: after finishing a vertex, push it on a stack. The stack from top to bottom is the topological order.
- Shortest path in a DAG: go in topological order and relax the edges. Time O(V + E). It works with negative weights too.

### Shortest path algorithms

|Algorithm|Solves|Negative edges?|Time|
|---|---|---|---|
|BFS|Single source, unweighted|not applicable|O(V + E)|
|Dijkstra (min-heap)|Single source, weighted|No|O((V + E) log V)|
|Dijkstra (matrix, no heap)|Single source|No|O(V squared)|
|Bellman-Ford|Single source|Yes, and detects negative cycle|O(V * E)|
|Floyd-Warshall|All pairs|Yes (no negative cycle)|O(V cubed), space O(V squared)|

- Dijkstra is greedy: it picks the unvisited vertex with the smallest distance. It fails with negative edges.
- Bellman-Ford relaxes all edges V - 1 times. If an edge can still be relaxed in round V, there is a negative cycle.
- Relaxation: if dist[u] + weight < dist[v], then update dist[v].

### Minimum spanning tree (MST)

- A spanning tree connects all V vertices with V - 1 edges. The MST has the smallest total weight.
- Kruskal: sort edges by weight, add an edge if it does not form a cycle (checked with DSU). Time O(E log E).
- Prim: start from one vertex, always add the cheapest edge that goes to a new vertex (min-heap). Time O(E log V).
- Both are greedy. If all edge weights are different, the MST is unique.

### DSU (Union-Find)

- Operations: find (leader of a set) and union (join two sets).
- With path compression and union by rank or size, each operation is almost O(1) (inverse Ackermann, written as alpha(n)).
- Uses: Kruskal, cycle detection in undirected graphs, counting components.

### Strongly connected components (SCC)

- In a directed graph, an SCC is a group where every vertex can reach every other vertex.
- Algorithms: Kosaraju (two DFS passes, one on the reversed graph) and Tarjan (one DFS). Both take O(V + E).

---

## Part 2: Dynamic Programming (DP)

### Basics

- DP applies when the problem has:
    1. Overlapping subproblems (the same subproblem is solved again and again).
    2. Optimal substructure (the best answer is built from the best answers of subproblems).
- Memoization (top-down): recursion plus a cache. It solves only the needed states, but it uses the recursion stack.
- Tabulation (bottom-up): fill a table in order, from the base case. No recursion.
- Time = (number of states) * (work for each transition). Example: LCS has m * n states and O(1) work each, so O(m * n).
- Space optimisation: if a state depends only on the previous row (or two previous values), keep only that part.
- Steps to solve a DP problem: define the state, write the recurrence, set the base case, decide the order of filling, find where the answer is.
- Divide and conquer (merge sort) has subproblems that do not overlap, so it is not DP.
- Greedy picks one choice and never goes back. DP considers all choices and keeps the best.

### Famous problems, recurrences and complexity

|Problem|Recurrence (short)|Time|Space (best)|
|---|---|---|---|
|Fibonacci|f(n) = f(n-1) + f(n-2)|O(n) with DP (O(2^n) naive)|O(1)|
|Climbing Stairs (1 or 2 steps)|ways(n) = ways(n-1) + ways(n-2)|O(n)|O(1)|
|House Robber|dp[i] = max(dp[i-1], dp[i-2] + nums[i])|O(n)|O(1)|
|Max Subarray (Kadane)|best ending at i = max(nums[i], best ending at i-1 + nums[i])|O(n)|O(1)|
|Coin Change (minimum coins)|dp[a] = 1 + min(dp[a - coin])|O(amount * coins)|O(amount)|
|Coin Change (number of ways)|dp[a] += dp[a - coin], coins in the outer loop|O(amount * coins)|O(amount)|
|0/1 Knapsack|dp[i][w] = max(skip, take)|O(n * W)|O(W)|
|Unbounded Knapsack|same item can be used many times|O(n * W)|O(W)|
|Subset Sum|can we make sum s?|O(n * s)|O(s)|
|Partition Equal Subset Sum|subset sum with target = total / 2 (total must be even)|O(n * total)|O(total)|
|LCS (Longest Common Subsequence)|equal: 1 + dp[i-1][j-1], else max(dp[i-1][j], dp[i][j-1])|O(m * n)|O(min(m, n))|
|Longest Common Substring|equal: 1 + dp[i-1][j-1], else 0|O(m * n)|O(m * n)|
|LIS (Longest Increasing Subsequence)|dp[i] = 1 + max(dp[j]) for j < i with nums[j] < nums[i]|O(n squared), or O(n log n) with binary search|O(n)|
|Edit Distance|equal: dp[i-1][j-1], else 1 + min(insert, delete, replace)|O(m * n)|O(min(m, n))|
|Longest Palindromic Subsequence|LCS of the string and its reverse|O(n squared)|O(n)|
|Unique Paths (grid, right and down)|dp[r][c] = dp[r-1][c] + dp[r][c-1]|O(r * c)|O(c)|
|Matrix Chain Multiplication|try every split point|O(n cubed)|O(n squared)|
|TSP with bitmask|state = (visited set, last city)|O(n squared * 2^n)|O(n * 2^n)|

### Useful facts

- 0/1 knapsack time O(n * W) is called pseudo-polynomial, because it depends on the number W (the value), not on the number of digits needed to write W.
- Number of subsets of n items: 2^n. This is why brute force subset sum is slow.
- Memoized recursion uses O(n) stack space in addition to the table.
- Coin Change: the greedy method fails for some coin sets (coins 1, 3, 4 and amount 6: greedy gives 3 coins, the best is 2). Use DP.
- Number of ways to climb n stairs with 1 or 2 steps: 1, 2, 3, 5, 8, 13 for n = 1, 2, 3, 4, 5, 6 (Fibonacci).
- Unique paths in an r by c grid (right and down only): C(r + c - 2, r - 1).
- Stock problems and string problems are very often DP: write the state as (index, extra information).

---

## Practice questions (try first, then check the key)

**Graphs**

1. What is the space of an adjacency matrix with V vertices?
2. What is the space of an adjacency list?
3. What is the time of BFS on a graph stored as an adjacency list?
4. Which data structure does BFS use? Which one does DFS use?
5. Which algorithm gives the shortest path in an unweighted graph?
6. What is the maximum number of edges in a simple undirected graph with 6 vertices?
7. An undirected graph has 10 edges. What is the sum of the degrees of all vertices?
8. A connected graph with 8 vertices has no cycle. How many edges does it have?
9. For which kind of graph does a topological order exist?
10. In Kahn's algorithm, how do you know the graph has a cycle?
11. When does Dijkstra's algorithm fail?
12. What is the time of Dijkstra's algorithm with a min-heap?
13. Which algorithm finds shortest paths with negative edges and also detects a negative cycle?
14. How many times does Bellman-Ford relax all edges?
15. Which algorithm finds the shortest paths between all pairs of vertices, and what is its time?
16. Which data structure does Kruskal's algorithm use to avoid cycles?
17. Which data structure helps Prim's algorithm pick the cheapest edge?
18. When is a graph bipartite?
19. How do you detect a cycle in an undirected graph using DFS?
20. In a directed graph, why is "visited" not enough for cycle detection in DFS?
21. How many edges does the MST of a connected graph with V vertices have?
22. Which algorithms find strongly connected components?
23. A grid has only edge weights 0 or 1. Which structure makes a fast shortest path (0-1 BFS)?
24. Which technique starts BFS from many cells at the same time (as in Rotting Oranges)?

**DP** 25. Which two properties must a problem have to use DP? 26. What is the difference between memoization and tabulation? 27. What is the time of the plain recursive Fibonacci, and of the DP version? 28. What is the best space for DP Fibonacci? 29. What is the time of the 0/1 knapsack DP with n items and capacity W? 30. What is the time of LCS for strings of lengths m and n? 31. What are the two time complexities of LIS? 32. What is the time of Edit Distance? 33. What is the House Robber recurrence? 34. What is the recurrence for the minimum number of coins for amount a? 35. Why is merge sort not a DP algorithm? 36. How many ways are there to climb 5 stairs with steps of 1 or 2? 37. How many paths are there in a 3 by 3 grid from the top-left to the bottom-right (right and down moves)? 38. How can you find the longest palindromic subsequence using LCS? 39. What is the time of Matrix Chain Multiplication DP? 40. Why is the knapsack DP time called pseudo-polynomial? 41. Which difference is correct: longest common subsequence or longest common substring resets to 0 on a mismatch? 42. Coins 1, 3, 4 and amount 6: what does greedy give and what does DP give?

---

## Answer key

|Q|Answer|Reason|
|---|---|---|
|1|O(V squared)|A V by V table|
|2|O(V + E)|One list entry for each edge end|
|3|O(V + E)|Each vertex and each edge is visited once|
|4|BFS: queue. DFS: stack (or recursion)|First in, first out for levels. Last in, first out for depth|
|5|BFS|It reaches vertices in the order of the number of edges|
|6|15|6 * 5 / 2|
|7|20|2E|
|8|7|V - 1 (it is a tree)|
|9|DAG (directed acyclic graph)|A cycle makes an order impossible|
|10|Fewer than V vertices were processed|The vertices of a cycle never reach in-degree 0|
|11|When there are negative edge weights|It assumes a finalised distance cannot get smaller|
|12|O((V + E) log V)|Heap operations cost log V|
|13|Bellman-Ford|It relaxes every edge V - 1 times, and one more round finds a negative cycle|
|14|V - 1 times|The longest simple path has V - 1 edges|
|15|Floyd-Warshall, O(V cubed)|Three nested loops over vertices|
|16|DSU (Union-Find)|It checks if two vertices are already connected|
|17|Min-heap (priority queue)|It gives the smallest edge quickly|
|18|When it has no odd-length cycle (it can be 2-coloured)|Colours alternate along every path|
|19|If you reach a visited vertex that is not the parent|That means a second route to the same vertex|
|20|A vertex may be visited through a different path that is not a cycle|You need to know if it is in the current recursion stack|
|21|V - 1|A spanning tree has V - 1 edges|
|22|Kosaraju and Tarjan|Both are O(V + E)|
|23|A deque|Weight 0 goes to the front, weight 1 goes to the back|
|24|Multi-source BFS|Put all sources in the queue at the start|
|25|Overlapping subproblems and optimal substructure|Without overlap, plain recursion is enough|
|26|Memoization is top-down (recursion plus cache). Tabulation is bottom-up (fill a table)|Same answer, different order|
|27|O(2^n) and O(n)|The DP stores each answer once|
|28|O(1)|Keep only the last two values|
|29|O(n * W)|n * W states, O(1) work each|
|30|O(m * n)|m * n states|
|31|O(n squared) and O(n log n)|The faster one uses binary search on a tails array|
|32|O(m * n)|m * n states|
|33|dp[i] = max(dp[i-1], dp[i-2] + nums[i])|Skip house i, or rob house i and use i-2|
|34|dp[a] = 1 + min(dp[a - coin]) over all coins|Use one coin, then solve the rest|
|35|Its subproblems (the two halves) do not overlap|DP needs overlap|
|36|8|1, 2, 3, 5, 8|
|37|6|C(4, 2) = 6|
|38|LCS of the string and its reverse|The common part reads the same both ways|
|39|O(n cubed)|n squared states, n split points each|
|40|It depends on the value W, not on the number of bits of W|Input size is log W bits|
|41|Longest common substring resets to 0|A substring must be continuous|
|42|Greedy gives 3 coins (4 + 1 + 1). DP gives 2 coins (3 + 3)|Greedy fails for this coin set|

---

## Tips for graph and DP MCQs

- For "which algorithm" questions, look for the key words: negative edges means Bellman-Ford, all pairs means Floyd-Warshall, unweighted shortest path means BFS, ordering with dependencies means topological sort, connect all with minimum cost means MST.
- For complexity questions, ask first: is the graph stored as a list or a matrix? Is it the average case or the worst case?
- For DP questions, write the state in words ("dp[i] is the best answer for the first i items") before you choose an option. This avoids most mistakes.
- For small calculation questions (number of paths, ways, coins), do the first 3 or 4 values by hand. Do not try to guess the formula.
- If you are stuck, remove the two clearly wrong options and choose from the other two. Then move on.