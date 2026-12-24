## Problem

Find the smallest index in a sorted array where the value is ==strictly greater than== `x`. If no such index exists, return the size of the array.

**Example 1** 
Input: n = 4,                  nums = [1, 2, 2, 3],                       x = 2 
Output: 3 
Explanation: Index 3 is the smallest index such that nums[3] > x.

## Logic

Since the array is sorted, we use binary search instead of checking every element one by one.

Steps:

1. Take two pointers, `low` and `high`, covering the whole array.
2. Take a variable `answer` and set it to the size of the array (default answer, used when no valid index is found).
3. Find the `mid` index.
4. If `nums[mid] > x`, this index could be our answer, so we save it in `answer` and move `high` to the left (`mid - 1`) to check if there is a smaller valid index.
5. If `nums[mid] <= x`, this index is not valid, so we move `low` to the right (`mid + 1`).
6. Repeat until `low` crosses `high`.
7. Return `answer`.

This runs in O(log n) time instead of O(n) for a plain loop.

Note: the only difference from lower bound is the comparison  lower bound uses `>=`, upper bound uses `>`.

## Code

```cpp
class Solution {
public:
    int upperBound(vector<int> &nums, int x) {
        int n = nums.size();
        int answer = n;      // default answer if no element is > x
        int low = 0;
        int high = n - 1;

        while (low <= high) {
            // overflow-safe mid calculation
            int mid = low + (high - low) / 2;

            if (nums[mid] > x) {
                // mid could be the answer, but check left side for a smaller index
                answer = mid;
                high = mid - 1;
            } else {
                // nums[mid] is not greater than x, search right side
                low = mid + 1;
            }
        }
        return answer;
    }
};
```

## Common Bug to Avoid

A common mistake is writing `answer = nums[mid];` instead of `answer = mid;`. This stores the value at that index instead of the index itself, which gives the wrong result on most inputs.

## Dry Run (Example 1)

nums = [1, 2, 2, 3], x = 2

|low|high|mid|nums[mid]|Action|answer|
|---|---|---|---|---|---|
|0|3|1|2|2 <= 2, move low right|4|
|2|3|2|2|2 <= 2, move low right|4|
|3|3|3|3|3 > 2, save answer, move high left|3|
|4|2|-|-|loop ends (low > high)|3|

Final answer: 3

## Complexity

- Time: O(log n)
- Space: O(1)