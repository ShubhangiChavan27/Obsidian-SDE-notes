---

tags:

- dsa
- cpp
- queue
- circular-queue aliases:
- rearIndex formula
- circular queue wrap-around

---
## Problem

Understand this line from the circular queue:

```cpp
int rearIndex = (frontIndex + currentSize) % capacity;
```

It finds the array position where the **next new element** should be placed.

## Logic Explanation

**Step 1: `frontIndex + currentSize`**

- `frontIndex` is where the oldest element sits.
- `currentSize` is how many elements are stored, one after another, starting from `frontIndex`.
- So the elements occupy positions `frontIndex`, `frontIndex + 1`, ..., `frontIndex + currentSize - 1`.
- The first free position is the next one: `frontIndex + currentSize`.

**Step 2: `% capacity`**

- The array only has positions `0` to `capacity - 1`.
- If `frontIndex + currentSize` reaches or passes `capacity`, it is outside the array.
- The remainder operator `%` brings it back to the start. For example, with capacity 5, position 5 becomes `5 % 5 = 0`, and position 6 becomes `6 % 5 = 1`.
- This is the **wrap-around** that makes the array behave like a circle.

**Why not keep a separate `rear` variable?** Both ways work. Using `frontIndex` and `currentSize` is simpler because it avoids mistakes when deciding if the queue is empty or full (with only `front` and `rear`, both cases can look the same).

## Code

```cpp
#include <iostream>
using namespace std;

int main() {
    int capacity = 5;
    int frontIndex = 3;     // oldest element is at index 3
    int currentSize = 2;    // elements are at index 3 and 4

    // Next free position: (3 + 2) % 5 = 5 % 5 = 0
    int rearIndex = (frontIndex + currentSize) % capacity;

    cout << "Next element goes to index: " << rearIndex << endl;
    return 0;
}
```

## Dry Run

Sample input: capacity = 5, frontIndex = 3, currentSize = 2.

Array state (indexes 0 to 4):

```
index:  0    1    2    3    4
value:  _    _    _   [A]  [B]
                       ^front
```

|Step|Calculation|Result|
|---|---|---|
|1|`frontIndex + currentSize`|3 + 2 = 5|
|2|Is 5 inside the array (0 to 4)?|No, it is outside|
|3|`5 % capacity`|5 % 5 = 0|
|4|`rearIndex`|0|

The new element is placed at index 0, which is free:

```
index: [C]   _    _   [A]  [B]
        ^new       ^front
```

**Output:**

```
Next element goes to index: 0
```

## More Examples (capacity = 5)

|frontIndex|currentSize|frontIndex + currentSize|% 5|rearIndex|Meaning|
|---|---|---|---|---|---|
|0|0|0|0|0|empty queue, first element at index 0|
|0|3|3|3|3|no wrap needed|
|2|3|5|0|0|wraps to start|
|4|2|6|1|1|wraps to index 1|
|3|4|7|2|2|wraps to index 2|

## Key Points

- `rearIndex` is the position of the **next free slot**, not the last stored element.
- The formula is only used after checking that the queue is **not full**. If it is full, the result would point to the oldest element and overwrite it.
- Time complexity is **O(1)**.