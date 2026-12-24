---

tags:

- dsa
- cpp
- queue
- circular-queue aliases:
- queue cpp
- circular queue
- FIFO queue

---
## Problem

Build a queue in C++. A queue follows **FIFO** (First In, First Out): the first element added is the first element removed.

## Logic Explanation

- We keep a fixed-size array and use it as a circle.
- `frontIndex` is the position of the oldest element.
- `currentSize` is how many elements are stored.
- **Enqueue:** the new element goes at position `(frontIndex + currentSize) % capacity`. The `%` makes the position wrap around to 0 when it passes the end of the array.
- **Dequeue:** move `frontIndex` forward by one (with wrap-around) and reduce `currentSize` by one.
- The queue is **empty** when `currentSize == 0` and **full** when `currentSize == capacity`.

Why circular? If we only moved `frontIndex` forward in a normal array, the freed space at the start would never be reused.

Related notes:

- [[Circular Queue - Rear Index Formula]] explains the `%` formula in detail.

## Operations and Complexity

|Operation|What it does|Time|
|---|---|---|
|`enqueue(value)`|add at the back|O(1)|
|`dequeue(removedValue)`|remove from the front|O(1)|
|`peek(frontValue)`|read the front without removing|O(1)|
|`isEmpty()`|check if there are no elements|O(1)|
|`isFull()`|check if there is no free space|O(1)|
|`size()`|number of elements|O(1)|

Space complexity is **O(capacity)**.

## Code

```cpp
#include <iostream>
using namespace std;

class CircularQueue {
private:
    int* data;          // array that stores the elements
    int capacity;       // maximum number of elements
    int frontIndex;     // index of the oldest element
    int currentSize;    // number of elements now in the queue

public:
    CircularQueue(int maxCapacity) {
        capacity = maxCapacity;
        data = new int[capacity];
        frontIndex = 0;
        currentSize = 0;
    }

    ~CircularQueue() {
        delete[] data;  // free the memory
    }

    // const means: these functions only read data, they do not change the object
    bool isEmpty() const { return currentSize == 0; }
    bool isFull() const { return currentSize == capacity; }
    int size() const { return currentSize; }

    // Add a value at the back. Returns false if the queue is full.
    bool enqueue(int value) {
        if (isFull()) {
            cout << "Queue is full, cannot add " << value << endl;
            return false;
        }
        int rearIndex = (frontIndex + currentSize) % capacity;  // wrap around
        data[rearIndex] = value;
        currentSize++;
        return true;
    }

    // Remove the value at the front. Returns false if the queue is empty.
    bool dequeue(int& removedValue) {
        if (isEmpty()) {
            cout << "Queue is empty, nothing to remove" << endl;
            return false;
        }
        removedValue = data[frontIndex];
        frontIndex = (frontIndex + 1) % capacity;  // move front forward
        currentSize--;
        return true;
    }

    // Read the front value without removing it.
    bool peek(int& frontValue) const {
        if (isEmpty()) {
            return false;
        }
        frontValue = data[frontIndex];
        return true;
    }
};

int main() {
    CircularQueue myQueue(3);
    int value;

    myQueue.enqueue(10);
    myQueue.enqueue(20);
    myQueue.enqueue(30);
    myQueue.enqueue(40);              // full, so this is rejected

    myQueue.dequeue(value);           // removes 10
    cout << "Removed: " << value << endl;

    myQueue.enqueue(40);              // now there is space (wraps to index 0)

    myQueue.peek(value);
    cout << "Front: " << value << endl;
    cout << "Size: " << myQueue.size() << endl;

    while (myQueue.dequeue(value)) {
        cout << "Removed: " << value << endl;
    }
    return 0;
}
```

## Dry Run

Sample input: capacity = 3. The array has indexes 0, 1, 2.

|Step|Operation|Position used|Array after|frontIndex|currentSize|
|---|---|---|---|---|---|
|1|enqueue(10)|(0+0)%3 = 0|[10, _, _]|0|1|
|2|enqueue(20)|(0+1)%3 = 1|[10, 20, _]|0|2|
|3|enqueue(30)|(0+2)%3 = 2|[10, 20, 30]|0|3|
|4|enqueue(40)|queue is full|no change|0|3|
|5|dequeue()|reads index 0, returns 10|[10, 20, 30] (index 0 is now free)|1|2|
|6|enqueue(40)|(1+2)%3 = 0 (wrap-around)|[40, 20, 30]|1|3|
|7|peek()|reads index 1, returns 20|no change|1|3|
|8|dequeue()|reads index 1, returns 20|no change|2|2|
|9|dequeue()|reads index 2, returns 30|no change|0|1|
|10|dequeue()|reads index 0, returns 40|no change|1|0|
|11|dequeue()|queue is empty|no change|1|0|

**Output:**

```
Queue is full, cannot add 40
Removed: 10
Front: 20
Size: 3
Removed: 20
Removed: 30
Removed: 40
Queue is empty, nothing to remove
```

Notice that 40 was stored at index 0, the space freed in step 5. This is the wrap-around, and the removal order (10, 20, 30, 40) matches the order of insertion, which is FIFO.

## What Does `const` Mean After a Function?

`bool isEmpty() const` is a promise that the function will not change any member variable of the object.

- The compiler gives an error if a `const` function tries to change data.
- A `const` object (or a `const CircularQueue&` parameter) can call only `const` functions.
- `enqueue` and `dequeue` change data, so they are not `const`.

## Shortcut for Interviews

C++ already provides a queue in the standard library:

```cpp
#include <queue>
using namespace std;

queue<int> numbers;
numbers.push(10);                   // enqueue
int frontValue = numbers.front();   // peek
numbers.pop();                      // dequeue (does not return the value)
bool noElements = numbers.empty();
```

## Key Points

- FIFO: first in, first out.
- Use `% capacity` so the indexes wrap around and freed space is reused.
- Always check `isFull()` before enqueue and `isEmpty()` before dequeue or peek.
- The destructor uses `delete[]` to free the array, so there is no memory leak.
- Common uses: BFS (breadth-first search), task scheduling, buffers.