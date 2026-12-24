---

tags:

- dsa
- cpp
- stack
- queue aliases:
- stack using queue
- implement stack using queue

---
## Problem

Implement a stack that grows dynamically, using the **queue** data structure. It must support:

|Query|Operation|Behaviour|
|---|---|---|
|`1 x`|`push(x)`|insert x at the top of the stack|
|`2`|`pop()`|remove the top element; if the stack is empty, do nothing|
|`3`|`top()`|return the top element; if the stack is empty, return -1|
|`4`|`size()`|return the number of elements in the stack|

Example:

```
Input:  q = 6, queries = [[1, 5], [1, 3], [1, 4], [3], [2], [4]]
Output: [4, 2]
```

## Logic Explanation

- A stack is **LIFO** (last in, first out). A queue is **FIFO** (first in, first out). So the order must be reversed.
- We use **one queue**, and we keep the **top of the stack at the front of the queue**.
- Because the top is always at the front:
    - `top()` is just `front()`.
    - `pop()` is just removing the front element.
- The work is done in `push(x)`:
    1. Remember how many elements are in the queue (`sizeBefore`).
    2. Add `x` at the back of the queue. Now `x` is last, but it must be first.
    3. Take the front element and move it to the back. Repeat this `sizeBefore` times.
    4. After this rotation, all the old elements are behind `x`, so `x` is at the front.
- The queue is a `std::queue`, which grows dynamically, so there is no fixed capacity.

Why rotate exactly `sizeBefore` times? Only the old elements must move behind `x`. Moving `x` as well would put it back at the end.

## Complexity

|Operation|Time|
|---|---|
|`push(x)`|O(n) because of the rotation|
|`pop()`|O(1)|
|`top()`|O(1)|
|`size()`|O(1)|

Space complexity is O(n) for the n stored elements.

## Code

```cpp
#include <iostream>
#include <queue>
using namespace std;

class MyStack {
private:
    queue<int> elements;   // front of this queue = top of the stack

public:
    // Insert x at the top of the stack
    void push(int x) {
        int sizeBefore = elements.size();   // number of old elements
        elements.push(x);                   // x goes to the back for now

        // Move every old element from the front to the back,
        // so that x ends up at the front
        for (int i = 0; i < sizeBefore; i++) {
            elements.push(elements.front());
            elements.pop();
        }
    }

    // Remove the top element; do nothing if the stack is empty
    void pop() {
        if (!elements.empty()) {
            elements.pop();
        }
    }

    // Return the top element, or -1 if the stack is empty
    int top() {
        if (elements.empty()) {
            return -1;
        }
        return elements.front();
    }

    // Return the number of elements in the stack
    int size() {
        return elements.size();
    }
};

// Small driver to test the example
int main() {
    MyStack stack;

    stack.push(5);
    stack.push(3);
    stack.push(4);
    cout << stack.top() << endl;    // 4
    stack.pop();
    cout << stack.size() << endl;   // 2

    return 0;
}
```

## Dry Run

Sample input: `[[1, 5], [1, 3], [1, 4], [3], [2], [4]]`

The queue is written from **front to back**. The front is the top of the stack.

|Step|Query|Work done|Queue after|Result|
|---|---|---|---|---|
|1|`push(5)`|sizeBefore = 0, add 5, no rotation|[5]|none|
|2|`push(3)`|sizeBefore = 1, add 3 gives [5, 3]; rotate once: move 5 to back|[3, 5]|none|
|3|`push(4)`|sizeBefore = 2, add 4 gives [3, 5, 4]; rotate twice: move 3 gives [5, 4, 3], move 5 gives [4, 3, 5]|[4, 3, 5]|none|
|4|`top()`|return front|[4, 3, 5]|**4**|
|5|`pop()`|remove front (4)|[3, 5]|none|
|6|`size()`|count elements|[3, 5]|**2**|

**Output:**

```
[4, 2]
```

The stack order is now 3 on top and 5 below, which is correct: 4 was removed, then 3 was the most recent push.

## Edge Cases

- `pop()` on an empty stack: the `if` check means nothing happens.
- `top()` on an empty stack: returns -1.
- `size()` on an empty stack: returns 0.

## Alternative Approach

Make `push` O(1) and move the work to `pop`:

- `push(x)`: just add x to the back of the queue.
- `pop()`: move all elements except the last one from the front to the back, then remove the last one.
- `top()`: needs a separate variable that stores the most recently pushed value.

This is also correct, but it needs the extra variable and makes `pop` O(n). The version above is simpler.

## Key Points

- One queue is enough. Keep the top of the stack at the front.
- Rotate only the old elements (`sizeBefore` times) after adding the new one.
- `top`, `pop` and `size` are O(1); only `push` is O(n).

# Push Logic in Stack using Queue

```
tags: #dsa #cpp #stack #queue
```

## Problem

Understand this code from `push(x)`:

```cpp
int sizeBefore = elements.size();   // number of old elements
elements.push(x);                   // x goes to the back for now

for (int i = 0; i < sizeBefore; i++) {
    elements.push(elements.front());
    elements.pop();
}
```

The goal is to make the **newest element the first one in the queue**, because the front of the queue is the top of the stack.

## Logic Explanation

**Line 1: `int sizeBefore = elements.size();`**

- This saves how many elements are in the queue **before** adding x.
- It must be saved first. After `elements.push(x)`, the size is one more, and the loop would run one time too many.

**Line 2: `elements.push(x);`**

- A queue can only add at the back, so x goes to the back.
- But x is the newest element, so in a stack it must be on top. Here it is in the wrong place.

**Loop: `elements.push(elements.front()); elements.pop();`**

- `elements.front()` reads the first element.
- `elements.push(...)` adds a copy of it at the back.
- `elements.pop()` removes the original from the front.
- Together, these two steps **move the front element to the back**.
- We repeat this `sizeBefore` times. That moves every **old** element behind x, one by one, in the same order as before.
- After the loop, x is at the front. The old elements are behind it, still in their correct stack order.

**Why exactly `sizeBefore` times?**

- There are `sizeBefore` old elements, and only they need to move.
- If we ran the loop one more time, x itself would move to the back, and we would be back to the wrong order.

## Code Example

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    queue<int> elements;
    elements.push(5);
    elements.push(3);       // queue is now [5, 3] (front to back)

    int x = 4;              // the new value to push
    int sizeBefore = elements.size();   // 2
    elements.push(x);       // [5, 3, 4]

    for (int i = 0; i < sizeBefore; i++) {
        elements.push(elements.front());
        elements.pop();
    }

    cout << "Front (top of stack): " << elements.front() << endl;
    return 0;
}
```

## Dry Run

Sample input: the queue is `[5, 3]` (front to back) and we call `push(4)`.

|Step|Action|Queue after (front to back)|
|---|---|---|
|1|`sizeBefore = elements.size()`|[5, 3], sizeBefore = 2|
|2|`elements.push(4)`|[5, 3, 4]|
|3|Loop i = 0: copy front (5) to back, remove front|[3, 4, 5]|
|4|Loop i = 1: copy front (3) to back, remove front|[4, 5, 3]|
|5|Loop ends because i = 2 is not less than 2|[4, 5, 3]|

**Output:**

```
Front (top of stack): 4
```

Check: the queue is now `[4, 5, 3]`, so the top of the stack is 4. After popping 4, the next top would be 5. The earlier stack had 3 on top and 5 below, so the order should be 3 then 5.

The order here is [4, 5, 3], which does not match. Let me look at the starting queue again. Your original example pushed 5, then 3, so the correct starting queue before `push(4)` is `[3, 5]` (3 on top), not `[5, 3]`. I used the wrong starting queue in the table above. Here is the correct dry run:

|Step|Action|Queue after (front to back)|
|---|---|---|
|1|`sizeBefore = elements.size()`|[3, 5], sizeBefore = 2|
|2|`elements.push(4)`|[3, 5, 4]|
|3|Loop i = 0: move front (3) to back|[5, 4, 3]|
|4|Loop i = 1: move front (5) to back|[4, 3, 5]|
|5|Loop ends|[4, 3, 5]|

**Output:**

```
Front (top of stack): 4
```

Now the order is correct: 4 on top, then 3, then 5. This is the same result as in the Obsidian note "Stack using Queue".

In the code example above, change the first two pushes to `elements.push(3); elements.push(5);` so that the starting queue is `[3, 5]`.

## Key Points

- Save the size **before** pushing x.
- Moving the front to the back, `sizeBefore` times, puts all old elements behind x.
- The order of the old elements does not change; they only rotate around.
- The front of the queue is always the top of the stack.