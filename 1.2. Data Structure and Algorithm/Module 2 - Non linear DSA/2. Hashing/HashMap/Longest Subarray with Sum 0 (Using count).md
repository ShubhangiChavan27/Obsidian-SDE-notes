## Problem

Given an array with positive and negative integers, find the length of the longest continuous subarray whose sum is 0.

Example:

- Input: `[15, -2, 2, -8, 1, 7, 10, 23]`
- Output: `5` (subarray `[-2, 2, -8, 1, 7]`)

## Logic Explanation

**Key idea:**  ==Prefix Sum with a hash map.==

If the same prefix sum appears at index `j` and later at index `i`, the elements from `j + 1` to `i` add up to 0. The length is `i - j`.

```
prefix[i] == prefix[j]   →   sum of arr[j+1 ... i] = 0   →   length = i - j
```

**Why store only the first index?** For the ==longest== subarray, `j` must be as small as possible. So we save the index only the first time we see a prefix sum, and we never update it.

**Steps:**

1. Keep `prefixSum` and a map `firstIndexOfSum` (prefix sum → first index).
2. Add `arr[i]` to `prefixSum`.
3. If `prefixSum == 0`, the subarray from index 0 to `i` has sum 0. Length is `i + 1`.
4. Else if `firstIndexOfSum.count(prefixSum)` is 1, the sum was seen before. Length is `i - firstIndexOfSum[prefixSum]`. Update `maxLength`.
5. Else, save `prefixSum → i`.
6. Return `maxLength`.
## How count Works

|Call|Returns|Meaning|
|---|---|---|
|`map.count(key)`|1|The key exists|
|`map.count(key)`|0|The key does not exist|

An `unordered_map` cannot have duplicate keys, so `count` gives only 0 or 1. Both values work directly inside an `if` condition.

## Code (C++)

```cpp
class Solution {
  public:
    int maxLength(vector<int>& arr) {
        int n = arr.size();

        long long prefixSum = 0;   // running sum from index 0 to i
        int maxLength = 0;         // longest zero sum subarray found so far

        // Maps a prefix sum to the FIRST index where it appeared
        unordered_map<long long, int> firstIndexOfSum;

        for (int i = 0; i < n; i++) {
            prefixSum += arr[i];

            if (prefixSum == 0) {
                // Subarray from index 0 to i has sum 0
                maxLength = i + 1;
            }
            else if (firstIndexOfSum.count(prefixSum)) {
                // Same prefix sum seen before: the part between has sum 0
                int currentLength = i - firstIndexOfSum[prefixSum];
                maxLength = max(maxLength, currentLength);
            }
            else {
                // First time we see this prefix sum: save its index
                firstIndexOfSum[prefixSum] = i;
            }
        }

        return maxLength;
    }
};
```

## Dry Run

Array: `[15, -2, 2, -8, 1, 7, 10, 23]`

|Index|Element|Prefix Sum|count result|Length found|maxLength|
|---|---|---|---|---|---|
|0|15|15|0, store index 0|–|0|
|1|-2|13|0, store index 1|–|0|
|2|2|15|1 (index 0)|2 - 0 = 2|2|
|3|-8|7|0, store index 3|–|2|
|4|1|8|0, store index 4|–|2|
|5|7|15|1 (index 0)|5 - 0 = 5|5|
|6|10|25|0, store index 6|–|5|
|7|23|48|0, store index 7|–|5|

**Answer: 5**

## Complexity

- **Time:** O(n). One pass over the array. Each map operation takes O(1) on average.
- **Space:** O(n). The map can store one entry for each element.

## Revision Summary

**One line to remember:** Same prefix sum at two indexes means the part between them has sum 0.

**Pattern template:**

1. Running `prefixSum`.
2. Map from `prefixSum` to first index.
3. Check the map before saving.
4. Never overwrite an existing index.

## Mistakes to Avoid

|Mistake|Correct way|
|---|---|
|Using Java methods `containsKey` and `get`|Use `count` and `[]` in C++|
|Writing `Sum` instead of `sum`|C++ is case sensitive. Use one exact name|
|Using `if (map.find(x))`|`find` returns an iterator, not a bool. Use `count`, or compare with `end()`|
|Using `unordered_map<int, int>` with a `long long` sum|Match the types: `unordered_map<long long, int>`|
|Using `int` for the sum|Use `long long` to avoid overflow|
|Forgetting the `prefixSum == 0` case|This case means the subarray starts at index 0|

## count vs find

- `count(key)`: shorter and easy to read. Use it when you only need to know if the key exists.
- `find(key)`: returns an iterator, so you can read the value without a second lookup. Slightly faster.

## Related Notes

- [[Prefix Sum]]
- [[Hashing]]
- [[Subarray with Given Sum]]
- [[Count Subarrays with Sum K]]
- [[11. Longest Subarray with Sum K]]