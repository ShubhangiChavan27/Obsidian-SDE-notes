Folder: 10. Dynamic Programming > 5. Pairing and Partition or Subset-Sum Style DP

## Problem

Given an array `arr` of `n` integers and an integer `K`, count the number of subsets that have a sum equal to `K`. Return the result modulo (10^9 + 7).

**Example 1**

- Input: `arr = [2, 3, 5, 16, 8, 10]`, `K = 10`
- Output: `3`
- Explanation: the subsets are [2, 8], [10], and [2, 3, 5].

**Example 2**

- Input: `arr = [1, 2, 3, 4, 5]`, `K = 5`
- Output: `3`
- Explanation: the subsets are [5], [2, 3], and [1, 4].

## Logic explanation

This is the same pick or skip idea as Subset Sum Equals Target. The only change is that we **count** the ways instead of checking true or false.

For each element, we have two choices:

- **Skip it:** the remaining sum does not change. The number of ways is `countWays[index + 1][remaining]`.
- **Pick it:** the remaining sum becomes smaller by `arr[index]`. The number of ways is `countWays[index + 1][remaining - arr[index]]`. This is allowed only if `arr[index] <= remaining`.

The two choices give different subsets, so we **add** the two counts (in Subset Sum we used OR).

**Table meaning:** `countWays[index][remaining]` is the number of subsets of `arr[index..end]` with sum equal to `remaining`.

**Base case**

- `countWays[length][0] = 1`: with no elements left, the empty subset gives sum 0. That is one way.
- `countWays[length][remaining] = 0` for `remaining > 0`: no way to make a positive sum from no elements.

**Order of filling**

- `countWays[index]` needs `countWays[index + 1]`, so we fill from `length - 1` down to `0`.
- The answer is `countWays[0][K]`.

**Modulo**

- The counts can be very large, so we take modulo (10^9 + 7) after every addition.
- Both counts are smaller than the modulo, so their sum is at most about 2 x 10^9. This fits in `int`.

**Zeros in the array**

- Here the loop for `remaining` starts from 0 (not from 1). So an element with value 0 is handled correctly: it can be picked or skipped, which doubles the count.

## Code

```cpp
class Solution {
public:
    int perfectSum(vector<int>& arr, int K) {
        const int MOD = 1000000007;
        int length = arr.size();

        // countWays[index][remaining] = number of subsets of arr[index..end]
        // with sum equal to remaining. All values start as 0.
        vector<vector<int>> countWays(length + 1, vector<int>(K + 1, 0));

        // Base case: no elements left, sum 0 can be made in exactly one way
        countWays[length][0] = 1;

        // Fill the table from the last index to the first index
        for (int index = length - 1; index >= 0; index--) {
            for (int remaining = 0; remaining <= K; remaining++) {
                // Choice 1: skip this element
                int skipCurrent = countWays[index + 1][remaining];

    // Choice 2: pick this element (only if it is not larger than remaining)
                int pickCurrent = 0;
                if (arr[index] <= remaining) {
                    pickCurrent = countWays[index + 1][remaining - arr[index]];
                }

                // Add both counts and keep the value inside the modulo
                countWays[index][remaining] = (pickCurrent + skipCurrent) % MOD;
            }
        }

        // Answer for the whole array and the full sum K
        return countWays[0][K];
    }
};
```

## Complexity

|Type|Value|
|---|---|
|Time|O(length x K)|
|Space|O(length x K)|

## Dry run

Input: `arr = [1, 2, 3, 4, 5]`, `K = 5`, so `length = 5`.

The table has 6 rows (index 0 to 5) and 6 columns (remaining 0 to 5).

|index|element|rem 0|rem 1|rem 2|rem 3|rem 4|rem 5|
|---|---|---|---|---|---|---|---|
|5|none|1|0|0|0|0|0|
|4|5|1|0|0|0|0|1|
|3|4|1|0|0|0|1|1|
|2|3|1|0|0|1|1|1|
|1|2|1|0|1|1|1|2|
|0|1|1|1|1|2|2|3|

How each row is built (new value = skip + pick, where skip is the same column in the row below, and pick is the column `remaining - element` in the row below):

- **Row 4 (element 5):** only `rem 5` changes. Skip = 0, pick = row 5 at rem 0 = 1. Result: 1.
- **Row 3 (element 4):** `rem 4` = 0 + row 4 at rem 0 = 1. `rem 5` = 1 + row 4 at rem 1 = 1 + 0 = 1.
- **Row 2 (element 3):** `rem 3` = 0 + row 3 at rem 0 = 1. `rem 4` = 1 + row 3 at rem 1 = 1. `rem 5` = 1 + row 3 at rem 2 = 1.
- **Row 1 (element 2):** `rem 2` = 0 + row 2 at rem 0 = 1. `rem 3` = 1 + row 2 at rem 1 = 1. `rem 4` = 1 + row 2 at rem 2 = 1. `rem 5` = 1 + row 2 at rem 3 = 1 + 1 = 2.
- **Row 0 (element 1):** `rem 1` = 0 + row 1 at rem 0 = 1. `rem 2` = 1 + row 1 at rem 1 = 1. `rem 3` = 1 + row 1 at rem 2 = 2. `rem 4` = 1 + row 1 at rem 3 = 2. `rem 5` = 2 + row 1 at rem 4 = 2 + 1 = 3.

`countWays[0][5] = 3`, so the output is **3**. The subsets are [5], [2, 3], and [1, 4].

**Example 1 check:** `arr = [2, 3, 5, 16, 8, 10]`, `K = 10`. The elements 16 is larger than 10, so it is never picked. The subsets with sum 10 are [2, 8], [10], and [2, 3, 5]. The count is **3**.

## Space optimization (next step)

Each row needs only the row after it, so one array `countWays[0..K]` is enough.

- Start with `countWays[0] = 1`.
- For each element, update `remaining` from `K` **down** to `arr[index]`: `countWays[remaining] = (countWays[remaining] + countWays[remaining - arr[index]]) % MOD`.
- The downward direction makes sure each element is used only once.
- Space becomes O(K).

## Points to remember

- Subset Sum Equals Target uses OR (can we make it?). Count Subsets uses addition (how many ways?).
- The base case is `countWays[length][0] = 1`, not 0.
- Take modulo after every addition.
- Start the `remaining` loop from 0 so that zeros in the array are handled correctly.
- Related notes: Subset Sum Equals Target, Partition Equal Subset Sum, 0-1 Knapsack Problem.