## Problem Summary

Choose a **subarray** (a continuous part of the array). Its alternating sum is `nums[i] - nums[i+1] + nums[i+2] - ...`, so the first element is always added, the second is subtracted, and so on. Return the maximum alternating sum of any non-empty subarray.

**Difference from 1911 (Maximum Alternating Subsequence Sum):** In 1911, we choose a _subsequence_ (skipping elements is allowed). Here, we choose a _subarray_, so elements must be next to each other. That is why this problem is solved with a Kadane-style approach instead of a free-choice DP.

## Connection to Kadane's Algorithm

Kadane's algorithm (maximum subarray sum, plain version):

```cpp
currentSum = max(num, currentSum + num);   // start new, or continue
maxSum = max(maxSum, currentSum);
```

This works with **one** variable because every number is added with the same sign.

In this problem, the sign of a number depends on the sign of the number before it in the subarray (they must alternate). One variable can't remember "what sign comes next," so we split it into two:

- `sumEndAdd`: best sum of a subarray ending at this index, where the last element has the **+** sign. This plays the role of Kadane's `currentSum`.
- `sumEndSubtract`: best sum of a subarray ending at this index, where the last element has the **-** sign.

||Kadane|This problem|
|---|---|---|
|Start new|`num`|`num` (only allowed for the **+** state)|
|Continue|`currentSum + num`|+ state continues from old **-** state;                                - state continues from old **+** state|
|Track best|`maxSum = max(maxSum, currentSum)`|`maxSum = max(maxSum, sumEndAdd, sumEndSubtract)`|

## Logic Explanation

For a new number `num`, at each step we compute **new** values using the **old** values (from the previous index):

1. `sumEndAdd = max(num, sumEndSubtract_old + num)` The current number gets the **+** sign. For the signs to ==alternate, the number right before it must have had the **-** sign== — so we extend from the old `sumEndSubtract`. We also compare with starting fresh at `num` alone, in case the old subtract value is too small (negative) to be worth extending.
    
2. `sumEndSubtract = sumEndAdd_old - num` The current number gets the **-** sign. For the signs to alternate, the number right before it must have had the **+** sign — so we extend from the old `sumEndAdd`. There is no "start new" option here.
    
3. `maxSum = max(maxSum, sumEndAdd, sumEndSubtract)` The best subarray so far might end with a **+** or a **-** element, so we check both. `maxSum` keeps the best value from _all_ indices seen so far, not just the current one — that's why the old `maxSum` is inside the comparison.

### Why does `sumEndSubtract` have no "start new" option?

A subarray's alternating sum is always written as `+, -, +, -, ...`. The very ==first element of any subarray must get the **+** sign== — that is fixed by the problem's own definition. So a subarray can never start with a **-** sign; a "-" element can only appear after a "+" element. That's why `sumEndSubtract` can only be built by extending `sumEndAdd`, never by starting fresh.

We initialize `sumEndSubtract` to a very small number (`NO_VALUE`) at the start, since no valid subarray exists yet in that state.

## C++ Code

```cpp
#include <vector>
#include <algorithm>
#include <climits>
using namespace std;

class Solution {
public:
    long long maximumAlternatingSubarraySum(vector<int>& nums) {
        // A very small value that means "no valid subarray in this state"
        const long long NO_VALUE = LLONG_MIN / 2;

        // Best sum of a subarray ending at the current index, last element added
        long long sumEndAdd = nums[0];
        // Best sum of a subarray ending at the current index, last element subtracted
        long long sumEndSubtract = NO_VALUE;

        // Best answer found so far
        long long maxSum = nums[0];

        for (int i = 1; i < nums.size(); i++) {
            int num = nums[i];

            // Calculate both new values from the old values
            long long newSumEndAdd = max((long long)num, sumEndSubtract + num);
            long long newSumEndSubtract = sumEndAdd - num;

            sumEndAdd = newSumEndAdd;
            sumEndSubtract = newSumEndSubtract;

            // The best subarray can end with an added or a subtracted element
            maxSum = max(maxSum, max(sumEndAdd, sumEndSubtract));
        }

        return maxSum;
    }
};
```

## Dry Run 1: nums = [3, -1, 1, 2]

Start (index 0): `sumEndAdd = 3`, `sumEndSubtract = none`, `maxSum = 3`

|Index|num|sumEndAdd|sumEndSubtract|maxSum|
|---|---|---|---|---|
|1|-1|max(-1, none) = -1|3 - (-1) = 4|max(3, -1, 4) = 4|
|2|1|max(1, 4 + 1) = 5|-1 - 1 = -2|max(4, 5, -2) = 5|
|3|2|max(2, -2 + 2) = 2|5 - 2 = 3|max(5, 2, 3) = 5|

**Answer: 5**, from the subarray `[3, -1, 1]`: 3 - (-1) + 1 = 5.

## Dry Run 2: nums = [7, -4, 3, -1, 5] (full array wins)

Start (index 0): `sumEndAdd = 7`, `sumEndSubtract = none`, `maxSum = 7`

|Index|num|sumEndAdd|sumEndSubtract|maxSum|
|---|---|---|---|---|
|1|-4|max(-4, none) = -4|7 - (-4) = 11|max(7, -4, 11) = 11|
|2|3|max(3, 11 + 3) = 14|-4 - 3 = -7|max(11, 14, -7) = 14|
|3|-1|max(-1, -7 + -1) = -1|14 - (-1) = 15|max(14, -1, 15) = 15|
|4|5|max(5, 15 + 5) = 20|-1 - 5 = -6|max(15, 20, -6) = 20|

**Answer: 20**. Direct check on the whole array: 7 - (-4) + 3 - (-1) + 5 = 7 + 4 + 3 + 1 + 5 = 20. Here the best subarray is the entire array.

## Common Mistake to Avoid

When calculating the new `sumEndAdd` and new `sumEndSubtract`, ==always use the **old** (previous index's) values== for both formulas — not a value you already updated in the same step. Update both formulas first using temporary/old values, then assign them together. Mixing this up (using the just-updated `sumEndAdd` while still computing `sumEndSubtract` in the same step) is the most common bug in this pattern.

## Complexity

- Time: O(n), one pass through the array.
- Space: O(1), only a few variables.

## Key Idea

This is Kadane's algorithm with two states (last element added or subtracted), because the sign of each element depends on the sign of the element before it. The "+" state can start fresh; the "-" state can only extend a "+" state, since every subarray must begin with a "+" sign.

## Related Notes

- 1911. Maximum Alternating Subsequence Sum (subsequence version — skipping elements is allowed, no continuity requirement)