## Problem

Find any peak element in an array (an element strictly greater than both its neighbors). Treat positions outside the array as having a value of negative infinity. Must run in O(log n) time.

Example: Input: nums = [1,2,3,1] Output: 2 (value 3 is a peak)

## Bug Found

Your binary search logic (checking the slope at `mid` and moving toward the higher side) is correct in principle. But the search range is set up wrong:

```cpp
int start = 1;
int end = (n - 2);
```

This skips checking whether index 0 or index n-1 could themselves be peaks. Since positions outside the array count as negative infinity, the first or last element can absolutely be a peak — for example, in a strictly decreasing array like [3,2,1], index 0 is the peak, but your range never lets `mid` reach index 0.

This also breaks for small arrays:

- If n == 1, `end` becomes -1, the loop never runs, and you return -1 instead of 0.
- If n == 2, `end` becomes 0 and `start` is 1, so the loop never runs either.

Category note: this is the same family of bug as your earlier "==Loop Condition Excludes Boundary Value"== errors — the search range is narrowed before checking whether the answer could be sitting right at the boundary.

## Fix

Handle the small-size and ==boundary cases explicitly before doing binary search== on the middle section, the same way you did for the "Single Element in Sorted Array" problem.

## Corrected Code (with comments)

```cpp
class Peak {
public:
    int peak(vector<int> input) {
        int arraySize = input.size();

        // Edge case: only one element, it is trivially a peak
        if (arraySize == 1) return 0;

        // Edge case: index 0 is a peak (nums[-1] counts as -infinity)
        if (input[0] > input[1]) return 0;

        // Edge case: last index is a peak (nums[n] counts as -infinity)
        if (input[arraySize - 1] > input[arraySize - 2]) return arraySize - 1;

        // Binary search strictly between the two boundaries,
        // since those are already handled above
        int start = 1;
        int end = arraySize - 2;

        while (start <= end) {
            int mid = start + (end - start) / 2;

            // Check if mid is a peak
            if (input[mid - 1] < input[mid] && input[mid] > input[mid + 1]) {
                return mid;
            }

            // If mid is on an ascending slope, a peak must exist to the right
            if (input[mid - 1] < input[mid]) {
                start = mid + 1;
            } else {
                // Otherwise a peak must exist to the left (including mid itself)
                end = mid - 1;
            }
        }

        return -1; // Should never be reached given the problem's guarantees
    }
};
```

## Why This Works

Because the array is bounded by negative infinity on both sides, at least one peak is guaranteed to exist. Checking the two boundary elements first removes the only cases the middle binary search cannot reach on its own. After that, moving toward the side with the higher neighbor always keeps at least one peak inside the search range.

## Complexity

- Time: O(log n)
- Space: O(1)

## Verdict

Bug found: ==missing boundary edge case== checks before binary search, causing wrong or crashing results on arrays of size 1, size 2, or arrays where the peak sits at index 0 or the last index. Fixed by checking these cases explicitly first, same pattern as the earlier "Single Element in Sorted Array" solution. [[Single Element in Sorted Array]]

Yes, it works even when there are ==multiple peaks.==

The problem only asks you to return the index of _any one_ peak, not all of them. The algorithm never tries to find every peak — at each step, it just moves toward the side where a peak is guaranteed to exist (the side with the higher neighbor), and eventually lands on one valid peak.

For example, with `nums = [1, 2, 1, 3, 5, 6, 4]`, there are two peaks: index 1 (value 2) and index 5 (value 6). Depending on where the binary search happens to look first, it might return either 1 or 5. Both are correct answers, since the problem accepts any peak.