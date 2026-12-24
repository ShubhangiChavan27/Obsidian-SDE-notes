[[1. BST Search - While Loop vs Recursion]]                 [[5. Lowest Common Ancestor of a BST]]         
[[1. Insert a Node in a BST]]                                          [[2. Delete a Node in a BST]]

After a recursive call comes back, ask one question:

**Do I need to do anything with the returned value?**

- **No** -> return it directly. The child's answer is also my answer.
- **Yes** -> assign it first (to a variable, or to `root->left` / `root->right`), then use it.

## How to decide quickly

Compare two things:

1. What does **my function** return?
2. What does the **recursive call** return?

|If they mean...|Then|
|---|---|
|The same thing for me|Return directly|
|Different things (whole tree and a subtree, or two values to combine)|Assign first|

## When to return directly

The answer comes from only **one** side, and nothing is left to do after the call.

Examples: BST search, BST LCA, recursive floor and ceil.

## When to assign

|Situation|Why|Example problems|
|---|---|---|
|The tree is changed, and the child must be reconnected|The call returns a subtree root, which the parent must store|BST insert, BST delete|
|Two answers must be combined|Both results are needed before deciding|LCA in a binary tree, height, diameter|
|More work is done after the call|The value is used in a calculation|`1 + max(left, right)`, adding counts|

## Example 1: BST LCA (return directly)

Problem: find the lowest common ancestor of `p` and `q` in a BST.

```cpp
class Solution {
public:
    TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {

        // safety check: empty tree
        if (root == nullptr) return nullptr;

        // both values are smaller: the LCA is on the left side
        if (root->val > p->val && root->val > q->val)
            return lowestCommonAncestor(root->left, p, q);

        // both values are bigger: the LCA is on the right side
        else if (root->val < p->val && root->val < q->val)
            return lowestCommonAncestor(root->right, p, q);

        // the paths split here, or root is p or q: root is the LCA
        else
            return root;
    }
};
```

Why direct return is correct: the LCA of the whole tree is the same node as the LCA of the left subtree (or the right subtree). The function means the same thing in both places. Nothing is left to do after the call.

### Recursion replaces the loop

|Loop version|Recursive version|
|---|---|
|`while (current != nullptr)`|`if (root == nullptr) return nullptr;`|
|`current = current->left;`|`return lowestCommonAncestor(root->left, p, q);`|
|`current = current->right;`|`return lowestCommonAncestor(root->right, p, q);`|
|`return current;`|`else return root;`|

Each recursive call moves one level down, just like moving the pointer in a loop. So the recursive code is correct, and there is no need for `while`.

Complexity: time O(h). Space O(h) for the call stack (the loop version uses O(1)).

### Dry run: p = 3, q = 5

```
        6
       / \
      2   8
     / \ / \
    0  4 7  9
      / \
     3   5
```

|Call|Check|Action|
|---|---|---|
|LCA(6)|6 > 3 and 6 > 5|return LCA(2)|
|LCA(2)|2 < 3 and 2 < 5|return LCA(4)|
|LCA(4)|4 > 3, but 4 < 5, so both first conditions fail|else: return 4|

Each caller returns what it received, so 4 travels back up to the first call. Result: **4**.

## Example 2: BST insert (assign)

```cpp
Node* insert(Node* root, int key) {

    // empty place found: create the new node here
    if (root == nullptr) return new Node(key);

    if (key < root->data)
        root->left = insert(root->left, key);     // store the returned subtree
    else if (key > root->data)
        root->right = insert(root->right, key);   // store the returned subtree

    return root;                                  // return the whole tree
}
```

Why assignment is needed: `insert(root->left, key)` returns the root of the **left subtree**. But this function must return the root of the **whole tree**. The two meanings are different. Also, the new node must be connected to its parent, and only the assignment does this.

### Dry run: insert 4 into [2, 1, 3]

```
    2
   / \
  1   3
```

Correct code:

```
insert(2, 4)
  4 > 2, so root->right = insert(3, 4)
    insert(3, 4)
      4 > 3, so root->right = insert(null, 4)
        insert(null, 4) -> creates and returns node 4
      3->right = node 4, return 3
  2->right = 3 (no change), return 2
```

The function returns node 2 (the whole tree), and node 4 is connected under node 3.

### What goes wrong with `return insert(root->right, key);`

```
insert(2, 4)
  4 > 2, so return insert(3, 4)
    4 > 3, so return insert(null, 4)
      returns new node 4
```

The first call returns **node 4 alone**. The tree 2, 1, 3 is lost, and node 4 was never connected to node 3.

## Example 3: combining two results (LCA in a binary tree)

```cpp
TreeNode* leftResult = lowestCommonAncestor(root->left, p, q);
TreeNode* rightResult = lowestCommonAncestor(root->right, p, q);

// both sides found something: this node is the LCA
if (leftResult != nullptr && rightResult != nullptr) return root;

// only one side found something: pass it up
return (leftResult != nullptr) ? leftResult : rightResult;
```

Both results are needed before deciding, so both must be stored in variables.

## Example 4: more work after the call (height)

```cpp
int height(TreeNode* root) {
    if (root == nullptr) return 0;

    int leftHeight = height(root->left);      // store, we need both
    int rightHeight = height(root->right);

    return 1 + max(leftHeight, rightHeight);  // use the stored values
}
```

## Summary table

|Problem|Return directly or assign|
|---|---|
|BST search|Return directly|
|BST LCA|Return directly|
|Floor and ceil (recursive)|Return directly|
|BST insert and delete|Assign (`root->left = ...`), then return `root`|
|LCA in a binary tree|Assign both results, then combine|
|Height of a tree|Assign both results, then use `1 + max(...)`|

## Common mistakes

- Writing `return insert(root->left, key);` in insert or delete. The function returns only a subtree, and the parent is not updated.
- Writing a recursive call but **not using** its result, for example `insert(root->left, key);` alone. The returned subtree is thrown away.
- Forgetting the final `return root;` in insert or delete.
- Missing `return` after a base case. This is a separate habit, but it often shows up with this one.

## Key points to remember

- Same meaning for me and the call -> return directly.
- Different meaning, or two answers to combine -> assign.
- Changing the tree -> assign to `root->left` or `root->right`, and return `root`.
- Returning directly is called ==🟡tail recursion.== It can also be written as a loop (BST search, BST LCA).