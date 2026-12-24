
Tpic: Tree / Traversal related: 
[[2. Inorder Traversal Without Recursion]]        [[6. Range Sum of BST]]
## The question

In the iterative inorder code, we use `current` and a stack, and the loop checks both: `while (current != nullptr || !nodeStack.empty())`. We push the whole left path, then visit the top, then go right.

In the iterative Range Sum code, the loop checks only the stack. `current` is created inside the loop, no left path is pushed, and the top is visited directly.

Why are they different? Because the two problems need different things from the traversal.

## The one question that decides the style

**Does the order of visiting matter?**

- **Yes** (inorder: we need sorted order) -> Style A: a stack of waiting parents, plus a walking pointer `current`.
- **No** (sum, count, search everything) -> Style B: a to-do stack. Push the root, then pop, process, and push the children.

## Style A: Inorder (order matters)

```cpp
stack<TreeNode*> nodeStack;     // parents waiting for their left side to finish
TreeNode* current = root;               // the walker: goes down the tree

while (current != nullptr || !nodeStack.empty()) {

    // go as far left as possible, remembering the path
    while (current != nullptr) {
        nodeStack.push(current);
        current = current->left;
    }

    TreeNode* visited = nodeStack.top();    // the next value in sorted order
    nodeStack.pop();
    // use visited->val here

    current = visited->right;               // then explore the right side
}
```

A node must **wait** until its whole left subtree is finished. So when we go left, we must remember the parents. The stack holds these waiting parents. The pointer `current` shows where we are walking down now.

### Why the loop needs both checks

There are two places where work can be waiting:

1. `current` is not null: we are in the middle of walking down a path.
2. The stack is not empty: some parents are still waiting to be visited.

Example: root 1 with only a right child 2.

```
  1
   \
    2
```

- Push 1 (no left child). Pop 1 and visit it. Now `current = 2`, and the **stack is empty**.
- If the loop checked only the stack, it would stop here and never visit 2.
- With `current != nullptr` in the condition, the loop continues and visits 2.

## Style B: To-do stack (order does not matter)

This is the iterative Range Sum code.

```cpp
stack<TreeNode*> nodeStack;             // nodes waiting to be checked

if (root != nullptr) {
    nodeStack.push(root);
}

while (!nodeStack.empty()) {
    TreeNode* current = nodeStack.top();    // just the node taken from the stack
    nodeStack.pop();

    // process current here (add to the sum, count it, and so on)

    if (current->left != nullptr) {
        nodeStack.push(current->left);
    }
    if (current->right != nullptr) {
        nodeStack.push(current->right);
    }
}
```

Here nothing needs to wait. Every node in the stack is ready to be processed at once. When a node is popped, we process it and add its children to the to-do list. All pending work is in the stack, so the loop checks only the stack. The name `current` is just a local name for the popped node. It is not a walker.

## Comparison

||Style A: Inorder|Style B: To-do stack|
|---|---|---|
|What the stack holds|Parents waiting for their left side to finish|Nodes waiting to be checked|
|What `current` is|A walker that goes down the left path|A local name for the popped node|
|Loop condition|`current != nullptr | !nodeStack.empty()`|`!nodeStack.empty()`|
|What is pushed|The whole left path|The children (one or both)|
|When a node is visited|After its left subtree is finished|As soon as it is popped|
|Visit order|Sorted (left, node, right)|Node first (preorder style), any order is fine|

## Dry run

Tree:

```
    2
   / \
  1   3
```

### Style A: Inorder

|Step|Action|current|Stack (bottom to top)|Visited|
|---|---|---|---|---|
|1|push the left path: 2, then 1|null|[2, 1]||
|2|pop 1, visit it, current = right of 1|null|[2]|1|
|3|current is null but the stack is not empty. Pop 2, visit it, current = right of 2|3|[]|2|
|4|current is not null. Push 3|null|[3]||
|5|pop 3, visit it, current = right of 3|null|[]|3|
|6|current is null and the stack is empty. Stop||||

Visit order: **1, 2, 3** (sorted).

### Style B: To-do stack (children pushed left, then right)

|Step|Popped|Pushed|Stack (bottom to top)|
|---|---|---|---|
|start||2|[2]|
|1|2 (process)|1, then 3|[1, 3]|
|2|3 (process)|none|[1]|
|3|1 (process)|none|[]|

Processing order: **2, 3, 1**. This is not sorted, but it does not matter for a sum or a count.

## Which problems use which style

|Style|Problems|
|---|---|
|A: Inorder with `current` and a stack|Kth Smallest, Kth Largest, Validate BST, Recover BST, BST Iterator, the iterators in Two Sum in a BST, Merge Two BSTs, All Elements in Two BSTs|
|B: To-do stack|Range Sum of BST (iterative), iterative preorder traversal, any search or sum where the order does not matter|

If you want iterative preorder with Style B, push the **right** child first and the **left** child second. Then the left child is popped first, and the order is node, left, right.

## Key points to remember

- Order matters (inorder): the stack holds waiting parents, and `current` walks down. The loop checks both.
- Order does not matter: the stack is a to-do list. Pop, process, push the children. The loop checks only the stack.
- A node in Style A must wait for its left subtree. A node in Style B never waits.
- If you see `current` being set to `visited->right` after a visit, it is Style A. If you see `current` declared inside the loop from `top()`, it is Style B.