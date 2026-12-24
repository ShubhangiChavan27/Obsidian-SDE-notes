## Question

Why did we write `ListNode dummy(0)` and not `ListNode* dummy = new ListNode(0)`?

## Short Answer

Both work. The stack version is simpler and safer, because the compiler frees it for us. We use the heap version only when the dummy node must live after the function ends. This is rare.

## What is a dummy node

A dummy node is a helper node placed before the head of a list. It is not part of the answer. It removes the special case "the head must change", so one loop can handle every node. The real answer is always `dummy.next` (or `dummy->next`).

## Comparison

| | `ListNode dummy(0)` | `ListNode* dummy = new ListNode(0)` |
|---|---|---|
| Where it lives | Stack | Heap |
| Freed by | The compiler, when the function ends | You, with `delete dummy` |
| Access the next node | `dummy.next` | `dummy->next` |
| Pointer to it | `&dummy` | `dummy` |
| Risk | Returning its address by mistake | Memory leak if `delete` is forgotten |

## Why the stack version is preferred

- No `delete` is needed. Forgetting `delete` after `new` causes a memory leak.
- It is safe on every return path. With `new`, every `return` must free the dummy first. For example, in "Remove Nth Node From End", we had to write `delete dummy` before each return.
- There is no extra heap allocation, so it is a little faster.
- The dummy node is only a helper. It does not need to live after the function ends.

## Code: Stack Version

```cpp
ListNode dummy(0);
dummy.next = head;

ListNode* previous = &dummy;   // address of the stack object
ListNode* current = head;

while (current != nullptr) {
    ListNode* nextNode = current->next;   // save before any delete
    if (current->val == val) {
        previous->next = nextNode;
        delete current;
    } else {
        previous = current;
    }
    current = nextNode;
}

return dummy.next;   // head of the real list
```

## Code: Heap Version

```cpp
ListNode* dummy = new ListNode(0);
dummy->next = head;

ListNode* previous = dummy;
ListNode* current = head;

while (current != nullptr) {
    ListNode* nextNode = current->next;
    if (current->val == val) {
        previous->next = nextNode;
        delete current;
    } else {
        previous = current;
    }
    current = nextNode;
}

ListNode* newHead = dummy->next;   // save before deleting dummy
delete dummy;                      // we must free it ourselves
return newHead;
```

## Important Rules

- **Heap version:** save `dummy->next` in `newHead` before `delete dummy`. After the delete, reading `dummy->next` is not allowed.
- **Stack version:** never return `&dummy` or a pointer to the dummy node. It disappears when the function ends. Returning `dummy.next` is safe, because that is the head of the real list, and those nodes are on the heap.
- **Heap version:** if there are many `return` statements, free the dummy before each one.

## Dry Run (Memory View)

Input: `head = [3, 1]`, `val = 3`

| Step | Stack version | Heap version |
|------|---------------|--------------|
| 1 | `dummy` is created on the stack. `dummy.next = node 3` | `new` creates the dummy on the heap. `dummy->next = node 3` |
| 2 | `previous = &dummy` | `previous = dummy` |
| 3 | Node 3 matches. `previous->next = node 1`. Delete node 3 | Same |
| 4 | Node 1 does not match. `previous = node 1` | Same |
| 5 | Return `dummy.next` (node 1). The compiler frees `dummy` | Save `newHead = dummy->next` (node 1). `delete dummy`. Return `newHead` |

Result: **[1]**

## When to Use Which

- **Stack version:** use in most cases (merge two lists, remove elements, partition list).
- **Heap version:** use only if the dummy node must live after the function ends, which is rare.

## Interview Tip

Say this: "I use a dummy node on the stack, so I do not need to free it, and it handles the case where the head changes." This shows that you understand memory.
[[4. Remove Linked List Elements]]