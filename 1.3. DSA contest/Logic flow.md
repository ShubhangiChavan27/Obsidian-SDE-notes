### 1. Level Order Traversal (BFS)

### Variables Needed

- `vector<vector<int>> result` - Stores the final 2D level-by-level output
- `queue<TreeNode*> nodeQueue` - Manages nodes waiting to be processed level by level
- `int levelSize` - Stores the number of nodes present in the current level
- `vector<int> currentLevel` - Stores the values of nodes for the current level
- `TreeNode* currentNode` - Points to the node popped from the front of the queue

### Logic Flow

-  1. Declare `result` vector and check edge case: if `root` is null, return `result`
-  2. Create `nodeQueue` and push `root` into it
-  3. While `nodeQueue` is not empty:
    -  a. Get current level size (`int levelSize = nodeQueue.size()`)
    -  b. Initialize `vector<int> currentLevel` for the current tier
    -  c. Loop `levelSize` times:
        -  i. Get front node (`TreeNode* currentNode = nodeQueue.front()`) and pop it (`nodeQueue.pop()`)
        -  ii. Add value to level vector (`currentLevel.push_back(currentNode->val)`)
        -  iii. If left child exists, push to queue (`nodeQueue.push(currentNode->left)`)
        -  iv. If right child exists, push to queue (`nodeQueue.push(currentNode->right)`)
    -  d. Push completed `currentLevel` into `result`
-  4. Return `result`

---

### 2. In-Order Traversal (DFS using Stack)

### Variables Needed

- `vector<int> result` - Stores the final in-order sequence of values
- `stack<TreeNode*> nodeStack` - Manages nodes waiting to be visited
- `TreeNode* current` - Tracks the node being traversed currently

### Logic Flow

-  1. Declare `result` vector, `nodeStack`, and `current` pointer initialized to `root`
-  2. While `current` is not null OR `nodeStack` is not empty:
    - a. Inner loop while `current` is not null: push `current` to `nodeStack` and move left (`current = current->left`)
    - b. Get top node from stack (`TreeNode* visitedNode = nodeStack.top()`) and pop it (`nodeStack.pop()`)
    - c. Add visited node's value to result (`result.push_back(visitedNode->val)`)
    - d. Move current pointer to the right child (`current = visitedNode->right`)
-  3. Return `result`

### Common Mistakes

- Level order: not checking `root == nullptr` first, which causes a crash.
- Level order: pushing null children into the queue. Always check before pushing.
- Level order: using `nodeQueue.size()` directly in the for loop condition.
- In-order: forgetting to move `current = visitedNode->right` after visiting.
- In-order: using `while (current != nullptr)` only for the outer loop.

||Level Order|Iterative In-Order|
|---|---|---|
|Data structure|Queue (FIFO)|Stack (LIFO)|
|Style|BFS|DFS|
|Key idea|Use `levelSize` to separate levels|Go left, pop, then go right|