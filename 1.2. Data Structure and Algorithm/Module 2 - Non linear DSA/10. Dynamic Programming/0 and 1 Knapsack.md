Folder: 10. Dynamic Programming > 5. Pairing and Partition or Subset-Sum Style DP
## Problem

Given two arrays `val` and `wt` of size `n` (values and weights of `n` items) and an integer `W` (the capacity of the knapsack), find the maximum total value we can get by selecting some items, such that the total weight is not more than `W`.

Each item is either taken completely or not taken at all (the 0-1 property).

**Example 1**

- Input: `val = [60, 100, 120]`, `wt = [10, 20, 30]`, `W = 50`
- Output: `220`
- Explanation: select the items with weights 20 and 30. The value is 100 + 120 = 220.

**Example 2**

- Input: `val = [10, 40, 30, 50]`, `wt = [5, 4, 6, 3]`, `W = 10`
- Output: `90`
- Explanation: select the items with weights 4 and 3. The value is 40 + 50 = 90.

## Logic explanation

This is the same pick or skip idea as Subset Sum Equals Target. The difference is that each item now has a value, and we want the **maximum** value (not true or false, and not a count).

For each item, we have two choices:

- **Skip it:** the capacity does not change. The value is `maxValue[index + 1][capacity]`.
- **Pick it:** we get `val[index]`, and the capacity becomes smaller by `wt[index]`. The value is `val[index] + maxValue[index + 1][capacity - wt[index]]`. This is allowed only if `wt[index] <= capacity`.

We take the larger of the two values.

**Table meaning:** `maxValue[index][capacity]` is the maximum value we can get using only the items from `index` to the end, with a knapsack of size `capacity`.

**Base case**

- `maxValue[length][capacity] = 0` for every `capacity`: no items are left, so the value is 0. The table starts with 0, so this is already done.
- `maxValue[index][0] = 0`: with capacity 0, no item can be picked (all weights are positive).

**Order of filling**

- `maxValue[index]` needs `maxValue[index + 1]`, so we fill from `length - 1` down to `0`.
- The answer is `maxValue[0][W]`.

## Code

```cpp
class Solution {
public:
    int knapSack(vector<int>& val, vector<int>& wt, int W) {
        int length = val.size();

        // maxValue[index][capacity] = best value using items index..end
        // with a knapsack of size capacity. All values start as 0.
        vector<vector<int>> maxValue(length + 1, vector<int>(W + 1, 0));

        // Fill the table from the last item to the first item
        for (int index = length - 1; index >= 0; index--) {
            for (int capacity = 0; capacity <= W; capacity++) {
                // Choice 1: skip this item
                int skipCurrent = maxValue[index + 1][capacity];

                // Choice 2: pick this item (only if it fits in the knapsack)
                int pickCurrent = 0;
                if (wt[index] <= capacity) {
                    pickCurrent = val[index] + maxValue[index + 1][capacity - wt[index]];
                }

                maxValue[index][capacity] = max(pickCurrent, skipCurrent);
            }
        }

        // Answer for all items and the full capacity
        return maxValue[0][W];
    }
};
```

## Complexity

|Type|Value|
|---|---|
|Time|O(length x W)|
|Space|O(length x W)|

## Dry run

Input: `val = [10, 40, 30, 50]`, `wt = [5, 4, 6, 3]`, `W = 10`, so `length = 4`.

The table has 5 rows (index 0 to 4) and 11 columns (capacity 0 to 10).

|index|item (wt, val)|c0|c1|c2|c3|c4|c5|c6|c7|c8|c9|c10|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|4|none|0|0|0|0|0|0|0|0|0|0|0|
|3|(3, 50)|0|0|0|50|50|50|50|50|50|50|50|
|2|(6, 30)|0|0|0|50|50|50|50|50|50|80|80|
|1|(4, 40)|0|0|0|50|50|50|50|90|90|90|90|
|0|(5, 10)|0|0|0|50|50|50|50|90|90|90|90|

How each row is built (new value = larger of skip and pick, where skip is the same column in the row below, and pick is the item value plus the column `capacity - weight` in the row below):

- **Row 3 (weight 3, value 50):** for capacity 3 or more, pick = 50 + 0 = 50. Below 3, the item does not fit, so the value is 0.
- **Row 2 (weight 6, value 30):** capacity 9 is the first place where picking helps: 30 + row 3 at c3 = 30 + 50 = 80, which is larger than skip = 50. Capacity 10 gives 30 + row 3 at c4 = 80. For capacity 6 to 8, pick gives only 30, and skip gives 50, so the value stays 50.
- **Row 1 (weight 4, value 40):** capacity 7: pick = 40 + row 2 at c3 = 90, skip = 50, so 90. Capacity 8: 40 + row 2 at c4 = 90. Capacity 9: pick = 40 + row 2 at c5 = 90, skip = 80, so 90. Capacity 10: pick = 40 + row 2 at c6 = 90, skip = 80, so 90.
- **Row 0 (weight 5, value 10):** picking the first item never gives more than skipping it. For example, capacity 10: pick = 10 + row 1 at c5 = 60, skip = 90, so 90. The row is the same as row 1.

`maxValue[0][10] = 90`, so the output is **90**. The selected items are the ones with weights 4 and 3 (values 40 and 50).

**Example 1 check:** `val = [60, 100, 120]`, `wt = [10, 20, 30]`, `W = 50`. The possible choices that fit are 60 + 100 = 160 (weight 30), 60 + 120 = 180 (weight 40), and 100 + 120 = 220 (weight 50). The best is **220**.

## Space optimization (next step)

Each row needs only the row after it, so one array `maxValue[0..W]` is enough.

- Start with all values 0.
- For each item, update `capacity` from `W` **down** to `wt[index]`: `maxValue[capacity] = max(maxValue[capacity], val[index] + maxValue[capacity - wt[index]])`.
- The downward direction makes sure each item is used only once. If we go upward, the same item can be used many times, and that is a different problem (Unbounded Knapsack).
- Space becomes O(W).

## Points to remember

- Subset Sum Equals Target: true or false (OR). Count Subsets with Sum K: count (addition). 0-1 Knapsack: maximum value (max).
- The table rows are items, and the columns are capacities.
- Pick is allowed only if `wt[index] <= capacity`.
- Related notes: Subset Sum Equals Target, Count Subsets with Sum K, Partition Equal Subset Sum.