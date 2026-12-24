
Related: [[Minimum Cost of Ropes]]
## Problem Statement

We are given an array `stones`, where `stones[i]` is the weight of the ith stone.
In each turn, we take the **two heaviest stones** and smash them together. Let their weights be `x` and `y`, with `x <= y`.

- If `x == y`, both stones are destroyed.
- If `x != y`, the stone `x` is destroyed, and the stone `y` gets the new weight `y - x`.

At the end, at most one stone is left.
Return the weight of the last stone. If no stone is left, return `0`.

**Example 1**
```
- Input: stones = [2, 7, 4, 1, 8, 1]
- Output: 1
```

**Example 2**
```
- Input: stones = [1]
- Output: 1
```

## Logic (Max Heap)

1. In every turn we need the **two heaviest stones**.
2. After a smash, a new stone (`y - x`) may be created. This new stone must go back among the other stones, and the next turn again needs the two heaviest stones.
3. A **max heap** gives the heaviest stone quickly, and it also allows fast insertion of the new stone. Sorting the array again after every smash would be slow.

**Steps**

1. Put all stones in a max heap.
2. While the heap has more than one stone:
   - Take out the heaviest stone (`first`).
   - Take out the second heaviest stone (`second`).
   - If `first != second`, push `first - second` back into the heap.
   - If they are equal, push nothing. Both stones are destroyed.
3. After the loop:
   - If the heap is empty, return `0`.
   - Otherwise, return the top of the heap. It is the last stone.

**Edge cases**

- One stone only: the loop does not run, and the answer is that stone.
- All stones destroyed (example: [3, 3]): the heap is empty, so return `0`.
- The first stone taken out is always greater than or equal to the second one, because it is a max heap. So `first - second` is never negative.

## Code (C++)

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

int lastStoneWeight(vector<int>& stones) {
    // Max heap (default in C++): the heaviest stone is always on top
    priority_queue<int> maxHeap(stones.begin(), stones.end());

    // Continue while at least two stones are left
    while (maxHeap.size() > 1) {
        // Take the two heaviest stones
        int heaviest = maxHeap.top();
        maxHeap.pop();
        int secondHeaviest = maxHeap.top();
        maxHeap.pop();

        // If the weights are different, the remaining part goes back
        if (heaviest != secondHeaviest) {
            maxHeap.push(heaviest - secondHeaviest);
        }
        // If the weights are equal, both stones are destroyed
    }

    // No stone left means the answer is 0
    if (maxHeap.empty()) {
        return 0;
    }

    // One stone is left
    return maxHeap.top();
}

int main() {
    int n;
    cin >> n;

    vector<int> stones(n);
    for (int i = 0; i < n; i++) {
        cin >> stones[i];
    }

    cout << lastStoneWeight(stones) << endl;
    return 0;
}
```

## Dry Run

### Example 1: stones = [2, 7, 4, 1, 8, 1]

Heap at the start (largest first): 8, 7, 4, 2, 1, 1

| Turn | Two heaviest | Equal? | Pushed back | Heap after (largest first) |
|------|--------------|--------|-------------|----------------------------|
| 1 | 8 and 7 | No | 8 - 7 = 1 | 4, 2, 1, 1, 1 |
| 2 | 4 and 2 | No | 4 - 2 = 2 | 2, 1, 1, 1 |
| 3 | 2 and 1 | No | 2 - 1 = 1 | 1, 1, 1 |
| 4 | 1 and 1 | Yes | nothing | 1 |

Only one stone is left, so the loop stops. **Answer = 1**.

### Example 2: stones = [1]

The heap has only one stone, so the loop does not run. The heap is not empty, so we return the top. **Answer = 1**.

### Extra check: stones = [3, 3]

| Turn | Two heaviest | Equal? | Pushed back | Heap after |
|------|--------------|--------|-------------|------------|
| 1 | 3 and 3 | Yes | nothing | empty |

The heap is empty, so **Answer = 0**.

## Complexity

Let N be the number of stones.

- Time: O(N log N). Building the heap takes O(N). Each turn removes two stones and adds at most one, so there are at most N turns. Each turn has heap operations of O(log N).
- Space: O(N) for the heap.

## Other Methods

| Method | Time | Note |
|--------|------|------|
| Sort the array again after every smash | O(N^2 log N) | Simple, but slow |
| Insert the new stone in the correct place of a sorted array | O(N^2) | Shifting elements is slow |
| Max heap (this note) | O(N log N) | Best common answer |

## Key Points to Remember

- Pattern: "repeatedly take the largest items, and put a new item back" means **max heap**.
- This is the opposite of Minimum Cost of Ropes. There we take the two **smallest** items with a **min heap**. Here we take the two **largest** items with a **max heap**.
- `priority_queue<int>` is a max heap by default, so no comparator is needed.
- Push back only when the two weights are different.
- Check `empty()` before reading `top()` at the end, to handle the case where all stones are destroyed.