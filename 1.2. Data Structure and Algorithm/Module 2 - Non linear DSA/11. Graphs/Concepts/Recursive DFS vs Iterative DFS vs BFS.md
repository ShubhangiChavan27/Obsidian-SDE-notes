#### 1. Why is `markSafe()` DFS even though we don't use a stack or queue?

[[2. Surrounded Regions]]

DFS does not always require an explicitly declared stack.
In recursive DFS, the system internally maintains a **call stack** to manage function calls.

```
void markSafe(int row, int col) {
    // Base conditions

    board[row][col] = '#';

    markSafe(row - 1, col); // Up
    markSafe(row + 1, col); // Down
    markSafe(row, col - 1); // Left
    markSafe(row, col + 1); // Right
}
```

Every recursive call pauses the current function and executes the next call.

This means:

- Go deeper into one path.
- Finish exploring that path.
- Return to the previous call.
- Explore the remaining paths.

This is **Depth First Search (DFS)**.

#### 2. Where is the stack in recursive DFS?

The stack is maintained internally by the system (call stack).

Example:

```
markSafe(A)
    markSafe(B)
        markSafe(C)
            markSafe(D)
            return
        return
    return
```

Call stack while executing D:

```
markSafe(D)  <- Current call
markSafe(C)
markSafe(B)
markSafe(A)
```

When a function completes, its stack frame is removed (popped).

Therefore, we don't need to declare `stack<pair<int,int>>` explicitly.

## 3. Three ways to traverse a graph

|Approach|Data structure|Traversal|
|---|---|---|
|Recursive DFS|Implicit call stack|Go deep first|
|Iterative DFS|Explicit stack|Go deep first|
|BFS|Explicit queue|Level by level|

### Recursive DFS

```
dfs(neighbour);
```

Uses the system's call stack.

### Iterative DFS

```
stack<int> st;
st.push(startNode);
```

Uses an explicitly declared stack.

### BFS

```
queue<int> q;
q.push(startNode);
```

Uses an explicitly declared queue.

## 4. How to identify DFS or BFS from code?

- Function calls itself to explore neighbours → Recursive DFS.
    
- Uses `stack` and processes its top → Iterative DFS.
    
- Uses `queue` and processes its front → BFS.
    

## 5. Remember

**DFS = Depth First Search**

- Recursive DFS → Implicit stack (call stack).
    
- Iterative DFS → Explicit stack.
    

**BFS = Breadth First Search**

- Uses a queue to explore level by level.
    

==🟡Important: You don't need to see the word `stack` in the code to identify DFS. Recursion itself uses a call stack.==