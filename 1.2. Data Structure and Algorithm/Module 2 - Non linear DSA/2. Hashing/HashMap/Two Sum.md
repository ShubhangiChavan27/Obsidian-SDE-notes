## Problem

You are given an array of integers `nums` and an integer `target`. Return the indices of the two numbers that add up to `target`.

- Each input has exactly one solution.
- You may not use the same element twice.
- You can return the answer in any order.

**Example 1**

- Input: `nums = [2,7,11,15]`, `target = 9`
- Output: `[0,1]`
- Explanation: `nums[0] + nums[1] == 9`, so we return `[0, 1]`.

## Logic Explanation

The slow way is to check every pair of numbers. That takes O(n^2) time. We can do better with an `unordered_map`.

For each number, the other number we need is `target - current number`. We call it the needed value. So the question is: "Did we already see the needed value?" A hash map answers this in O(1) time on average.

1. Create an `unordered_map` that stores each number we have seen, together with its index.
2. Go through `nums` from left to right.
3. For the current number, calculate `neededValue = target - nums[currentIndex]`.
4. Look for `neededValue` in the map.
    - If it is there, we found the pair. Return the stored index and `currentIndex`.
    - If it is not there, store the current number and its index in the map.
5. The problem guarantees one solution, so we will always return inside the loop.

> [!tip] Why we check before we store We look in the map first and add the current number after. This way, the current element can never match with itself, so we never use the same element twice.

## Code

```cpp
#include <vector>
#include <unordered_map>
using namespace std;

class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        // Maps a number to the index where we saw it
        unordered_map<int, int> valueToIndex;

        int totalNumbers = nums.size();

        for (int currentIndex = 0; currentIndex < totalNumbers; currentIndex++) {
        // The number that must appear with nums[currentIndex] to reach the target
            int neededValue = target - nums[currentIndex];

            // Check if we already saw the needed value
            auto foundItem = valueToIndex.find(neededValue);
            if (foundItem != valueToIndex.end()) {
                // foundItem->second is the index of the needed value
                return {foundItem->second, currentIndex};
            }

            // Not found yet, so remember the current number for later
            valueToIndex[nums[currentIndex]] = currentIndex;
        }

        // The problem guarantees one solution, so we should not reach here
        return {};
    }
};
```

## Dry Run

**Input:** `nums = [2,7,11,15]`, `target = 9`

|Step|currentIndex|nums[currentIndex]|neededValue|Map before|Action|
|---|---|---|---|---|---|
|1|0|2|7|`{}`|7 is not in the map, so store `2 -> 0`|
|2|1|7|2|`{2:0}`|2 is in the map at index 0, so return `[0, 1]`|

**Input:** `nums = [3,3]`, `target = 6`

- Index 0: the needed value is 3. The map is empty, so store `3 -> 0`.
- Index 1: the needed value is 3. It is in the map at index 0, so return `[0, 1]`.
- This shows that repeated numbers work correctly.

## Complexity

|Type|Value|Reason|
|---|---|---|
|Time|O(n)|We go through the array one time. Each map search and insert takes O(1) on average|
|Space|O(n)|In the worst case, we store all n numbers in the map|

## Notes

- The brute force method uses two loops. It needs O(n^2) time but only O(1) extra space.
- The hash map method uses more memory to get a faster running time. This is a common trade-off.
- The same idea of =="store what you have seen and look for the complement==" is useful in many problems.

**Related** :
[[Two Sum - Sort and Two Pointers]]
[[Two Sum II - Input Array Is Sorted]]