# Using `root` or `current`

**Simple rule:** Ask yourself, "Do I need the original root after the loop ends?"

- **No** → move `root` itself. No extra variable is needed.
- **Yes** → keep `root` safe and walk with a separate `current` pointer.

## Why moving `root` is safe

In `Node* root`, the pointer is passed by value. The function gets its own copy of the pointer. If you do `root = root->left`, only the copy changes. The caller's tree is not affected.

## Use `root` directly when the answer is just a value

You only need the result, not the tree again.

- Search in BST
- Ceil and floor in BST
- Find minimum or maximum value
- Check if a key exists

```cpp
while (root != nullptr) {
    // process
    root = root->left;   // fine, we do not need the original root later
}
```

## Use `current` when you need the original root later

| Situation                     | Why                                                                      |
| ----------------------------- | ------------------------------------------------------------------------ |
| Iterative insert in BST       | You must `return root` at the end, so the original root must not be lost |
| Iterative delete              | You need the root to return, and also a `parent` pointer                 |
| Two passes over the same tree | The second pass must start again from the top                            |
| Using the root after the loop | For example, comparing or printing from the top                          |

```cpp
Node* insert(Node* root, int key) {
    if (root == nullptr) return new Node(key);

    Node* current = root;            // walk with current, keep root safe
    while (true) {
        if (key < current->data) {
        if (current->left == nullptr) { current->left = new Node(key); break; }
            current = current->left;
        } else {
        if (current->right == nullptr) { current->right = new Node(key); break; }
            current = current->right;
        }
    }
    return root;                     // original root is still available
}
```

## Special case: reference parameter

If the function is written as `Node*& root`, then the pointer is **not** a copy. Moving `root` would change the caller's pointer and you would lose the tree. In this case, always use `current`.

## Quick check

- Is the function returning a value like `bool`, `int`? → `root` is usually fine.
- Is the function returning the tree (`Node*`) that you built or changed? → use `current`.

Using `current` is never wrong. It only costs one extra line. So if you are not sure, use `current`.

[[3. Floor and Ceil of BST]]