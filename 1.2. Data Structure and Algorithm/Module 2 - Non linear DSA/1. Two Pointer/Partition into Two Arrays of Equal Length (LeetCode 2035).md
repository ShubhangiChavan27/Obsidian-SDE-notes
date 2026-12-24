similar problem statement [[3. Partition into Two Subsets with Minimum Sum Difference]]
You are given an integer array `nums` of `2 * n` integers. You need to partition `nums` into **two** arrays of length `n` to **minimize the absolute difference** of the **sums** of the arrays. To partition `nums`, put each element of `nums` into **one** of the two arrays.

Return _the **minimum** possible absolute difference_.

**Example 1:**

![example-1](https://assets.leetcode.com/uploads/2021/10/02/ex1.png)

```
**Input:** nums = [3,9,7,3]
**Output:** 2
**Explanation:** One optimal partition is: [3,9] and [7,3].
The absolute difference between the sums of the arrays is abs((3 + 9) - (7 + 3)) = 2.

**Example 2:**

**Input:** nums = [-36,36]
**Output:** 72
**Explanation:** One optimal partition is: [-36] and [36].
The absolute difference between the sums of the arrays is abs((-36) - (36)) = 72.
```

**Example 3:**

![example-3](https://assets.leetcode.com/uploads/2021/10/02/ex3.png)

```
**Input:** nums = [2,-1,0,4,-2,-9]
**Output:** 0
**Explanation:** One optimal partition is: [2,4,-9] and [-1,0,-2].
The absolute difference between the sums of the arrays is abs((2 + 4 + -9) - (-1 + 0 + -2)) = 0.
```
## Logic explanation

The DP does not work here because values can be negative and large, and both parts must have exactly `n` elements. We use **meet in the middle**.

- Split `nums` into a left half and a right half, each with `n` elements.
- For each half, list the sum of every subset (only 2^n subsets). Group the sums by the number of elements picked.
- Let the chosen part (the part we sum up) take `k` elements from the left half. Then it must take `n - k` elements from the right half, so it has exactly `n` elements in total.
- If `chosen` is the sum of the chosen part, the difference is `|total - 2 * chosen|`. We want `chosen` as close as possible to `total / 2`.
- For each left sum, we need a right sum (from the group with `n - k` elements) that makes `chosen` closest to `total / 2`.
- Sort each right group. Then use binary search to find the first right sum `r` where `2 * (leftSum + r) >= total`. Check this value and the one before it.

**Complexity:** Time O(2^n × n), Space O(2^n). Here `n` is at most 15.

## Code

```cpp
class Solution {
public:
    int minimumDifference(vector<int>& nums) {
        int halfSize = nums.size() / 2;

        long long total = 0;
        for (int number : nums) total += number;

        // leftSums[k] = sums of left-half subsets that have k elements
        // rightSums[k] = same for the right half
        vector<vector<int>> leftSums(halfSize + 1);
        vector<vector<int>> rightSums(halfSize + 1);

        // Try every subset of each half using a bit mask
        for (int mask = 0; mask < (1 << halfSize); mask++) {
            int leftSum = 0, rightSum = 0;
            for (int bit = 0; bit < halfSize; bit++) {
                if (mask & (1 << bit)) {
                    leftSum += nums[bit];
                    rightSum += nums[halfSize + bit];
                }
            }
            int count = __builtin_popcount(mask);  // number of chosen elements
            leftSums[count].push_back(leftSum);
            rightSums[count].push_back(rightSum);
        }

        // Sort each right group so we can use binary search
        for (int k = 0; k <= halfSize; k++) {
            sort(rightSums[k].begin(), rightSums[k].end());
        }

        long long minDifference = LLONG_MAX;

        for (int leftCount = 0; leftCount <= halfSize; leftCount++) {
            vector<int>& candidates = rightSums[halfSize - leftCount];

            for (int leftSum : leftSums[leftCount]) {
                // We want the first right sum r with 2 * (leftSum + r) >= total
                long long needed = total - 2LL * leftSum;

                auto position = partition_point(
                    candidates.begin(), candidates.end(),
                    [&](int r) { return 2LL * r < needed; });

                // Check the value at the position
                if (position != candidates.end()) {
                    long long chosen = (long long)leftSum + *position;
                    minDifference = min(minDifference, llabs(total - 2 * chosen));
                }
                // Check the value just before it
                if (position != candidates.begin()) {
                    long long chosen = (long long)leftSum + *(position - 1);
                    minDifference = min(minDifference, llabs(total - 2 * chosen));
                }
            }
        }

        return (int)minDifference;
    }
};
```

## Dry run

Input: `nums = [3, 9, 7, 3]`. `halfSize = 2`, `total = 22`.

Left half = `[3, 9]`, right half = `[7, 3]`.

Subset sums grouped by count:

- `leftSums`: count 0 → `{0}`, count 1 → `{3, 9}`, count 2 → `{12}`
- `rightSums`: count 0 → `{0}`, count 1 → `{3, 7}` (sorted), count 2 → `{10}`

**leftCount = 0** (right must pick 2, candidates `{10}`)

- leftSum = 0: needed = 22. No `r` with `2r >= 22`, so check the previous value 10. chosen = 10, difference = `|22 - 20| = 2`.

**leftCount = 1** (right must pick 1, candidates `{3, 7}`)

- leftSum = 3: needed = 16. No `r` with `2r >= 16`. Previous value is 7. chosen = 10, difference = 2.
- leftSum = 9: needed = 4. First `r` with `2r >= 4` is 3. chosen = 12, difference = `|22 - 24| = 2`. No value before it.

**leftCount = 2** (right must pick 0, candidates `{0}`)

- leftSum = 12: needed = -2. First `r` is 0. chosen = 12, difference = 2.

The smallest difference found is 2.

**Result:** `2`, which matches the expected output.

---
## Logic explanation

The first steps are the same as before. We use **meet in the middle**, and only the matching step is different.

- Split `nums` into a left half and a right half, each with `n` elements.
- For each half, list the sum of every subset. Group the sums by the number of elements picked.
- If the chosen part takes `k` elements from the left half, it must take `n - k` elements from the right half. This keeps the size exactly `n`.
- Let `chosen = leftSum + rightSum`. The difference is `|total - 2 * chosen|`. We want `chosen` as close as possible to `total / 2`.
- **Sort both groups from small to large.** Then use two pointers:
    - `i` starts at the **smallest** left sum and moves right.
    - `j` starts at the **largest** right sum and moves left.
    - Calculate `sum = left[i] + right[j]` and update the answer.
    - If `2 * sum < total`, the sum is too small, so move `i` to the right (a bigger left sum).
    - Otherwise the sum is too big (or equal), so move `j` to the left (a smaller right sum).
- Each pointer moves in one direction only, so one pass over the two lists is enough. We do not need binary search.

**Complexity:** Time O(2^n × n), because sorting is the main cost. The two-pointer pass itself is linear. Space O(2^n). Here `n` is at most 15.

## Code

```cpp
class Solution {
public:
    int minimumDifference(vector<int>& nums) {
        int halfSize = nums.size() / 2;

        long long total = 0;
        for (int number : nums) total += number;

        // leftSums[k] = sums of left-half subsets that have k elements
        // rightSums[k] = same for the right half
        vector<vector<int>> leftSums(halfSize + 1);
        vector<vector<int>> rightSums(halfSize + 1);

        // Try every subset of each half using a bit mask
        for (int mask = 0; mask < (1 << halfSize); mask++) {
            int leftSum = 0, rightSum = 0;
            for (int bit = 0; bit < halfSize; bit++) {
                if (mask & (1 << bit)) {
                    leftSum += nums[bit];
                    rightSum += nums[halfSize + bit];
                }
            }
            int count = __builtin_popcount(mask);  // number of chosen elements
            leftSums[count].push_back(leftSum);
            rightSums[count].push_back(rightSum);
        }

        // Sort every group, because two pointers need sorted lists
        for (int k = 0; k <= halfSize; k++) {
            sort(leftSums[k].begin(), leftSums[k].end());
            sort(rightSums[k].begin(), rightSums[k].end());
        }

        long long minDifference = LLONG_MAX;

        for (int leftCount = 0; leftCount <= halfSize; leftCount++) {
            vector<int>& leftGroup = leftSums[leftCount];
            vector<int>& rightGroup = rightSums[halfSize - leftCount];

            int leftIndex = 0;                  // starts at the smallest left sum
            int rightIndex = rightGroup.size() - 1;  // starts at largest right sum

    while (leftIndex < (int)leftGroup.size() && rightIndex >= 0) {
    long long chosen = (long long)leftGroup[leftIndex] + rightGroup[rightIndex];
    long long difference = llabs(total - 2 * chosen);
    minDifference = min(minDifference, difference);

    if (2 * chosen < total) {
                    // Sum is too small, so take a bigger left sum
                    leftIndex++;
    } else {
                    // Sum is too big (or equal), so take a smaller right sum
                    rightIndex--;
                }
            }
    }

        return (int)minDifference;
    }
};
```

## Dry run

Input: `nums = [3, 9, 7, 3]`. `halfSize = 2`, `total = 22`.

Left half = `[3, 9]`, right half = `[7, 3]`.

Sorted subset sums grouped by count:

- `leftSums`: count 0 → `{0}`, count 1 → `{3, 9}`, count 2 → `{12}`
- `rightSums`: count 0 → `{0}`, count 1 → `{3, 7}`, count 2 → `{10}`

**leftCount = 0** (left group `{0}`, right group with 2 elements `{10}`)

- i = 0, j = 0: chosen = 0 + 10 = 10. Difference = `|22 - 20| = 2`. Best = 2.
- `2 × 10 = 20 < 22`, so move `i` to 1. Now `i` is outside the list, so stop.

**leftCount = 1** (left group `{3, 9}`, right group with 1 element `{3, 7}`)

- i = 0, j = 1: chosen = 3 + 7 = 10. Difference = 2. Best = 2.
    - `20 < 22`, so move `i` to 1.
- i = 1, j = 1: chosen = 9 + 7 = 16. Difference = `|22 - 32| = 10`. Best stays 2.
    - `32 >= 22`, so move `j` to 0.
- i = 1, j = 0: chosen = 9 + 3 = 12. Difference = `|22 - 24| = 2`. Best stays 2.
    - `24 >= 22`, so move `j` to -1. Stop.

**leftCount = 2** (left group `{12}`, right group with 0 elements `{0}`)

- i = 0, j = 0: chosen = 12 + 0 = 12. Difference = `|22 - 24| = 2`. Best stays 2.
- `24 >= 22`, so move `j` to -1. Stop.

**Result:** `2`, which matches the expected output.

## Binary search vs two pointers

|Point|Binary search|Two pointers|
|---|---|---|
|Sorting needed|Right groups only|Both left and right groups|
|Matching step|O(log) for each left sum|O(1) amortised for each step|
|Total time|O(2^n × n)|O(2^n × n)|

Both have the same total time. Two pointers has a simpler matching step and no need for `partition_point`.