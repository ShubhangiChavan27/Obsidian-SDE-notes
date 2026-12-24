# DP1-DP2: Subset Sum and Equal Partition

## What your notes are about

Your four pages explain one idea step by step:

1. Page 1: Recursion tree for subset sum (take or skip each element)
2. Page 2: Memoization table (dp table) to avoid repeating work
3. Page 3: Small example with one element, to understand the table values
4. Page 4: Equal partition problem, and the odd/even check using bits

## Problem 1: Subset Sum

Given an array and a target sum, is there a group of elements (a subset) whose total equals the target?

Example from page 1: `arr = [3, 34, 4, 12, 5, 2]`, `sum = 9`. Answer: yes, because 4 + 5 = 9.

Your note "W = capacity -> sum, wt[] = arr[], val[] = X" means this is the 0/1 knapsack pattern:

- capacity of the bag = target sum
- weight of each item = the array value
- value of each item is not needed (X), because we only ask "possible or not"

## Logic: take or skip

For each element, we have two choices:

- **Take it**: the remaining sum becomes `remaining - arr[index]`
- **Skip it**: the remaining sum stays the same

This is your tree on page 1. Each node is written `S(sum, n)`: the sum we still need, and how many elements are left.

Base cases (the leaves of the tree):

- `remaining == 0` -> true (we found a subset)
- no elements left and `remaining > 0` -> false (the `-1` marks in the red and green leaves)
- element is bigger than `remaining` -> we cannot take it, only skip

The answer is true if **take OR skip** gives true.

## Why we need a dp table (page 2)

In the tree, the same node can appear many times. For example `S(3, 1)` can be reached by different paths. Without saving the result, we calculate it again and again, and the time becomes very large (2 to the power n).

So we save each result in a table:

- Rows = remaining sum (0 to sum), so `sum + 1` rows
- Columns = index in the array (0 to n - 1)
- Size = `(sum + 1) * arr.length`, as you wrote on the page
- `-1` = not calculated yet
- `1` = true
- `0` = false

Each cell is calculated only once. Time becomes O(sum * n).

## Code (C++, memoization)

```cpp
#include <iostream>
#include <vector>
using namespace std;

// Returns true if some subset of arr[index..end] adds up to remaining.
bool canMakeSum(const vector<int>& arr, int index, int remaining,
                vector<vector<int>>& dp) {
    // Base case 1: the needed sum is 0, so the empty rest works
    if (remaining == 0) return true;

    // Base case 2: no elements left but sum is still needed
    if (index == (int)arr.size()) return false;

    // If this state was already calculated, reuse it
    if (dp[remaining][index] != -1) return dp[remaining][index];

    bool takeIt = false;
    // We can take arr[index] only if it is not bigger than remaining
    if (arr[index] <= remaining) {
        takeIt = canMakeSum(arr, index + 1, remaining - arr[index], dp);
    }

    // Skip the current element
    bool skipIt = canMakeSum(arr, index + 1, remaining, dp);

    // Save and return the result
    dp[remaining][index] = (takeIt || skipIt) ? 1 : 0;
    return dp[remaining][index];
}

bool subsetSum(const vector<int>& arr, int targetSum) {
    int n = arr.size();
    // (targetSum + 1) rows, n columns, all filled with -1 (not calculated)
    vector<vector<int>> dp(targetSum + 1, vector<int>(n, -1));
    return canMakeSum(arr, 0, targetSum, dp);
}

int main() {
    vector<int> arr = {1, 2, 3};
    cout << (subsetSum(arr, 6) ? "true" : "false") << endl;  // true
    return 0;
}
```

## Dry run

Input: `arr = [1, 2, 3]`, `targetSum = 6`

Table: 7 rows (0 to 6) and 3 columns (0 to 2), all `-1` at the start. This is the table on your page 2.

Call `canMakeSum(index=0, remaining=6)`:

1. `remaining = 6`, not 0. `index = 0`, not the end. `dp[6][0] = -1`, so calculate.
2. Take `arr[0] = 1` (1 <= 6) -> call `(index=1, remaining=5)`
3. `dp[5][1] = -1`. Take `arr[1] = 2` -> call `(index=2, remaining=3)`
4. `dp[3][2] = -1`. Take `arr[2] = 3` -> call `(index=3, remaining=0)`
5. `remaining == 0` -> return true
6. Back in step 4: `takeIt = true`. We still call skip: `(index=3, remaining=3)` -> no elements left -> false. Result: `true OR false = true`. Save `dp[3][2] = 1`
7. Back in step 3: `takeIt = true`. Skip: `(index=2, remaining=5)`. Take 3 -> `(3, 2)` -> false. Skip -> `(3, 5)` -> false. So `dp[5][2] = 0`. Result: `true OR false = true`. Save `dp[5][1] = 1`
8. Back in step 2: `takeIt = true`. Skip: `(index=1, remaining=6)`. Take 2 -> `(2, 4)`, then take 3 -> `(3, 1)` -> false, skip -> false. Skip 2 -> `(2, 6)` -> false. So `dp[6][1] = 0`. Result: `true OR false = true`. Save `dp[6][0] = 1`

Final answer: **true**, with subset {1, 2, 3} (1 + 2 + 3 = 6).

## Page 3: one element, arr = [6], sum = 6

The table has 7 rows and 1 column.

- Row 6 gets `1`: take 6, remaining becomes 0, so true. The subset is {6}.
- Rows 1 to 5 stay `-1`: we never need to visit them, because with one element there is only one path.
- Row 0 (marked X): sum 0 is the base case. It is true without using any element, so we never read the table for it.

This shows that **the table is filled only for states we actually reach**.

## Page 4: Equal Sum Partition

Problem: can we split the array into two groups with equal sum?

Example: `{1, 2, 3, 6}` -> total = 12 -> split into `{1, 2, 3}` and `{6}`, each with sum 6.

Logic:

1. Find the total sum.
2. If the total is **odd**, two equal halves are impossible -> return false.
3. If the total is even, check whether some subset has sum `total / 2`. This is exactly the subset sum problem above.

### Odd check with bits

Your binary examples on page 4:

|Number|Binary|
|---|---|
|3|11|
|7|111|
|11|1011|

Every odd number has its last bit equal to 1. So `n & 1` gives 1 for odd and 0 for even.

Example: `1011 & 0001 = 0001` -> the result is 1, so 11 is odd.

### Code

```cpp
bool canPartition(const vector<int>& arr) {
    int total = 0;
    for (int value : arr) total += value;

    // Odd total cannot be split into two equal parts
    if (total & 1) return false;

    // Need one subset with half of the total
    return subsetSum(arr, total / 2);
}
```

### Dry run

Input: `arr = {1, 2, 3, 6}`

1. `total = 1 + 2 + 3 + 6 = 12`
2. `12 & 1 = 0` -> even, so continue
3. `total / 2 = 6`
4. `subsetSum(arr, 6)` finds {1, 2, 3} -> true

Answer: **true**. The two groups are `{1, 2, 3}` and `{6}`.

## Summary

|Idea|Key point|
|---|---|
|Choice at each element|Take or skip|
|Base cases|`remaining == 0` is true; no elements left is false|
|Memoization|Table of size (sum + 1) * n, filled with -1 at the start|
|Time|O(sum * n)|
|Partition|Odd total -> false; otherwise subset sum with total / 2|