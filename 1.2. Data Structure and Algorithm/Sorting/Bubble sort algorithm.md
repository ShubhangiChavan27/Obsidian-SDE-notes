### Problem

Sort an array in ascending order using the bubble sort algorithm.

**Example**

Input: arr[] = [4, 1, 3, 9, 7] Output: [1, 3, 4, 7, 9]

---
### Logic Explanation

Bubble sort works by repeatedly going through the array and ==swapping adjacent elements== if they are in the wrong order. ==After each full pass==, the ==largest unsorted element moves to its correct position at the end== of the array.

Two loops are needed, and they must use different loop variables:

- **Outer loop (`i`)**: controls the number of passes. At most `n - 1` passes are needed.
- **Inner loop (`j`)**: compares each pair of adjacent elements and swaps them if the left one is greater than the right one.

Two optimizations make it efficient:

1. **Shrinking range**: after each pass, the last `i` elements are already in their final sorted position, so the inner loop only needs to check up to `n - 1 - i`.
2. **Early exit flag**: a boolean flag (`swapFlag`) tracks whether any swap happened during a pass. This flag must be ==checked _after_ the inner loop finishes==, not during it. If no swaps happened in a full pass, the array is already sorted, and the outer loop can stop early.

---
### Common Mistakes to Avoid

- Variable name shadowing: Using the ==same variable name (like `i`) for both loops==. This causes the inner loop to hide the outer loop's variable, so the range never shrinks correctly.
- ==Checking the early exit flag inside the inner loop== instead of after it. This can cause the loop to break too soon, before a full pass has been completed.
- Missing the outer loop entirely, which means only one pass runs and the array may not be fully sorted.

---
### Code

```cpp
class Solution {
  public:
    void bubbleSort(vector<int>& arr) {
        int n = arr.size();

        // Outer loop: controls the number of passes
        for (int i = 0; i < n - 1; i++) {

            bool swapFlag = false; // tracks if any swap happened in this pass

            // Inner loop: uses 'j', a different variable than the outer loop's 'i'
            // Range shrinks by 'i' each pass, since the end is already sorted
            for (int j = 0; j < n - 1 - i; j++) {
                if (arr[j] > arr[j + 1]) {
                    swap(arr[j], arr[j + 1]);
                    swapFlag = true;
                }
            }

            // Check AFTER the full inner loop finishes, not during it
            if (!swapFlag) {
                break;
            }
        }
    }
};
```

---
### Trace Through Example

arr = [4, 1, 3, 9, 7]

**Pass 1 (i = 0, j goes from 0 to 3):**

- Compare 4, 1 → swap → [1, 4, 3, 9, 7]
- Compare 4, 3 → swap → [1, 3, 4, 9, 7]
- Compare 4, 9 → no swap
- Compare 9, 7 → swap → [1, 3, 4, 7, 9]
- swapFlag = true, continue

**Pass 2 (i = 1, j goes from 0 to 2):**

- Compare 1, 3 → no swap
- Compare 3, 4 → no swap
- Compare 4, 7 → no swap
- swapFlag = false → break early

Final output: [1, 3, 4, 7, 9]

---
### Complexity

- **Time Complexity**: O(n^2) in the worst case, O(n) in the best case (already sorted array, due to early exit)
- **Space Complexity**: O(1), sorting is done in place