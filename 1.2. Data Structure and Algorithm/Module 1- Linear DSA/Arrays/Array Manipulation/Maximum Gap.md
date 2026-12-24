## Problem

Given an integer array `nums`, return the maximum difference between two successive elements in its sorted form. If the array has fewer than two elements, return `0`.

The algorithm must run in **linear time** and use **linear extra space**.

Example: `nums = [3,6,9,1]` gives `3`. The sorted array is `[1,3,6,9]`, and the largest difference between neighbours is 3.

---
## Approach 1: Sorting (your solution)

### Logic

1. If there are fewer than 2 elements, return 0.
2. Sort the array.
3. Compare each pair of neighbours and keep the largest difference.

### Complexity

- Time: O(n log n), because of sorting.
- Space: O(1) extra (sorting is done in place).

### Important note

This does **not** meet the problem rule (linear time). It is accepted by LeetCode, but in an interview you should explain that the optimal solution is Approach 2.

### Code

```cpp
class Solution {
public:
    int maximumGap(vector<int>& nums) {
        int n = nums.size();
        if (n < 2) return 0;              // edge case: no neighbours exist

        sort(nums.begin(), nums.end());

        int maxGap = 0;
        for (int i = 0; i < n - 1; i++) {
            int gap = nums[i + 1] - nums[i];   // difference of two neighbours
            maxGap = max(maxGap, gap);
        }
        return maxGap;
    }
};
```

Small improvement: check `n < 2` before sorting, so we do not sort for nothing.

---
## Approach 2: Bucket Sort with Pigeonhole Principle (optimal)

### Logic

Let `minVal` and `maxVal` be the smallest and largest numbers, and `n` the array size.

1. There are `n` numbers, so there are `n - 1` gaps between neighbours in sorted order.
2. The total distance is `maxVal - minVal`. If all gaps were equal, each gap would be `(maxVal - minVal) / (n - 1)`.
3. So the **maximum gap is at least** this average value. (The largest gap cannot be smaller than the average gap.)
4. Choose a bucket size equal to this average (rounded down, at least 1). Then the maximum gap can **never be inside one bucket**. It must be between two different buckets.
5. So for each bucket we only store the **smallest** and **largest** number in it. We do not need to sort inside buckets.
6. Scan the buckets from left to right. For each non-empty bucket, the gap is: `bucketMin of current bucket - bucketMax of the last non-empty bucket`. Keep the largest one.

### Steps

1. If `n < 2`, return 0.
2. Find `minVal` and `maxVal`. If they are equal, return 0.
3. `bucketSize = max(1, (maxVal - minVal) / (n - 1))`
4. `bucketCount = (maxVal - minVal) / bucketSize + 1`
5. For each number, `index = (num - minVal) / bucketSize`. Update that bucket's min and max.
6. Scan buckets, skip empty ones, and compute gaps between neighbouring non-empty buckets.

### Complexity

- Time: O(n)
- Space: O(n) for the buckets

### Code

```cpp
class Solution {
public:
    int maximumGap(vector<int>& nums) {
        int n = nums.size();
        if (n < 2) return 0;

        int minVal = *min_element(nums.begin(), nums.end());
        int maxVal = *max_element(nums.begin(), nums.end());
        if (minVal == maxVal) return 0;          // all numbers are the same

        // Size of each bucket (at least 1 to avoid division by zero)
        int bucketSize = max(1, (maxVal - minVal) / (n - 1));
        int bucketCount = (maxVal - minVal) / bucketSize + 1;

        // For each bucket we keep only its smallest and largest number
        vector<int> bucketMin(bucketCount, INT_MAX);
        vector<int> bucketMax(bucketCount, INT_MIN);

        // Put each number into its bucket
        for (int num : nums) {
            int index = (num - minVal) / bucketSize;
            bucketMin[index] = min(bucketMin[index], num);
            bucketMax[index] = max(bucketMax[index], num);
        }

        int maxGap = 0;
        int previousMax = minVal;                // largest value of the last non-empty bucket

        for (int i = 0; i < bucketCount; i++) {
            if (bucketMin[i] == INT_MAX) continue;   // empty bucket, skip

            // Gap between this bucket and the previous non-empty bucket
            maxGap = max(maxGap, bucketMin[i] - previousMax);
            previousMax = bucketMax[i];
        }
        return maxGap;
    }
};
```

---

## Dry Run

Input: `nums = [3, 6, 9, 1]`

**Setup**

- `n = 4`
- `minVal = 1`, `maxVal = 9`
- `bucketSize = max(1, (9 - 1) / (4 - 1)) = max(1, 8 / 3) = max(1, 2) = 2`
- `bucketCount = (9 - 1) / 2 + 1 = 5`

**Placing numbers into buckets** (`index = (num - 1) / 2`)

|num|calculation|index|
|---|---|---|
|3|(3 - 1) / 2 = 1|1|
|6|(6 - 1) / 2 = 2|2|
|9|(9 - 1) / 2 = 4|4|
|1|(1 - 1) / 2 = 0|0|

**Buckets after placing**

|index|bucketMin|bucketMax|
|---|---|---|
|0|1|1|
|1|3|3|
|2|6|6|
|3|empty|empty|
|4|9|9|

**Scanning** (start: `previousMax = 1`, `maxGap = 0`)

|bucket|action|gap = bucketMin - previousMax|maxGap|previousMax|
|---|---|---|---|---|
|0|non-empty|1 - 1 = 0|0|1|
|1|non-empty|3 - 1 = 2|2|3|
|2|non-empty|6 - 3 = 3|3|6|
|3|empty, skip|-|3|6|
|4|non-empty|9 - 6 = 3|3|9|

**Answer: 3** (correct)

### Dry run of Approach 1 on the same input

- Sorted: `[1, 3, 6, 9]`
- i = 0: gap = 3 - 1 = 2, maxGap = 2
- i = 1: gap = 6 - 3 = 3, maxGap = 3
- i = 2: gap = 9 - 6 = 3, maxGap stays 3
- Answer: 3

### Edge cases

- `[10]` returns 0 (fewer than 2 elements).
- `[5, 5, 5]` returns 0 (`minVal == maxVal`).
- `[1, 10000000]` with `n = 2`: `bucketSize = 9999999`, two buckets, gap = 9999999.

---

## Key Takeaways

- The pigeonhole idea: the largest gap is at least the average gap, so it cannot hide inside a bucket.
- Store only min and max per bucket. This removes the need to sort.
- Use `max(1, ...)` for bucket size to avoid division by zero.
- Sorting gives O(n log n). Bucket method gives O(n) time and O(n) space, which matches the problem rule.