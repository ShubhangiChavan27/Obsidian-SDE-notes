## Problem

Given an integer array `nums` and an integer `k`, return the total number of subarrays whose sum is equal to `k`.

A subarray is a continuous, non-empty part of the array.

**Example**

```
Input:  nums = [1, 1, 1], k = 2
Output: 2
```

The two subarrays are `[1, 1]` (index 0 to 1) and `[1, 1]` (index 1 to 2).

---
## Key Idea

Use a **prefix sum**. The prefix sum at index `i` is the sum of all elements from index 0 to `i`.

The sum of a subarray from `j + 1` to `i` is:

```
sum(j + 1 .. i) = prefixSum[i] - prefixSum[j]
```

We want this to be equal to `k`, so:

```
prefixSum[j] = prefixSum[i] - k
```

So, at each index `i`, we ask one question:

> How many earlier prefix sums are equal to `currentPrefixSum - k`?

Each such earlier prefix sum gives one valid subarray that ends at `i`.

We keep the count of every prefix sum seen so far in an `unordered_map`. This gives us the answer to the question in O(1) average time.

---
## Why we store `{0 : 1}` at the start

This handles subarrays that start at index 0.

If the current prefix sum is exactly `k`, then `currentPrefixSum - k = 0`. There must be one "empty prefix" with sum 0 to match it. So we start the map with `prefixCount[0] = 1`.

---
## Why not a sliding window?

A sliding window only works when all numbers are positive. Here, `nums` can contain negative numbers and zeros. The sum can go up and down, so we cannot decide when to move the left side of the window. The prefix sum with a hash map works for all integers.

---
## Steps

1. Create `prefixCount` and set `prefixCount[0] = 1`.
2. Set `currentPrefixSum = 0` and `totalSubarrays = 0`.
3. For each number in `nums`:
    1. Add the number to `currentPrefixSum`.
    2. Compute `neededPrefix = currentPrefixSum - k`.
    3. If `neededPrefix` is in the map, add its count to `totalSubarrays`.
    4. Increase the count of `currentPrefixSum` in the map by 1.
4. Return `totalSubarrays`.

Important: update the map **after** checking, not before. If `k = 0`, updating first would count an empty subarray by mistake.

---
## Code (C++)

```cpp
#include <vector>
#include <unordered_map>
using namespace std;

class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        // Key   = a prefix sum value
        // Value = how many times this prefix sum has appeared so far
        unordered_map<int, int> prefixCount;

        // An empty prefix has sum 0. This helps when a subarray starts at index 0.
        prefixCount[0] = 1;

        int currentPrefixSum = 0;   // Sum of elements from index 0 to current index
        int totalSubarrays = 0;     // Final answer

        for (int value : nums) {
            // Extend the prefix sum with the current element
            currentPrefixSum += value;

            // The earlier prefix sum that would make a subarray with sum k
            int neededPrefix = currentPrefixSum - k;

            // If we have seen that prefix sum before, each occurrence
            // gives one valid subarray that ends at the current index
            auto found = prefixCount.find(neededPrefix);
            if (found != prefixCount.end()) {
                totalSubarrays += found->second;
            }

            // Save the current prefix sum for future indexes
            prefixCount[currentPrefixSum]++;
        }

        return totalSubarrays;
    }
};
```

---
## Dry Run

Input: `nums = [1, 1, 1]`, `k = 2`

Start: `prefixCount = {0: 1}`, `currentPrefixSum = 0`, `totalSubarrays = 0`

| Index | value | currentPrefixSum | neededPrefix (current - k) | Found in map? | totalSubarrays | prefixCount after update |
| ----- | ----- | ---------------- | -------------------------- | ------------- | -------------- | ------------------------ |
| 0     | 1     | 1                | -1                         | No            | 0              | {0:1, 1:1}               |
| 1     | 1     | 2                | 0                          | Yes (1 time)  | 1              | {0:1, 1:1, 2:1}          |
| 2     | 1     | 3                | 1                          | Yes (1 time)  | 2              | {0:1, 1:1, 2:1, 3:1}     |

Answer: **2**

---
## Complexity

|Type|Value|Reason|
|---|---|---|
|Time|O(n)|One pass over the array; map operations are O(1) average|
|Space|O(n)|In the worst case, all prefix sums are different|

---
## Edge Cases

- **Negative numbers:** `nums = [1, -1, 0]`, `k = 0` gives 3 subarrays. The map handles this correctly.
- **k = 0 with zeros:** `nums = [0, 0, 0]`, `k = 0` gives 6 subarrays. This is why the map is updated after the check.
- **Single element equal to k:** `nums = [5]`, `k = 5` gives 1. The starting entry `{0: 1}` makes this work.
- **No valid subarray:** the answer is 0.

---
## Brute Force vs This Solution

|Approach|Time|Space|Works with negatives?|
|---|---|---|---|
|Check all subarrays|O(n^2)|O(1)|Yes|
|Sliding window|O(n)|O(1)|No|
|Prefix sum + hash map|O(n)|O(n)|Yes|

---
## Remember

- Pattern name: **prefix sum + hash map of counts**
- Formula: `neededPrefix = currentPrefixSum - k`
- Always start with `{0: 1}`.
- Check the map first, then update it.
- Related problems: Two Sum, Continuous Subarray Sum, Subarray Sums Divisible by K, Longest Subarray with Sum K