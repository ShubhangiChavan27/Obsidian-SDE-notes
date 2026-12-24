To delete a node from the middle without breaking the chain, you must isolate the target node, bypass it by updating the previous node's `next` pointer, and then free its memory.  

To delete a node from the middle, you need a pointer to the node **just before** the one you want to delete (let's call it `prev`), so you can bypass the target node and then safely free its memory.
### Code Implementation

```c++
// Function to delete a node by its value (or position)
void deleteNode(Node*& head, int targetVal) {
    if (head == nullptr) return; // List is empty

    // Case 1: If the node to be deleted is the head node
    if (head->data == targetVal) {
        Node* temp = head;     // Temporarily store head
        head = head->next;     // Move head to the next node
        delete temp;           // Free memory of old head
        return;
    }

    // Case 2: Deleting from the middle or tail
    Node* current = head;
    
    // Traverse until we find the node *before* the target
    while (current->next != nullptr && current->next->data != targetVal) {
        current = current->next;
    }

    // If the target value was not found in the list
    if (current->next == nullptr) {
        cout << "Value not found in the linked list." << endl;
        return;
    }

    // current->next is the node we want to delete
    Node* nodeToDelete = current->next; 

    // Bypass the node to be deleted
    current->next = nodeToDelete->next; 

    // Completely free the memory of the target node
    delete nodeToDelete;
}
```

### Step-by-Step Breakdown

1. **Find the Predecessor (`current`):** You traverse the list until `current->next` points to the exact node you want to delete.
    
2. **Isolate the Target:** Save `current->next` into a temporary pointer (`nodeToDelete`) so you don't lose its memory address.
    
3. **Bypass the Node:** Update `current->next` to point to `nodeToDelete->next`. This stitches the list back together, completely skipping over the target node.
    
4. **Free Memory:** Call `delete nodeToDelete;` to release the memory back to the heap and prevent memory leaks.