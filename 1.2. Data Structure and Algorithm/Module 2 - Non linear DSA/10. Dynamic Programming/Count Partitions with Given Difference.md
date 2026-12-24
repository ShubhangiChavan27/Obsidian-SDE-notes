

Folder: 10. Dynamic Programming > 5. Pairing and Partition or Subset-Sum Style DP

## Problem

Given an array `arr` of `n` integers and an integer `diff`, count the number of ways to partition the array into two subsets `S1` and `S2` such that:

- `sum(S1) >= sum(S2)`
- `sum(S1) - sum(S2) = diff`

Every element belongs to exactly one of the two subsets. Return the result modulo (10^9 + 7).

**Example 1**

- Input: `arr = [1, 1, 2, 3]`, `diff = 1`
- Output: `3`
- Explanation: the partitions are [1, 2] and [1, 3] (using the first 1), [1, 2] and [1, 3] (using the second 1), and [1, 1, 2] and [3].

**Example 2**

- Input: `arr = [1, 2, 3, 4]`, `diff = 2`
- Output: `2`
- Explanation: the partitions are [1, 3] and [2, 4], and [1, 2, 3] and [4].

## Logic explanation

We do not need a new DP. We change the problem into **Count Subsets with Sum K**.

Let `total` be the sum of all elements. Every element is in S1 or S2, so:

1. `sum(S1) + sum(S2) = total`
2. `sum(S1) - sum(S2) = diff`

Subtract equation 2 from equation 1:

- `2 x sum(S2) = total - diff`
- `sum(S2) = (total - diff) / 2`

So the question becomes: **how many subsets have a sum equal to `(total - diff) / 2`?**

Each such subset is S2, and the rest of the elements form S1. Then `sum(S1) - sum(S2) = diff` is true automatically. Since `diff >= 0`, we also get `sum(S1) >= sum(S2)`.

**Two cases where the answer is 0**

- `total - diff < 0`: the difference is larger than the total sum, so it is impossible.
- `(total - diff)` is odd: `sum(S2)` would not be a whole number, so it is impossible.

**Table meaning:** `countWays[index][remaining]` is the number of subsets of `arr[index..end]` with sum equal to `remaining`.

**Base case**

- `countWays[length][0] = 1` (the empty subset).
- All other values in the last row are 0.

**Order of filling**

- Fill from `length - 1` down to `0`, because each row needs the row after it.
- The answer is `countWays[0][targetSum]`.

**Zeros in the array**

- The `remaining` loop starts from 0, so a zero element is counted twice (picked or skipped). This is correct, because these are different partitions.

## Code

```cpp
class Solution {
public:
    int countPartitions(vector<int>& arr, int diff) {
        const int MOD = 1000000007;
        int length = arr.size();

        // Sum of all elements
        int total = 0;
        for (int index = 0; index < length; index++) {
            total += arr[index];
        }

        // Impossible cases: diff is too large, or (total - diff) is odd
        if (total - diff < 0 || (total - diff) % 2 != 0) {
            return 0;
        }

        // sum(S2) = (total - diff) / 2, so we count subsets with this sum
        int targetSum = (total - diff) / 2;

        // countWays[index][remaining] = number of subsets of arr[index..end]
        // with sum equal to remaining. All values start as 0.
        vector<vector<int>> countWays(length + 1, vector<int>(targetSum + 1, 0));

        // Base case: no elements left, sum 0 can be made in exactly one way
        countWays[length][0] = 1;

        // Fill the table from the last index to the first index
        for (int index = length - 1; index >= 0; index--) {
            for (int remaining = 0; remaining <= targetSum; remaining++) {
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

        // Number of subsets with sum targetSum = number of valid partitions
        return countWays[0][targetSum];
    }
};
```

## Complexity

|Type|Value|
|---|---|
|Time|O(length x targetSum)|
|Space|O(length x targetSum)|

## Dry run

Input: `arr = [1, 2, 3, 4]`, `diff = 2`.

**Step 1: find the target sum**

- `total = 1 + 2 + 3 + 4 = 10`
- `total - diff = 8`. It is not negative and it is even, so we continue.
- `targetSum = 8 / 2 = 4`

We need to count the subsets with sum 4. The table has 5 rows (index 0 to 4) and 5 columns (remaining 0 to 4).

|index|element|rem 0|rem 1|rem 2|rem 3|rem 4|
|---|---|---|---|---|---|---|
|4|none|1|0|0|0|0|
|3|4|1|0|0|0|1|
|2|3|1|0|0|1|1|
|1|2|1|0|1|1|1|
|0|1|1|1|1|2|2|

How each row is built (new value = skip + pick, where skip is the same column in the row below, and pick is the column `remaining - element` in the row below):

- **Row 3 (element 4):** `rem 4` = 0 + row 4 at rem 0 = 1.
- **Row 2 (element 3):** `rem 3` = 0 + row 3 at rem 0 = 1. `rem 4` = 1 + row 3 at rem 1 = 1.
- **Row 1 (element 2):** `rem 2` = 0 + row 2 at rem 0 = 1. `rem 3` = 1 + row 2 at rem 1 = 1. `rem 4` = 1 + row 2 at rem 2 = 1.
- **Row 0 (element 1):** `rem 1` = 0 + row 1 at rem 0 = 1. `rem 2` = 1 + row 1 at rem 1 = 1. `rem 3` = 1 + row 1 at rem 2 = 2. `rem 4` = 1 + row 1 at rem 3 = 2.

`countWays[0][4] = 2`, so the output is **2**.

The two subsets with sum 4 are [4] and [1, 3]. They are S2 in the two partitions:

- S2 = [4], S1 = [1, 2, 3]: 6 - 4 = 2
- S2 = [1, 3], S1 = [2, 4]: 6 - 4 = 2

**Example 1 check:** `arr = [1, 1, 2, 3]`, `diff = 1`. `total = 7`, `total - diff = 6`, `targetSum = 3`. The subsets with sum 3 are [1, 2] using the first 1, [1, 2] using the second 1, and [3]. The count is **3**.

## Space optimization (next step)

Use one array `countWays[0..targetSum]`, the same as in Count Subsets with Sum K.

- Start with `countWays[0] = 1`.
- For each element, update `remaining` from `targetSum` **down** to `arr[index]`.
- Space becomes O(targetSum).

## Points to remember

- Use the two equations to remove S1: `sum(S2) = (total - diff) / 2`.
- Check first: `total - diff < 0` or `(total - diff)` odd gives answer 0.
- After that, it is exactly Count Subsets with Sum K.
- Take modulo after every addition.
- Related notes: Count Subsets with Sum K, Subset Sum Equals Target, Partition Equal Subset Sum (the special case where `diff = 0`).