
## What is a balanced binary tree?

A height-balanced binary tree is a binary tree where, for **every** node, the heights of the left and right subtrees differ by at most 1.

```
abs(height(left) - height(right)) <= 1
```

If even one node has a height difference of more than 1, the tree is **not** balanced.

## Why balance matters

Search, insert and delete in a BST take O(h), where `h` is the height of the tree.

|Tree shape|Height|Search time|
|---|---|---|
|Balanced|about log2(n)|O(log n)|
|Skewed (like a linked list)|n|O(n)|

Example: with 1,000,000 nodes, a balanced tree has a height of about 20. A skewed tree has a height of 1,000,000.

A normal BST can become skewed, for example if you insert 1, 2, 3, 4, 5 in sorted order. A **self-balancing BST** (AVL tree, red-black tree) fixes the shape after each insert or delete, so the height stays O(log n).

### Where balanced BSTs are used

|Container (C++)|Built on|Operations|
|---|---|---|
|`map`, `set` (ordered)|A self-balancing BST (usually a red-black tree)|O(log n), keys stay sorted|
|`unordered_map`, `unordered_set`|Hashing|O(1) on average, O(n) in the worst case, keys are not sorted|

Use an ordered container when you need sorted order, floor, ceil, or range queries. Use an unordered container when you only need fast lookup.

## The five problems

|#|Problem|Idea|Time|Extra space|
|---|---|---|---|---|
|1|Array to BST|The middle element is the root, then do the same for each half|O(n)|O(log n)|
|2|Normal BST to Balanced BST|Get the sorted order, then rebuild with the middle as root|O(n)|O(n) with an array, no array with the in-place way|
|3|Binary Search Tree Iterator|Stack with a partial inorder traversal|next() is O(1) on average|O(h)|
|4|Invert Binary Tree|Postorder: invert both sides, then swap them|O(n)|O(h)|
|5|Find pairs with a given sum in a BST|Two pointers with a forward and a backward iterator|O(n)|O(h)|

Notes of the same problems already in your vault: Array to BST is the same as [[Convert Sorted Array to a Height-Balanced BST]], problem 3 is [[Binary Search Tree Iterator]], problem 4 is [[Invert Binary Tree]], and problem 5 is related to [[Two Sum in a BST]].

---

## 1. Array to BST

### Problem

Given a sorted array, build a height-balanced BST and print its preorder.

### Logic explanation

1. The array is sorted, so any element as root puts smaller values on its left and bigger values on its right. This is the BST rule.
2. Take the **middle** element as the root. The left half and the right half then have almost the same size.
3. Build the left subtree from the left half, and the right subtree from the right half, in the same way.
4. An empty range gives no node.

### Which middle?

For an even number of elements, there are two middle elements. Both give a valid tree, but the preorder is different. Check the sample output of your platform.

|Formula|Picks|Preorder for [1, 2, 3, 4]|
|---|---|---|
|`low + (high - low) / 2`|lower middle|2 1 3 4|
|`low + (high - low + 1) / 2`|upper middle|3 2 1 4|

### Code

```cpp
class Solution {
public:
    vector<int> sortedArrayToBST(vector<int>& nums) {
        Node* root = build(nums, 0, (int)nums.size() - 1);
        vector<int> result;
        preorder(root, result);             // the problem asks for the preorder
        return result;
    }

private:
    // builds a balanced BST from nums[low .. high]
    Node* build(vector<int>& nums, int low, int high) {
        if (low > high) {
            return nullptr;                 // empty range
        }
        int mid = low + (high - low) / 2;   // lower middle
        Node* root = new Node(nums[mid]);
        root->left = build(nums, low, mid - 1);
        root->right = build(nums, mid + 1, high);
        return root;
    }

    // node, left, right
    void preorder(Node* node, vector<int>& result) {
        if (node == nullptr) {
            return;
        }
        result.push_back(node->data);
        preorder(node->left, result);
        preorder(node->right, result);
    }
};
```

### Dry run: nums = [1, 2, 3, 4, 5, 6, 7]

|Call|Range|mid|Root|
|---|---|---|---|
|build(0, 6)|all|3|4|
|build(0, 2)|[1, 2, 3]|1|2|
|build(0, 0)|[1]|0|1|
|build(2, 2)|[3]|2|3|
|build(4, 6)|[5, 6, 7]|5|6|
|build(4, 4)|[5]|4|5|
|build(6, 6)|[7]|6|7|

```
        4
       / \
      2   6
     / \ / \
    1  3 5  7
```

Preorder: **4 2 1 3 6 5 7**.

Second example: nums = [1, 2, 3, 4] with the lower middle. The root is 2 (index 1). The left half [1] gives node 1. The right half [3, 4] has the lower middle 3, and 4 becomes its right child. Preorder: **2 1 3 4**.

For the full explanation, see [[Convert Sorted Array to a Height-Balanced BST]].

---

## 2. Normal BST to Balanced BST

### Problem

Given a BST that may be skewed, convert it into a height-balanced BST that has the same values.

### Logic explanation

The inorder traversal of a BST is sorted. So:

1. Get the values in sorted order.
2. Build a balanced BST from them, with the middle as the root (as in problem 1).

There are two ways to do step 1 and step 2.

### Way A: Inorder array, then rebuild

```cpp
class Solution {
public:
    Node* buildBalancedBST(Node* root) {
        vector<int> sortedValues;
        inorder(root, sortedValues);                        // step 1: sorted values
        return build(sortedValues, 0, (int)sortedValues.size() - 1);    // step 2
    }

private:
    // left, node, right: gives sorted order
    void inorder(Node* node, vector<int>& values) {
        if (node == nullptr) {
            return;
        }
        inorder(node->left, values);
        values.push_back(node->data);
        inorder(node->right, values);
    }

    Node* build(vector<int>& values, int low, int high) {
        if (low > high) {
            return nullptr;
        }
        int mid = low + (high - low) / 2;
        Node* root = new Node(values[mid]);
        root->left = build(values, low, mid - 1);
        root->right = build(values, mid + 1, high);
        return root;
    }
};
```

Time is O(n), and space is O(n) for the array.

### Way B: In-place (the class hint)

The class hint is to convert the BST into a sorted linked list, and then build the balanced BST from that list. No array and no new nodes are used: the same nodes are re-linked.

Step 1: an inorder traversal that links the nodes one after another through the `right` pointer, and counts them. The `left` pointer of every node is set to null.

Step 2: build the tree from the list. To build a subtree of `count` nodes:

- build the left subtree from the first `count / 2` nodes,
- the next node in the list is the root,
- build the right subtree from the remaining nodes.

```cpp
class Solution {
public:
    Node* buildBalancedBST(Node* root) {
        Node* head = nullptr;               // first node of the sorted list
        Node* tail = nullptr;               // last node of the sorted list
        int count = 0;                      // number of nodes
        toSortedList(root, head, tail, count);
        return listToBST(head, count);
    }

private:
    // inorder traversal that links the nodes into a sorted list (through right pointers)
    void toSortedList(Node* node, Node*& head, Node*& tail, int& count) {
        if (node == nullptr) {
            return;
        }
        toSortedList(node->left, head, tail, count);    // smaller values first

        node->left = nullptr;               // the left side is already in the list
        if (tail == nullptr) {
            head = node;                    // first node of the list
        } else {
            tail->right = node;             // link the previous node to this one
        }
        tail = node;
        count++;

        toSortedList(node->right, head, tail, count);   // bigger values last
    }

    // builds a balanced BST from the next `count` nodes of the list
    Node* listToBST(Node*& head, int count) {
        if (count <= 0) {
            return nullptr;
        }

        Node* leftChild = listToBST(head, count / 2);   // first half of the nodes

        Node* root = head;                  // the next node in the list is the root
        head = head->right;                 // move forward in the list

        root->left = leftChild;
        root->right = listToBST(head, count - count / 2 - 1);   // the remaining nodes
        return root;
    }
};
```

The `head` parameter is a reference (`Node*&`), so all calls share one moving pointer in the list. This is the same idea as the shared `preIndex` in "construct a tree from preorder and inorder".

Time is O(n). No array is used. The recursion stack depth in step 1 is the height of the given tree (so O(n) for a skewed tree).

### Dry run (Way A): skewed BST 1 -> 2 -> 3 -> 4 (every node has only a right child)

```
1
 \
  2
   \
    3
     \
      4
```

- Inorder values: [1, 2, 3, 4].
- build(0, 3): mid = 1, root 2.
- Left: build(0, 0) gives node 1.
- Right: build(2, 3): mid = 2, root 3, and its right child is 4.

```
      2
     / \
    1   3
         \
          4
```

The heights of the two subtrees of 2 are 1 and 2. The difference is 1, so the tree is balanced.

### Dry run (Way B): skewed BST 1 -> 2 -> 3

Step 1 creates the list 1 -> 2 -> 3, with `count = 3`.

|Call|head before|Action|Result|
|---|---|---|---|
|listToBST(head = 1, 3)|1|build the left side with 1 node first||
|listToBST(1, 1)|1|left side has 0 nodes. Root is 1, head moves to 2. Right side has 0 nodes|node 1|
|back in listToBST(1, 3)|2|root is 2, head moves to 3. Left child is node 1. Right side has 3 - 1 - 1 = 1 node||
|listToBST(3, 1)|3|root is 3, head moves to null|node 3|

Result: root 2, left child 1, right child 3. It is balanced.

---

## 3. Binary Search Tree Iterator

### Problem

Design an iterator over a BST with `next()` (returns the next smallest value) and `hasNext()`.

### Logic explanation

The simple way is to do a full inorder traversal into an array. It takes O(n) space. The class hint is to use a stack and a **partial inorder traversal**: do not go through the whole tree at once. The stack holds only the path of nodes still waiting, so its size is at most the height of the tree.

- Constructor: push the root and all its left descendants. The top of the stack is the smallest value.
- `next()`: pop the top. This is the answer. Then push the left path of its **right** child.
- `hasNext()`: the stack is not empty.

For a balanced BST, `h` is log n, so the space is only O(log n). This is why a balanced tree makes the iterator cheap.

### Code

```cpp
class BSTIterator {
private:
    stack<TreeNode*> nodeStack;             // path of nodes waiting to be visited

    // push a node and all its left descendants
    void pushLeftPath(TreeNode* node) {
        while (node != nullptr) {
            nodeStack.push(node);
            node = node->left;
        }
    }

public:
    BSTIterator(TreeNode* root) {
        pushLeftPath(root);                 // the top is now the smallest value
    }

    int next() {
        TreeNode* visited = nodeStack.top();
        nodeStack.pop();
        pushLeftPath(visited->right);       // prepare the following values
        return visited->val;
    }

    bool hasNext() {
        return !nodeStack.empty();
    }
};
```

### Dry run: BST [7, 3, 15, null, null, 9, 20]

```
      7
     / \
    3   15
       /  \
      9    20
```

|Call|Action|Stack (bottom to top)|Returns|
|---|---|---|---|
|constructor|push 7, then 3|[7, 3]||
|next()|pop 3, its right child is null|[7]|3|
|next()|pop 7, push the left path of 15: 15, 9|[15, 9]|7|
|hasNext()|stack is not empty|[15, 9]|true|
|next()|pop 9, its right child is null|[15]|9|
|next()|pop 15, push the left path of 20: 20|[20]|15|
|next()|pop 20|[]|20|
|hasNext()|stack is empty|[]|false|

Values returned: 3, 7, 9, 15, 20 (sorted).

`next()` is O(1) on average, because each node is pushed and popped exactly once over all calls. The space is O(h).

---

## 4. Invert Binary Tree

### Problem

Invert a binary tree: swap the left and right children of every node. This is a normal binary tree problem. An inverted BST is a mirror image, which is not a BST any more (the bigger values are on the left).

### Logic explanation

The class hint uses **postorder** (left, right, node):

1. Invert the left subtree.
2. Invert the right subtree.
3. Come back to the parent, and swap its left and right children.

An empty tree is returned as null. A leaf is swapped with two nulls, which changes nothing.

### Code

```cpp
class Solution {
public:
    TreeNode* invertTree(TreeNode* root) {

        // empty tree: nothing to invert
        if (root == nullptr) {
            return nullptr;
        }

        TreeNode* invertedLeft = invertTree(root->left);     // 1. invert the left side
        TreeNode* invertedRight = invertTree(root->right);   // 2. invert the right side

        root->left = invertedRight;         // 3. swap the two children
        root->right = invertedLeft;

        return root;
    }
};
```

### Dry run: [4, 2, 7, 1, 3, 6, 9]

```
        4
       / \
      2   7
     / \ / \
    1  3 6  9
```

|Step|Node|Action|
|---|---|---|
|1|1|leaf, nothing changes|
|2|3|leaf, nothing changes|
|3|2|children are 1 and 3, swap them. Now left is 3 and right is 1|
|4|6|leaf|
|5|9|leaf|
|6|7|children are 6 and 9, swap them. Now left is 9 and right is 6|
|7|4|children are 2 and 7, swap them. Now left is 7 and right is 2|

Result:

```
        4
       / \
      7   2
     / \ / \
    9  6 3  1
```

Level order: **[4, 7, 2, 9, 6, 3, 1]**.

Time is O(n), and space is O(h) for the recursion. It also works with preorder (swap first, then go down) or with a queue.

---

## 5. Find pairs with a given sum in a BST

### Problem

Given a BST and a target `X`, count the pairs of nodes whose values add up to `X`.

### Logic explanation

The class hint is the two-pointer method on a BST:

- One pointer goes **forward**: smallest to largest (a normal inorder iterator).
- One pointer goes **backward**: largest to smallest (a reverse inorder iterator).

Let the two current values be `x1` (forward) and `x2` (backward). Repeat while `x1 < x2`:

|Condition|Action|
|---|---|
|`x1 + x2 == X`|count one pair, then move **both** pointers|
|`x1 + x2 < X`|the sum is too small, move the forward pointer|
|`x1 + x2 > X`|the sum is too big, move the backward pointer|

Why move both after a match? BST values are distinct, so `x1` cannot make another pair with a different partner, and `x2` cannot either.

Why is `next()` always safe inside the loop? If `x1 < x2`, there is at least one more value after `x1` (the value `x2` itself), and at least one more value before `x2`.

### Code

```cpp
class BSTIterator {
private:
    stack<Node*> nodeStack;                 // the current path
    bool isReverse;                         // false: small to large, true: large to small

    void pushPath(Node* node) {
        while (node != nullptr) {
            nodeStack.push(node);
            node = isReverse ? node->right : node->left;
        }
    }

public:
    BSTIterator(Node* root, bool reverse) {
        isReverse = reverse;
        pushPath(root);
    }

    int next() {
        Node* current = nodeStack.top();
        nodeStack.pop();
        pushPath(isReverse ? current->left : current->right);
        return current->data;
    }
};

class Solution {
public:
    int countPairs(Node* root, int target) {
        if (root == nullptr) {
            return 0;
        }

        BSTIterator forward(root, false);   // smallest first
        BSTIterator backward(root, true);   // largest first

        int small = forward.next();
        int large = backward.next();
        int count = 0;

        while (small < large) {
            int sum = small + large;

            if (sum == target) {
                count++;                    // one pair found
                small = forward.next();     // move both pointers
                large = backward.next();
            } else if (sum < target) {
                small = forward.next();     // need a bigger sum
            } else {
                large = backward.next();    // need a smaller sum
            }
        }

        return count;
    }
};
```

### Dry run: target = 9

BST:

```
        8
       / \
      3   10
     / \    \
    1   6    14
```

The forward pointer gives 1, 3, 6, 8, 10, 14. The backward pointer gives 14, 10, 8, 6, 3, 1.

|Step|small|large|Sum|Action|count|
|---|---|---|---|---|---|
|1|1|14|15|bigger than 9, move large to 10|0|
|2|1|10|11|bigger than 9, move large to 8|0|
|3|1|8|9|equals 9, count it, small becomes 3 and large becomes 6|1|
|4|3|6|9|equals 9, count it, small becomes 6 and large becomes 3|2|
|5|6|3||small is not less than large, stop|2|

Result: **2** pairs (1 + 8 and 3 + 6).

Time is O(n), because each pointer goes through each node at most once. Space is O(h), which is O(log n) for a balanced BST. For the version that only returns true or false, see [[Two Sum in a BST]].

---

## Common mistakes

- Thinking that a tree is balanced if only the root is balanced. The rule must hold for **every** node.
- Using a wrong middle formula such as `low + (high - low / 2)`. The correct form is `low + (high - low) / 2`.
- In "Normal BST to Balanced BST", building from the original tree shape. Always rebuild from the sorted order.
- In the iterator, pushing the left path of the **left** child after `next()`. It must be the **right** child.
- In the pair sum, using `<=` in the loop. Use `small < large`, so one node is not used twice.
- Passing `head` by value in the in-place list-to-BST code. It must be a reference, so all calls share it.

## Key points to remember

- Balanced means the height difference is at most 1 at **every** node. A balanced tree has height O(log n).
- Balanced BST operations take O(log n). Skewed trees take O(n).
- Sorted array to balanced BST: the middle element is the root, then do the same for each half.
- Normal BST to balanced BST: inorder gives the sorted order, then rebuild from the middle.
- BST iterator: a stack with a partial inorder traversal keeps the space at O(h).
- Invert a tree: postorder, and swap the children after both sides are inverted.
- Pair sum in a BST: a forward and a backward iterator are the two pointers.
- C++ `map` and `set` are built on a self-balancing BST, so their operations take O(log n).