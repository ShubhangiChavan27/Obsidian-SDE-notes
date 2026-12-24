## Problem

Given an integer array `nums` and an integer `k`, return the number of **unique** k-diff pairs.

A k-diff pair is `(nums[i], nums[j])` where:

- `i != j`
- `|nums[i] - nums[j]| == k`

Two pairs are the same if they have the same values, so `(1, 3)` found twice is counted once.

## Review of the first attempt

The idea is correct: sort the array, then use two pointers. There are two problems.

1. **Bug when `k = 0`.** After `left++`, the two pointers can point to the same index (`left == right`). Then `diff = 0`, which equals `k`, and the code counts a pair made of one element with itself. This is not allowed because `i != j`.
    - Example: `nums = [1, 2, 3]`, `k = 0`. The correct answer is `0`, but the first attempt returns `1`.
2. **Return statement.** `return uniqueCount++;` returns the old value, so it works by accident, but it is confusing. Use `return uniqueCount;`.

The fix: if `left == right`, move `right` forward by one.

## Logic Explanation

1. Sort the array. After sorting, the difference `nums[right] - nums[left]` is never negative when `right > left`.  ==🟡For two pointers monotonicity is needed==.
2. Keep `left = 0` and `right = 1`.
3. Compare `difference = nums[right] - nums[left]` with `k`:
    - `difference < k`: the gap is too small, so move `right` forward to make it bigger.
    - `difference > k`: the gap is too big, so move `left` forward to make it smaller.
    - `difference == k`: we found a unique pair. Count it, then skip all duplicates of both values so the same pair is not counted again.
4. If `left == right`, move `right` forward. A pair needs two different positions.
5. Stop when either pointer reaches the end.

Why skipping duplicates is enough: the array is sorted, so equal values are next to each other. After we count a pair of values, any other pair with the same values must use the same duplicates.

## Code (C++)

```cpp
class Solution {
public:
    int findPairs(vector<int>& nums, int k) {
        int n = nums.size();
        int uniquePairCount = 0;   // number of unique k-diff pairs found

        // Sorting lets us use two pointers
        sort(nums.begin(), nums.end());

        int left = 0;
        int right = 1;

        while (left < n && right < n) {
            // A pair needs two different positions
            if (left == right) {
                right++;
                continue;
            }

            int leftValue = nums[left];
            int rightValue = nums[right];
            int difference = rightValue - leftValue;

            if (difference == k) {
                uniquePairCount++;

                // Skip all duplicates of the left value
                while (left < n && nums[left] == leftValue) {
                    left++;
                }
                // Skip all duplicates of the right value
                while (right < n && nums[right] == rightValue) {
                    right++;
                }
            }
            else if (difference > k) {
                left++;    // gap is too big, make it smaller
            }
            else {
                right++;   // gap is too small, make it bigger
            }
        }

        return uniquePairCount;
    }
};
```

## Dry Run

### Sample 1

Input: `nums = [3, 1, 4, 1, 5]`, `k = 2`

After sorting: `[1, 1, 3, 4, 5]` (indexes 0 to 4)

Start: `left = 0`, `right = 1`, `uniquePairCount = 0`

|Step|left|right|leftValue|rightValue|difference|Action|uniquePairCount|
|---|---|---|---|---|---|---|---|
|1|0|1|1|1|0|0 < 2, so right++|0|
|2|0|2|1|3|2|Equal to k. Count the pair (1, 3). Skip the 1s: left = 2. Skip the 3s: right = 3|1|
|3|2|3|3|4|1|1 < 2, so right++|1|
|4|2|4|3|5|2|Equal to k. Count the pair (3, 5). Skip the 3s: left = 3. Skip the 5s: right = 5|2|

`right = 5` is not less than `n = 5`, so the loop stops.

Result: `2`

### Sample 2 (the `k = 0` case that failed before)

Input: `nums = [1, 2, 3]`, `k = 0`

|Step|left|right|Check|Action|uniquePairCount|
|---|---|---|---|---|---|
|1|0|1|difference = 1, which is more than 0|left++|0|
|2|1|1|left == right|right++|0|
|3|1|2|difference = 1, which is more than 0|left++|0|
|4|2|2|left == right|right++|0|

`right = 3`, so the loop stops. Result: `0`, which is correct.

Without the `left == right` check, step 2 would see `difference = 0`, equal to `k`, and wrongly count a pair.

## Complexity

- Time: O(n log n) for sorting, then O(n) for the two-pointer pass.
- Space: O(1) extra space, apart from the sorting step.

## Alternative: Hash Map

Count the frequency of each number.

- If `k > 0`: for each distinct number `x`, check if `x + k` exists. Count it if yes.
- If `k == 0`: count the numbers whose frequency is at least 2.

Time O(n), space O(n).

## Key Takeaways

- Sort first, then use two pointers, with `right` always ahead of `left`.
- Always handle the case `left == right`, especially for `k = 0`.
- To count unique pairs, skip duplicates after a match.
- Write `return uniquePairCount;` and not `return uniquePairCount++;`.