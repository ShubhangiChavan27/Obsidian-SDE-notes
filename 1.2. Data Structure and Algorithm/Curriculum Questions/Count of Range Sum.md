## Problem Statement

Given an array `nums` and two integers `lower` and `upper`, count how many subarrays (contiguous ranges `[i..j]`, `i <= j`) have a sum inside `[lower, upper]` (inclusive).

## Input

- `nums`: integer array, length `n` from 1 to 10⁵
- Values can be as big as about ±2³¹, so sums need **`long long`**
- `lower`, `upper`: integers in `[-10⁵, 10⁵]`

## Output

- One integer: the count of valid subarrays.

```
nums = [-2,5,-1], lower = -2, upper = 2  → 3
nums = [0], lower = 0, upper = 0         → 1
```

## Pattern

- **Prefix sums + Merge Sort counting** (divide and conquer)
- Same family as "Count of Smaller Numbers After Self" and "Reverse Pairs"
- Memory line: _"Subarray sum = difference of two prefix sums. Count pairs of prefix sums whose difference is in range, using merge sort."_

## Logic (one line)

> Let `prefix[k]` = sum of the first `k` numbers. Sum of `nums[i..j]` = `prefix[j+1] - prefix[i]`. Count pairs `(left < right)` with `lower <= prefix[right] - prefix[left] <= upper`.

## Data Structure

- `vector<long long> prefix` of size `n + 1`, with `prefix[0] = 0`
- A temp `vector<long long>` for merging
- (Alternative) a Binary Indexed Tree over compressed prefix values

## Hints to Solve

1. Turn "subarray sum" into "difference of two prefix sums". Now it is a **pair-counting** problem.
2. The order of the pair matters: `left < right` in original positions.
3. Brute force over all pairs is O(n²), too slow for 10⁵.
4. If the two halves of the array are each **sorted**, then for each `left` in the left half, the valid `right` values in the right half form a **contiguous window**. Find the window with two pointers.
5. This is exactly what merge sort gives us: count cross pairs, then merge.
6. Use `long long`. Prefix sums overflow `int`.

## Approach on Paper

1. Build `prefix[0..n]`.
2. Run merge sort on `prefix` over the range `[low, high]`.
3. Split at `mid`. Recursively count in `[low, mid]` and `[mid+1, high]`. After each call, that half is sorted.
4. Count cross pairs: for each `left` in the left half, find
    - `start` = first `right` in the right half with `prefix[right] - prefix[left] >= lower`
    - `end` = first `right` in the right half with `prefix[right] - prefix[left] > upper`
    - Add `end - start`.
5. Both `start` and `end` only move forward as `left` increases (left half is sorted), so it is linear.
6. Merge the two halves into sorted order.

```
nums = [-2,5,-1]   prefix = [0,-2,3,2]   range [-2,2]

Pairs (left<right) and diff = prefix[right]-prefix[left]:
(0,1): -2  ok     (0,2): 3  no     (0,3): 2  ok
(1,2):  5  no     (1,3): 4  no     (2,3): -1 ok
Count = 3
```

## Logic (step by step)

- **Base:** `low >= high` returns 0 (one element, no pair)
- **Split:** `mid = (low + high) / 2`
- **Count** = `sort(low, mid) + sort(mid+1, high) + crossCount`
- **Cross count:** with `start = end = mid + 1`, for each `left` in `[low, mid]`:
    - `while (start <= high && prefix[start] - prefix[left] < lower) start++`
    - `while (end <= high && prefix[end] - prefix[left] <= upper) end++`
    - `count += end - start`
- **Merge:** `inplace_merge` or a manual merge of the two sorted halves

> **Why does sorting not break the order rule?** Cross pairs always have `left` in the left half and `right` in the right half, so `left < right` already holds. Sorting inside each half does not change which half an element belongs to.

## Memorisation Steps

Remember **"P-S-W-M"**: _Prefix, Split, Window, Merge._

1. **P**refix: build `prefix` of size `n + 1`, starting with 0
2. **S**plit: recurse on both halves (so both are sorted)
3. **W**indow: for each `left`, slide `start` and `end` over the right half. Add `end - start`
4. **M**erge: merge the two sorted halves

## Common Mistakes

- Using `int` for sums. It overflows, so use `long long`.
- Forgetting `prefix[0] = 0`. You then miss subarrays starting at index 0.
- Making `prefix` size `n` instead of `n + 1`.
- Counting the window **before** the halves are sorted (the two-pointer trick needs sorted halves).
- Wrong window rule: `start` is the first with diff `>= lower`; `end` is the first with diff `> upper`. Mixing `<` and `<=` gives off-by-one counts.
- Resetting `start` and `end` for each `left`. They must only move forward.
- Merging **before** counting. The count must use the sorted halves, and merge comes after.
- Sorting the original `nums` instead of `prefix`.

## Code (C++), Optimised: Merge Sort on Prefix Sums, O(n log n)

```cpp
class Solution {
    vector<long long> prefix;
    int lower, upper;

    int mergeCount(int low, int high) {
        if (low >= high) return 0;
        int mid = low + (high - low) / 2;

        int count = mergeCount(low, mid) + mergeCount(mid + 1, high);  // S

        // W: sliding window over the sorted right half
        int start = mid + 1, end = mid + 1;
        for (int left = low; left <= mid; left++) {
            while (start <= high && prefix[start] - prefix[left] < lower) start++;
            while (end <= high && prefix[end] - prefix[left] <= upper) end++;
            count += end - start;
        }

        // M: merge the two sorted halves
        inplace_merge(prefix.begin() + low,
                      prefix.begin() + mid + 1,
                      prefix.begin() + high + 1);
        return count;
    }

public:
    int countRangeSum(vector<int>& nums, int lower, int upper) {
        int n = nums.size();
        this->lower = lower;
        this->upper = upper;

        prefix.assign(n + 1, 0);                       // P
        for (int k = 0; k < n; k++) {
            prefix[k + 1] = prefix[k] + nums[k];
        }
        return mergeCount(0, n);
    }
};
```

## Code (C++), Simpler: Brute Force with Prefix Sums, O(n²)

```cpp
class Solution {
public:
    int countRangeSum(vector<int>& nums, int lower, int upper) {
        int n = nums.size();
        vector<long long> prefix(n + 1, 0);
        for (int k = 0; k < n; k++) prefix[k + 1] = prefix[k] + nums[k];

        int count = 0;
        for (int left = 0; left < n; left++) {
            for (int right = left + 1; right <= n; right++) {
                long long sum = prefix[right] - prefix[left];
                if (sum >= lower && sum <= upper) count++;
            }
        }
        return count;
    }
};
```

Correct and easy. It does about 5×10⁹ steps at `n = 10⁵`, so it times out. Good as a first answer to show you understand the problem.

## Complexity

`n = nums.length`

|Version|Time|Space|
|---|---|---|
|Merge sort on prefix|O(n log n)|O(n) prefix + O(log n) recursion (`inplace_merge` may use an O(n) buffer)|
|Brute force|O(n²)|O(n)|

## Dry Run

`nums = [-2,5,-1]`, `lower = -2`, `upper = 2`  
`prefix = [0, -2, 3, 2]` (indices 0 to 3)

**Call `mergeCount(0,3)`**, `mid = 1`. Split into `[0,1]` = `{0,-2}` and `[2,3]` = `{3,2}`.

**Left call `mergeCount(0,1)`:** `mid = 0`. Halves `{0}` and `{-2}`.

- `left = 0`, value 0. Right half has `{-2}` at index 1.
    - `start`: `-2 - 0 = -2 < -2`? No. `start = 1`.
    - `end`: `-2 - 0 = -2 <= 2`? Yes, `end = 2`. Stop (past `high`).
    - `count += 2 - 1 = 1` (the pair `(0,1)`, sum -2)
- Merge → `{-2, 0}`. Returns **1**.

**Right call `mergeCount(2,3)`:** `mid = 2`. Halves `{3}` and `{2}`.

- `left = 2`, value 3. Right element 2 at index 3.
    - `start`: `2 - 3 = -1 < -2`? No. `start = 3`.
    - `end`: `-1 <= 2`? Yes, `end = 4`.
    - `count += 4 - 3 = 1` (the pair `(2,3)`, sum -1)
- Merge → `{2, 3}`. Returns **1**.

**Cross step for `(0,3)`:** left half sorted `{-2, 0}`, right half sorted `{2, 3}`. `start = end = 2`.

|left|prefix[left]|start moves while diff < -2|end moves while diff <= 2|add|
|---|---|---|---|---|
|0|-2|`2-(-2)=4` not < -2, `start=2`|`4 <= 2`? no, `end=2`|0|
|1|0|`2-0=2` not < -2, `start=2`|`2 <= 2` yes `end=3`; `3 <= 2` no|3 - 2 = **1**|

Cross count = 1 (the pair of `prefix[0]=0` and `prefix[3]=2`, sum 2).

**Total** = 1 + 1 + 1 = **3** ✔

## Possible Interview Questions

1. **Why prefix sums?** A subarray sum becomes `prefix[right] - prefix[left]`, so the problem turns into counting pairs.
2. **Why `long long`?** Each value is up to about 2³¹, and 10⁵ of them add up far beyond `int`.
3. **Why does merge sort help?** Once both halves are sorted, valid right-side values for each left element form a contiguous window, so we can count with two moving pointers in linear time.
4. **Why do `start` and `end` only move forward?** The left half is sorted ascending, so as `prefix[left]` grows, the window boundaries `lower + prefix[left]` and `upper + prefix[left]` only grow.
5. **Why count before merging?** The count uses sorted halves, and after merging the halves mix, so we would lose the left/right distinction.
6. **Other solutions?** Yes. Use a Binary Indexed Tree (or Segment Tree) over **compressed** prefix values: for each `right`, query how many earlier prefixes lie in `[prefix[right] - upper, prefix[right] - lower]`. Also O(n log n).
7. **Can a balanced BST / ordered multiset work?** Yes, but `std::multiset` distance queries are O(n), so it needs an order-statistic tree. The BIT or merge sort is easier.
8. **Which problems share this pattern?** Count of Smaller Numbers After Self, Reverse Pairs, Count Inversions.
9. **What is the role of `prefix[0] = 0`?** It represents the empty prefix, so subarrays starting at index 0 are counted.