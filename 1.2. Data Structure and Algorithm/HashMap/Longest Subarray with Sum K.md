## Problem

Given an array `arr` (it can have negative numbers) and an integer `k`, find the length of the longest subarray whose sum is equal to `k`. If no such subarray exists, return 0.

Example:

- Input: `arr = [10, 5, 2, 7, 1, -10]`, `k = 15`
- Output: `6`
- Subarrays with sum 15: `[10, 5]`, `[5, 2, 7, 1]`, `[10, 5, 2, 7, 1, -10]`. The longest has length 6.

## Logic

1. Let `prefixSum` be the sum of all elements from index 0 to `i`.
2. A subarray that ends at `i` has sum `k` when an earlier prefix has the value `prefixSum - k`. The elements between these two positions add up to `k`.
3. We keep a hash map: `prefix sum -> first index where it appeared`.
4. To get the longest subarray, we need the earliest index. So we save a prefix sum only the first time we see it.
5. If `prefixSum == k`, the subarray from index 0 to `i` is valid, and its length is `i + 1`. (This is the same as having `{0: -1}` in the map.)
6. Save the current prefix sum in a separate `if`. Do not put it in an `else if` chain, or it may be skipped.

## Code

```cpp
class Solution {
  public:
    int longestSubarray(vector<int>& arr, int k) {
        int n = arr.size();
        int prefixSum = 0;
        int maxLength = 0;

        // prefix sum -> first index where this prefix sum appeared
        unordered_map<int, int> firstIndex;

        for (int i = 0; i < n; i++) {
            prefixSum += arr[i];

            // Subarray from index 0 to i has sum k
            if (prefixSum == k) {
                maxLength = i + 1;
            }

            // Subarray after an earlier prefix (prefixSum - k) up to i has sum k
            if (firstIndex.count(prefixSum - k)) {
                maxLength = max(maxLength, i - firstIndex[prefixSum - k]);
            }

    // Save only the first occurrence, so the subarray stays as long as possible
            if (!firstIndex.count(prefixSum)) {
                firstIndex[prefixSum] = i;
            }
        }
        return maxLength;
    }
};
```

```
// Subarray after an earlier prefix (prefixSum - k) up to i has sum k
if (firstIndex.contains(prefixSum - k)) {
    maxLength = max(maxLength, i - firstIndex[prefixSum - k]);
}

// Save only the first occurrence, so the subarray stays as long as possible
if (!firstIndex.contains(prefixSum)) {
    firstIndex[prefixSum] = i;
}
```

**Note:** 
If your compiler is set to an older standard (C++17 or earlier), `.contains()` will not compile, and you should keep `.count()` instead. If you are not sure which standard you are compiling with, `.count()` is the safer choice.
## Dry run 1

Input: `arr = [10, 5, 2, 7, 1, -10]`, `k = 15`

|i|arr[i]|prefixSum|needed = prefixSum - k|found at|maxLength|
|---|---|---|---|---|---|
|0|10|10|-5|no|0|
|1|5|15|0|no (but prefixSum == k, length 2)|2|
|2|2|17|2|no|2|
|3|7|24|9|no|2|
|4|1|25|10|index 0, length 4|4|
|5|-10|15|0|no (but prefixSum == k, length 6)|6|

Output: `6`

## Dry run 2 (why a separate save step is needed)

Input: `arr = [1, 0, 1, 0, 0, 0]`, `k = 1`

|i|arr[i]|prefixSum|prefixSum == k|needed|found at|maxLength|
|---|---|---|---|---|---|---|
|0|1|1|yes|0|no|1|
|1|0|1|yes|0|no|2|
|2|1|2|no|1|index 0|2|
|3|0|2|no|1|index 0|3|
|4|0|2|no|1|index 0|4|
|5|0|2|no|1|index 0|5|

Output: `5`

The prefix sum `1` must be saved at index 0. An `else if` chain skips this save when `prefixSum == k`, and the code then returns 2 instead of 5.

## Mistakes to avoid

- Using `map[sum]` in the length. The correct lookup is `map[sum - k]`.
- Saving the prefix sum inside an `else if`. Use a separate `if`.
- Overwriting an old index with a later one. Save only the first index.

## Complexity

- Time: O(n) on average. One pass, and each map operation is O(1) on average.
- Space: O(n) for the map.

## Key points

- The sliding window method does not work when the array has negative numbers. Use prefix sum with a hash map.
- Save the first index of each prefix sum to get the longest length.
- The check `prefixSum == k` and the seed `firstIndex[0] = -1` do the same job. Use either one.

## Related

- [[Subarray Sum Equals K]]
- [[Longest Subarray with Sum Zero]]