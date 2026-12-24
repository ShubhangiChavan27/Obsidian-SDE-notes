## Problem Summary

Choose a subsequence of `nums`. Its alternating sum adds the elements at even positions and subtracts the elements at odd positions (positions are counted inside the subsequence). Return the maximum possible alternating sum.

## Logic Explanation

We go through the array once and keep two values:

- `sumAfterAdd`: the best alternating sum when the last chosen element was **added** (the subsequence has odd length).
- `sumAfterSubtract`: the best alternating sum when the last chosen element was **subtracted** (the subsequence has even length; an empty subsequence counts as 0).

For each number `num`, there are two updates:

1. End with an added element: keep the old `sumAfterAdd`, or take `sumAfterSubtract + num`.
2. End with a subtracted element: keep the old `sumAfterSubtract`, or take `sumAfterAdd - num`.

Both new values must use the **old** values, so we store them in temporary variables first.

The answer is `sumAfterAdd`. A subsequence that ends with a subtracted element is never better than the same subsequence without that last element.

We use `long long` because the sum can become large.

## C++ Code

```cpp
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    long long maxAlternatingSum(vector<int>& nums) {
        // Best sum when the last chosen element is added (odd length)
        long long sumAfterAdd = 0;
        // Best sum when the last chosen element is subtracted (even length)
        long long sumAfterSubtract = 0;

        for (int num : nums) {
            // Calculate both new values from the old values
            long long newSumAfterAdd = max(sumAfterAdd, sumAfterSubtract + num);
            long long newSumAfterSubtract = max(sumAfterSubtract, sumAfterAdd - num);

            sumAfterAdd = newSumAfterAdd;
            sumAfterSubtract = newSumAfterSubtract;
        }

        // The best answer always ends with an added element
        return sumAfterAdd;
    }
};
```

## Dry Run

Sample input: `nums = [4, 2, 5, 3]`

Start: `sumAfterAdd = 0`, `sumAfterSubtract = 0`

| Step | num | new sumAfterAdd = max(old add, old subtract + num) | new sumAfterSubtract = max(old subtract, old add - num) |
|------|-----|-----------------------------------------------------|----------------------------------------------------------|
| 1 | 4 | max(0, 0 + 4) = 4 | max(0, 0 - 4) = 0 |
| 2 | 2 | max(4, 0 + 2) = 4 | max(0, 4 - 2) = 2 |
| 3 | 5 | max(4, 2 + 5) = 7 | max(2, 4 - 5) = 2 |
| 4 | 3 | max(7, 2 + 3) = 7 | max(2, 7 - 3) = 4 |

Final answer: `sumAfterAdd = 7`, which is the subsequence `[4, 2, 5]`: (4 + 5) - 2 = 7.

Second sample: `nums = [5, 6, 7, 8]`

| Step | num | sumAfterAdd | sumAfterSubtract |
|------|-----|-------------|------------------|
| 1 | 5 | max(0, 0 + 5) = 5 | max(0, 0 - 5) = 0 |
| 2 | 6 | max(5, 0 + 6) = 6 | max(0, 5 - 6) = 0 |
| 3 | 7 | max(6, 0 + 7) = 7 | max(0, 6 - 7) = 0 |
| 4 | 8 | max(7, 0 + 8) = 8 | max(0, 7 - 8) = 0 |

Final answer: `8`, which is the subsequence `[8]`.

## Complexity

- Time: O(n), one pass through the array.
- Space: O(1), only two variables.

## Key Idea

This is a small dynamic programming problem with two states. Each element can be added, subtracted, or skipped, and we keep the best result for each state.