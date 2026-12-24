## Problem

Find the ==smallest index== in a sorted array where the ==value is greater than or equal to `x`==. If no such index exists, return the size of the array.

**Example 1** Input: nums = [1, 2, 2, 3], x = 2 Output: 1

**Example 2** Input: nums = [3, 5, 8, 15, 19], x = 9 Output: 3

## Logic

Since the array is sorted, we can use binary search instead of checking every element one by one. This makes the solution much faster than a plain loop.

Steps:

1. Take ==two pointers==, `low` and `high`, covering the whole array.
2. Take a variable `answer` and set it to the ==size== of the array (this is the ==default== answer, used when no valid index is found).
3. Find the `mid` index.
4. If `nums[mid] >= x`, this index could be our answer, so we save it in `answer` and move `high` to the left (`mid - 1`) to check if there is a smaller valid index.
5. If `nums[mid] < x`, this index is too small, so we move `low` to the right (`mid + 1`).
6. Repeat until `low` crosses `high`.
7. Return `answer`.

This runs in O(log n) time instead of O(n) for a plain loop.

## Code

```cpp
class Solution {
public:
    int lowerBound(vector<int> &nums, int x) {
        int n = nums.size();
        int answer = n;      // default answer if no element is >= x
        int low = 0;
        int high = n - 1;

        while (low <= high) {
            // overflow-safe mid calculation
            int mid = low + (high - low) / 2;

            if (nums[mid] >= x) {
        // mid could be the answer, but check left side for a smaller index
                answer = mid;
                high = mid - 1;
            } else {
                // nums[mid] is too small, search right side
                low = mid + 1;
            }
        }
        return answer;
    }
};
```

## Dry Run (Example 2)

nums = [3, 5, 8, 15, 19],                         x = 9

|low|high|mid|nums[mid]|Action|answer|
|---|---|---|---|---|---|
|0|4|2|8|8 < 9, move low right|5|
|3|4|3|15|15 >= 9, save answer, move high left|3|
|3|2|-|-|loop ends (low > high)|3|

Final answer: 3

## Complexity

- Time: O(log n)
- Space: O(1)