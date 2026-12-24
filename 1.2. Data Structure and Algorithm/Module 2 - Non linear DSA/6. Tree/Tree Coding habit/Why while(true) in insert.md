
**Short answer:** In insert, the loop must stop at the **parent** of the empty place, not at the empty place itself. A simple condition like `current != nullptr` stops one step too late.

## The problem with `while (current != nullptr)`

To attach the new node, we need the node whose child is null. If the loop runs until `current` becomes null, then `current` is null and we have lost the node above it. A null pointer cannot hold a new child.

Example: insert 4 in the tree `2 -> 3`. The loop moves from 2 to 3, then to null. Now we need to set `3->right = new Node(4)`, but we only have `null`.

## Why `while (true)` works

We do not know in advance how many steps are needed. The loop has two exit points inside it:

- Duplicate found: `return root;`
- Empty place found: attach the new node, then `break;`

Since the loop always exits from inside, the condition at the top has no useful job. So we write `while (true)`.

## Option 2: A normal condition with a `parent` pointer

If you prefer a condition at the top, keep one more pointer that remembers the previous node.

```cpp
Node* insert(Node* root, int key) {

    if (root == nullptr) {
        return new Node(key);
    }

    Node* parent = nullptr;             // the node just above current
    Node* current = root;

    while (current != nullptr) {
        parent = current;               // remember this node before moving

        if (key == current->data) {
            return root;                // duplicate, do not insert
        }

        if (key < current->data) {
            current = current->left;
        } else {
            current = current->right;
        }
    }

    // loop ended: current is null, parent is the last real node
    if (key < parent->data) {
        parent->left = new Node(key);
    } else {
        parent->right = new Node(key);
    }

    return root;
}
```

# Can we write `while (current->next != nullptr)`?

**No, not directly.** A BST node does not have a `next` pointer. It has `left` and `right`. The `next` pointer belongs to a linked list.

In a linked list, there is only one way to go, so `current->next` is always the next node. In a BST, the next node depends on the key. We must choose left or right first.

## The idea behind your question is correct

`while (current->next != nullptr)` means: "stop at the last real node, not at the null after it." That is the same thing we need in insert: stop at the **parent** of the empty place.

In a BST, we can do the same by looking one step ahead. We find the child in the direction of the key, and we stop if that child is null.

## BST version with look-ahead

```cpp
Node* insert(Node* root, int key) {

    // empty tree: the new node becomes the root
    if (root == nullptr) {
        return new Node(key);
    }

    Node* current = root;

    // stop if the key is found (duplicate)
    while (current->data != key) {

        // look one step ahead: which child should we visit?
        Node* child = (key < current->data) ? current->left : current->right;

        if (child == nullptr) {
            break;                      // current is the parent of the empty place
        }

        current = child;                // move down
    }

    if (current->data == key) {
        return root;                    // duplicate, do not insert
    }

    // attach the new node on the correct side
    if (key < current->data) {
        current->left = new Node(key);
    } else {
        current->right = new Node(key);
    }

    return root;
}
```

## Quick dry run: root = [2, 1, 3], key = 4

|Step|current|child (direction of key)|Action|
|---|---|---|---|
|1|2|right child = 3|not null, move to 3|
|2|3|right child = null|break|

After the loop, `current` is 3 and 4 > 3, so `3->right = new Node(4)`.

## Comparing the three ways

|Way|Loop condition|Extra variable|
|---|---|---|
|`while (true)`|none, exits from inside|none|
|`parent` pointer|`current != nullptr`|`parent`|
|Look-ahead|`current->data != key`|`child` (inside the loop)|

All three are correct, with O(h) time and O(1) space. Choose the one that is easiest for you to read and explain in an interview. The `parent` pointer version is the one most people find simplest.
## Which one is better?

||`while (true)`|`while (current != nullptr)` with `parent`|
|---|---|---|
|Extra variable|None|`parent`|
|Direction check|Inside the loop|Once more after the loop|
|Exit points|`return` and `break` inside the loop|The condition, plus `return` for duplicates|

Both are correct, and both have O(h) time and O(1) space. Use the `parent` version if `while (true)` feels unclear to you. Many people find it easier to read, because the loop ends in the usual way.

**Remember:** if you must act on the node **before** the null (insert, delete), you need its parent. If you only need to know that the null was reached (search, ceil, floor), `while (root != nullptr)` is enough.

[[1. Insert a Node in a BST]]   