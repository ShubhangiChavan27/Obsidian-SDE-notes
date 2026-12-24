
[[2. Inorder Traversal Without Recursion]]  [[1. Kth Smallest Element in a BST]]

You are right that the parent is visited after the left child. Here is how it works, with one correction.
## The parent is waiting in the stack

When we go left, we push every node on the way down. So the parent was pushed **before** its left child, and it stays below the child in the stack. Popping the left child does not remove the parent.

After we visit the left child, we move to its right side (`current = visitedNode->right`). Then there are two cases:

1. **Right child is null:** `current` is null, so the inner `while` is skipped. The loop pops the next top of the stack, which is the **parent**. This is the case you noticed.
2. **Right child exists:** we first push and visit that whole right subtree. Only after that is the parent popped.

This follows the inorder rule: left subtree, then the node, then right subtree.

## The correction

`visitedNode` is the leftmost node only the first time. After that, it is simply the node on top of the stack, which means a node whose left side is completely finished.

## Dry run: root = [3, 1, 4, null, 2]

```
    3
   / \
  1   4
   \
    2
```

|Step|Action|Stack (bottom to top)|Visited|
|---|---|---|---|
|1|push 3, go left|[3]||
|2|push 1, go left (null)|[3, 1]||
|3|pop 1, visit it, `current` = right of 1 = 2|[3]|1|
|4|push 2, go left (null)|[3, 2]||
|5|pop 2, visit it, `current` = right of 2 = null|[3]|2|
|6|`current` is null, so skip the inner loop. Pop 3 (the parent), visit it, `current` = 4|[]|3|
|7|push 4, go left (null)|[4]||
|8|pop 4, visit it|[]|4|

The visit order is 1, 2, 3, 4, which is sorted.

Notice step 6: node 3 is the parent. It was visited only after node 1 and the right subtree of node 1 (node 2) were finished. It was not visited immediately after node 1.

## Simple way to remember

The stack is a to-do list of parents. Each parent waits there until its whole left side is done. Then it is popped and visited, and after that we go to its right side.