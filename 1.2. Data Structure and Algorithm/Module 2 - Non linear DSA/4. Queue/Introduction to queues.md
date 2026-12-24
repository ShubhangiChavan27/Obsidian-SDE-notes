
A queue is a **linear data structure** that follows **FIFO** (First In, First Out). The first element added is the first removed, like a line of people waiting for service.


| Operation    | What it does                                  |
| ------------ | --------------------------------------------- |
| Enqueue      | Adds an element at the rear                   |
| Dequeue      | Removes the element at the front              |
| Peek (Front) | Returns the front element without removing it |
| IsEmpty      | Checks whether the queue is empty             |

## Types of queues

| Type                 | Key idea                                                      |
| -------------------- | ------------------------------------------------------------- |
| Simple (linear)      | Insert at the rear, remove from the front                     |
| Circular             | Last position connects to the first, so freed space is reused |
| Priority             | Elements are served by priority, not arrival order            |
| Deque (double-ended) | Insert and delete at both ends                                |

## Queue applications

- **Resource scheduling:** operating systems use queues to schedule tasks and manage processes.
- **Print spooling:** print jobs are processed in order.
- **Breadth-first search:** explores a graph level by level.
- **Buffering:** handles streaming data and network traffic.

## Practice problems on stacks and queues

1. **Balanced parentheses:** push opening brackets; each closing bracket must match the popped one, and the stack must end empty.
2. **Reverse a string:** push every character, then pop them all.
3. **Evaluate a postfix expression:** push operands; on an operator, pop two, apply it and push the result.
4. **Queue using two stacks:** push into one; to dequeue, pop from the other, refilling it only when empty.
5. **Stack using two queues:** after each push, rotate older elements behind the new one.
6. **Circular queue with an array:** move front and rear with `(i + 1) % capacity`, and keep a count to tell full from empty.