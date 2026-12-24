## Problem

Given a binary array `nums`, return the maximum length of a contiguous subarray that has an equal number of `0` and `1`.

**Example 1**

```
Input: nums = [0,1]
Output: 2
Explanation: [0, 1] is the longest contiguous subarray with an equal number of 0 and 1.
```

**Example 2**

```
Input: nums = [0,1,0]
Output: 2
Explanation: [0, 1] (or [1, 0]) is a longest contiguous subarray with equal number of 0 and 1.
```

## Error in the first code

This loop does not change the array:

```cpp
for(int val : nums){
    if(val == 0) val = -1;
}
```

`val` is a **copy** of each element. Changing the copy does not change `nums`. So the zeros stay as `0`, and the sum is wrong.

Two ways to fix it:

1. Use a reference: `for(int &val : nums)`.
2. Better: do not change the input. Add `-1` or `+1` while calculating the sum.

## Logic

1. Treat each `0` as `-1` and each `1` as `+1`.
2. Keep a running sum (prefix sum).
3. A subarray has equal 0s and 1s when its sum is `0`.
4. If the same running sum appears at two positions, the numbers between them add up to `0`. That part is a valid subarray.
5. Store only the **first** index where each sum appears. The first index gives the longest length.
6. If the running sum is `0` at index `i`, the whole part from index `0` to `i` is valid, so the length is `i + 1`.

## Code

```cpp
class Solution {
public:
    int findMaxLength(vector<int>& nums) {
        int totalElements = nums.size();
        int runningSum = 0;      // +1 for each 1, -1 for each 0
        int maxLength = 0;       // best answer found so far

        // key: running sum, value: first index where this sum appeared
        unordered_map<int, int> firstIndexOfSum;

        for (int i = 0; i < totalElements; i++) {
            // Treat 0 as -1 and 1 as +1
            runningSum += (nums[i] == 0) ? -1 : 1;

            if (runningSum == 0) {
                // Whole prefix [0..i] has equal 0s and 1s
                maxLength = i + 1;
            }
            else if (firstIndexOfSum.count(runningSum)) {
                // Same sum seen before, so the part between has sum 0
                maxLength = max(maxLength, i - firstIndexOfSum[runningSum]);
            }
            else {
                // Save only the first time we see this sum
                firstIndexOfSum[runningSum] = i;
            }
        }
        return maxLength;
    }
};
```

```
for(int &val:nums){        //without & nums won't change
            if(val==0) val=-1;
        }
```
## Dry run

`nums = [0, 1, 0]`, which becomes `-1, +1, -1`

|i|value|runningSum|action|maxLength|
|---|---|---|---|---|
|0|-1|-1|first time, store index 0|0|
|1|+1|0|sum is 0, length = 2|2|
|2|-1|-1|seen at index 0, length = 2 - 0 = 2|2|

Answer: `2`

## Complexity

- **Time:** O(n), one pass through the array.
- **Space:** O(n), for the hash map.

> [!tip] Key idea to remember Change the problem from "equal count of 0 and 1" to "subarray with sum 0". Then use a prefix sum with a hash map of first indices.