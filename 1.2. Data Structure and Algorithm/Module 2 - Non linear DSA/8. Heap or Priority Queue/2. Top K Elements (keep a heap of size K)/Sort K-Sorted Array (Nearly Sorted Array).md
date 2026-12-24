
Related: [[Kth Largest and Kth Smallest Element]]

## Problem Statement

We are given an array `arr`. Each element is at most `k` positions away from its correct position in the sorted order.
Sort the array in place.

**Example 1**
```
- Input: arr = [2, 3, 1, 4], k = 2
- Output: [1, 2, 3, 4]
```

**Example 2**
```
- Input: arr = [7, 9, 14], k = 1
- Output: [7, 9, 14]
```

## Logic (Min Heap of Size K + 1)

1. Think about the **first position** of the sorted array. Its correct element is at most `k` positions away. So it must be among the first `k + 1` elements (index 0 to k).
2. The smallest of these `k + 1` elements is the correct element for position 0.
3. After we place it, the next position needs the smallest of the next `k + 1` elements. The window moves one step to the right.
4. A **min heap** gives the smallest element of the window quickly. So the heap holds a moving window of `k + 1` elements.

**Steps**
1. Create an empty min heap, and a variable `writeIndex = 0`.
2. For each element of the array:
   - Push it into the heap.
   - If the heap size is more than `k` (that means it has `k + 1` elements), take out the smallest element and write it at `arr[writeIndex]`. Then increase `writeIndex`.
3. When the array is finished, the heap still has up to `k` elements. Take them out one by one, and write them at `arr[writeIndex]`. They come in increasing order.

**Why is writing in the same array safe?**
When we write at `writeIndex`, we have already pushed the element `arr[i]`, and `writeIndex` is `i - k` at that time. So `writeIndex` is behind `i`, and the old value at that position is already inside the heap. No unread element is lost.

**Edge cases**
- `k = 0`: the array is already sorted. Each push is followed by an immediate pop, so the array does not change.
- `k` is greater than or equal to the size of the array: the heap holds all elements, and the final loop writes them in sorted order. The code still works.
- The array is already sorted: the result is the same array.

## Code (C++)

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

void sortKSortedArray(vector<int>& arr, int k) {
    // Min heap: the smallest element is always at the top
    priority_queue<int, vector<int>, greater<int>> minHeap;

    int writeIndex = 0;   // next position to fill in the sorted array

    for (int i = 0; i < (int)arr.size(); i++) {
        minHeap.push(arr[i]);

        // The heap now has k + 1 elements, so the smallest one is final
        if ((int)minHeap.size() > k) {
            arr[writeIndex] = minHeap.top();
            minHeap.pop();
            writeIndex++;
        }
    }

    // Empty the heap: the remaining elements come in increasing order
    while (!minHeap.empty()) {
        arr[writeIndex] = minHeap.top();
        minHeap.pop();
        writeIndex++;
    }
}

int main() {
    int n, k;
    cin >> n >> k;

    vector<int> arr(n);
    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    sortKSortedArray(arr, k);

    for (int value : arr) {
        cout << value << " ";
    }
    cout << endl;
    return 0;
}
```

## Dry Run

### Example 1: arr = [2, 3, 1, 4], k = 2

We write when the heap size is more than 2.

| i | Push | Heap after push (smallest first) | Size > 2? | Written | Array after |
|---|------|----------------------------------|-----------|---------|-------------|
| 0 | 2 | 2 | No | | [2, 3, 1, 4] |
| 1 | 3 | 2, 3 | No | | [2, 3, 1, 4] |
| 2 | 1 | 1, 2, 3 | Yes | arr[0] = 1 | [1, 3, 1, 4] |
| 3 | 4 | 2, 3, 4 | Yes | arr[1] = 2 | [1, 2, 1, 4] |

After the loop, the heap has 3, 4. We empty it:

| writeIndex | Top of heap | Array after |
|------------|-------------|-------------|
| 2 | 3 | [1, 2, 3, 4] |
| 3 | 4 | [1, 2, 3, 4] |

**Answer = [1, 2, 3, 4]**

The values in the middle of the table (like the second `1`) are old values. They are already inside the heap, so they are overwritten later.

### Example 2: arr = [7, 9, 14], k = 1

We write when the heap size is more than 1.

| i | Push | Heap after push | Size > 1? | Written | Array after |
|---|------|-----------------|-----------|---------|-------------|
| 0 | 7 | 7 | No | | [7, 9, 14] |
| 1 | 9 | 7, 9 | Yes | arr[0] = 7 | [7, 9, 14] |
| 2 | 14 | 9, 14 | Yes | arr[1] = 9 | [7, 9, 14] |

After the loop, the heap has 14. We write arr[2] = 14.

**Answer = [7, 9, 14]**

## Complexity

Let N be the size of the array.

- Time: O(N log K). Each element is pushed once and popped once. The heap size is at most K + 1, so each operation is O(log K).
- Space: O(K) for the heap.

## Other Methods

| Method | Time | Space | Note |
|--------|------|-------|------|
| Normal sort | O(N log N) | O(1) | Ignores the k-sorted property |
| Insertion sort | O(N * K) | O(1) | Each element moves at most K steps. Good only when K is very small |
| Min heap of size K + 1 (this note) | O(N log K) | O(K) | Best when K is much smaller than N |

## Key Points to Remember

- Pattern: "each element is near its correct position" means **min heap of size K + 1**.
- The window size is `k + 1`, not `k`. The element for position `i` can be `k` places ahead, so we need to see `k + 1` elements.
- Compare with the Kth Largest note: there the heap size is `k`, and here it is `k + 1`.
- Write at `writeIndex` and keep it separate from `i`. They are different because the heap delays the output.
- After the loop, empty the heap to place the last elements.
- When `k` is small, this is faster than normal sorting.