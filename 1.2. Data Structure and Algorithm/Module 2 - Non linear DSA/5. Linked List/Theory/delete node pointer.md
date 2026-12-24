# Deleting the Tail Node in a Linked List

> [!info] Memory Management & Pointers
> 
> When modifying a `[[Linked List]]`, properly freeing memory with `delete` while reassigning pointers like `[[node*]]` prevents memory leaks and dangling pointer errors.
> 
>   

## 1. The Core Mechanism

When you delete the tail node, the memory occupied by that node is completely deallocated. However, your pointer variables (`tail` and `temp`) are just variables holding memory addresses—they can be reassigned.

- **`delete tail;`**: Destroys the node in memory.
    
- **`tail = temp;`**: ==🟡Reassigns== the `tail` pointer to point to a different, still-valid node (typically the second-to-last node).
    
## 2. Safe Order of Operations

To avoid undefined behavior or segmentation faults, you must always **delete the node first**, then **reassign your pointers**, and finally **clear the new tail's `next` pointer**.

```c++
// Example: Safely removing the tail node from a singly linked list
void removeTail(node*& head) {
    if (head == nullptr) return; // List is already empty

    // Case: Only one node in the list
    if (head->next == nullptr) {
        delete head;
        head = nullptr;
        return;
    }

    // Find the second-to-last node
    node* temp = head;
    while (temp->next->next != nullptr) {
        temp = temp->next;
    }

    // At this point:
    // - temp points to the second-to-last node
    // - temp->next points to the tail node

    delete temp->next;     // 1. Completely free the old tail node's memory
    temp->next = nullptr;  // 2. Set the new tail's next pointer to null
}
```

```c++
node* temp = findSecondToLast(); // temp points to the node before tail
delete tail;                     // 1. Delete the old tail first
tail = temp;                     // 2. Point tail to the new spot
if (tail != nullptr) tail->next = nullptr; // Clean up the new tail's next pointer
```
## Summary of Pointer States

| **Step** | **Action**          | **Status of Old Tail Node** | **Status of tail/temp**                   |
| -------- | ------------------- | --------------------------- | ----------------------------------------- |
| 1        | `node* temp = ...;` | Intact                      | Both point to valid nodes                 |
| 2        | `delete tail;`      | **Deallocated / Destroyed** | `tail` becomes a dangling pointer briefly |
| 3        | `tail = temp;`      | **Deallocated / Destroyed** | `tail` now safely points to `temp`'s node |
