## The rule

In an inorder traversal, the node is visited **in the middle**, between its two subtrees. The order of the values depends on which side you go first.

|Traversal|Order of visit|Order of values in a BST|
|---|---|---|
|Inorder|left, node, right|small to large (ascending)|
|Reverse inorder|right, node, left|large to small (descending)|

The word "inorder" alone usually means left, node, right. For the other direction, say **reverse inorder**.

## Why it works

The BST rule says: every value in the left subtree is smaller than the node, and every value in the right subtree is bigger.

- Left side first, then the node, then the right side: small values, then the middle value, then big values. This is ascending.
- Right side first, then the node, then the left side: big values, then the middle value, then small values. This is descending.

## Example

```
      5
     / \
    3   6
   / \   \
  2   4   7
```

- Left, node, right: 2, 3, 4, 5, 6, 7
- Right, node, left: 7, 6, 5, 4, 3, 2

## Code

### Recursive

```cpp
// ascending: left, node, right
void inorderAscending(TreeNode* node, vector<int>& values) {
    if (node == nullptr) {
        return;
    }
    inorderAscending(node->left, values);       // smaller values first
    values.push_back(node->val);                // visit the node
    inorderAscending(node->right, values);      // bigger values last
}

// descending: right, node, left
void inorderDescending(TreeNode* node, vector<int>& values) {
    if (node == nullptr) {
        return;
    }
    inorderDescending(node->right, values);     // bigger values first
    values.push_back(node->val);                // visit the node
    inorderDescending(node->left, values);      // smaller values last
}
```

### Iterative (with a stack)

```cpp
// ascending
TreeNode* current = root;
stack<TreeNode*> nodeStack;
while (current != nullptr || !nodeStack.empty()) {
    while (current != nullptr) {
        nodeStack.push(current);
        current = current->left;                // go left as far as possible
    }
    TreeNode* visited = nodeStack.top();
    nodeStack.pop();
    // use visited->val here
    current = visited->right;                   // then explore the right side
}
```

For descending, swap `left` and `right` in the two places: go **right** as far as possible, and after the visit, go to the **left** child.

## Dry run (recursive, ascending)

|Step|Call|Action|
|---|---|---|
|1|inorder(5)|go left|
|2|inorder(3)|go left|
|3|inorder(2)|left is null, **visit 2**, right is null|
|4|back in inorder(3)|**visit 3**, go right|
|5|inorder(4)|**visit 4**|
|6|back in inorder(5)|**visit 5**, go right|
|7|inorder(6)|left is null, **visit 6**, go right|
|8|inorder(7)|**visit 7**|

The visit order is 2, 3, 4, 5, 6, 7. For descending, each node first goes right, so the order becomes 7, 6, 5, 4, 3, 2.

## Problems where we used it

| Problem                      | Order used | How it was used                                                                            | Note                                  |
| ---------------------------- | ---------- | ------------------------------------------------------------------------------------------ | ------------------------------------- |
| Kth Smallest in a BST        | Ascending  | Count nodes while visiting, stop at k                                                      | [[1. Kth Smallest Element in a BST]] |
| Kth Largest in a BST         | Descending | Same counting, but right, node, left                                                       | [[2. Kth Largest Element in a BST]]  |
| Two Sum in a BST, approach 2 | Ascending  | Save the sorted values in an array, then two pointers                                      | [[2. Two Sum in a BST]]               |
| Two Sum in a BST, approach 3 | Both       | An ascending iterator and a descending iterator work as the two pointers, without an array | [[2. Two Sum in a BST]]               |

Related by meaning, but solved in a different way:

| Problem                           | Why it is related                                                                                                           | Note                                              |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Inorder Predecessor and Successor | The answers are the neighbors of the key in the inorder order. The code does not traverse, it walks down using the BST rule | [[4. Inorder Predecessor and Successor in a BST]] |

Problems with the same idea that are still to be done:

|Problem|Idea|
|---|---|
|Validate BST|In ascending inorder, every value must be bigger than the previous one|
|BST Iterator|The ascending iterator with a stack (the same as in the Two Sum note)|

## Key points to remember

- The node is visited between its subtrees, so the order depends on which side goes first.
- Left, node, right gives ascending order. Right, node, left gives descending order.
- ==🟡To reverse the traversal in code, swap `left` and `right`==.
- Use ascending for "kth smallest" and descending for "kth largest".
- Use both together for two pointers on a BST (smallest and largest).
- Stop early when the answer is found. Do not collect all values if you do not need them.