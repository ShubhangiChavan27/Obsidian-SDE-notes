## Problem

Given an integer array `nums`, return the number of triplets (three different positions) that can be the side lengths of a triangle.

Example 1: 
`nums = [2, 2, 3, 4]` gives `3` 
Valid triplets: `(2, 3, 4)` using the first 2, `(2, 3, 4)` using the second 2, and `(2, 2, 3)`.

Example 2: `nums = [4, 2, 3, 4]` gives `4`

- Topics: Array, Two Pointers, Sorting, Binary Search
- Asked in: Microsoft

## Key Fact: Triangle Rule

Three sides `a <= b <= c` can form a triangle if and only if:

```
a + b > c
```

The other two rules (`a + c > b` and `b + c > a`) are always true when `c` is the largest side. So after sorting, we only need to check **one** condition for each triplet.

## Brute Force (for understanding)

Check every triplet with three nested loops. This takes O(n^3) time, which is too slow for large inputs.

## Logic Explanation (Sort + Two Pointers)

1. Sort the array in ascending order.
2. Fix the **largest side** at index `i`. Go from `i = n - 1` down to `i = 2`.
3. For this `i`, use two pointers on the part before it: `left = 0` and `right = i - 1`.
4. Check `nums[left] + nums[right] > nums[i]`:
    - **Yes:** Because the array is sorted, every element from `left` to `right - 1` is at least `nums[left]`, so each of them also works with `nums[right]`. That gives `right - left` valid triplets at once. Add `right - left` to the count, then move `right--` to look for more triplets with a smaller middle side.
    - **No:** The sum is too small. Move `left++` to get a bigger sum.
5. Continue until `left >= right`, then go to the next `i`.

### Why `right - left` triplets at once

If `nums[left] + nums[right] > nums[i]`, then for any index `m` with `left <= m < right`:

```
nums[m] + nums[right] >= nums[left] + nums[right] > nums[i]
```

So the pairs `(left, right)`, `(left + 1, right)`, ..., `(right - 1, right)` are all valid. The number of these pairs is `right - left`.

## Code (C++)

```cpp
class Solution {
public:
    int triangleNumber(vector<int>& nums) {
        int n = nums.size();
        int triangleCount = 0;   // number of valid triplets

        // Sorting lets us check only one condition: smaller1 + smaller2 > largest
        sort(nums.begin(), nums.end());

        // Fix the largest side at index largestIndex
        for (int largestIndex = n - 1; largestIndex >= 2; largestIndex--) {
            int left = 0;
            int right = largestIndex - 1;

            while (left < right) {
                if (nums[left] + nums[right] > nums[largestIndex]) {
         // All elements from left to right - 1 also work with nums[right]
                    triangleCount += right - left;
                    right--;      // try a smaller middle side
                } else {
                    left++;       // sum is too small, need a bigger smaller side
                }
            }
        }

        return triangleCount;
    }
};
```

## Dry Run

### Sample 1

Input: `nums = [2, 2, 3, 4]`, so `n = 4`

After sorting: `[2, 2, 3, 4]` (indexes 0 to 3)

Start: `triangleCount = 0`

**largestIndex = 3** (largest side is `4`)

|left|right|nums[left] + nums[right]|Compare with 4|Action|triangleCount|
|---|---|---|---|---|---|
|0|2|2 + 3 = 5|5 > 4, yes|add right - left = 2, then right--|2|
|0|1|2 + 2 = 4|4 > 4, no|left++|2|
|1|1|||left < right is false, stop|2|

The 2 triplets found: `(2, 3, 4)` with the first 2, and `(2, 3, 4)` with the second 2.

**largestIndex = 2** (largest side is `3`)

|left|right|nums[left] + nums[right]|Compare with 3|Action|triangleCount|
|---|---|---|---|---|---|
|0|1|2 + 2 = 4|4 > 3, yes|add right - left = 1, then right--|3|
|0|0|||left < right is false, stop|3|

The triplet found: `(2, 2, 3)`.

**largestIndex = 1**: the loop condition `largestIndex >= 2` is false, so the loop ends.

Result: `3`

### Sample 2 (short)

Input: `nums = [4, 2, 3, 4]`, after sorting: `[2, 3, 4, 4]`

- `largestIndex = 3` (value 4): `left = 0`, `right = 2`: `2 + 4 = 6 > 4`, add `2`, `right = 1`. Then `2 + 3 = 5 > 4`, add `1`, `right = 0`. Count is `3`.
- `largestIndex = 2` (value 4): `left = 0`, `right = 1`: `2 + 3 = 5 > 4`, add `1`. Count is `4`.

Result: `4`

## Complexity

- Time: O(n^2). Sorting takes O(n log n). For each `largestIndex`, the two pointers move across the array once, which is O(n), and there are n values of `largestIndex`.
- Space: O(1) extra, apart from the space used by sorting.

## Key Takeaways

- For triangle problems, **sort first**. Then only `a + b > c` needs to be checked, where `c` is the largest side.
- Fix the largest side with an outer loop, and use two pointers on the elements before it. This is similar to the 3Sum idea.
- When the sum is big enough, count a whole range at once: `right - left`.
- Zeros are handled correctly. For example, `0 + x > x` is false, so a zero side is never counted.
- Equal values at different positions count as different triplets, so no duplicate removal is needed.