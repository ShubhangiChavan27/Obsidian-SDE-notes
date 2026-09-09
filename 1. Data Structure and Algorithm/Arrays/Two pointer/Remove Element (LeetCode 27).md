## Problem

Given an array `nums` and a value `val`, remove all occurrences of `val` **in-place**. The order of elements may change. Return `k`, the number of elements not equal to `val`. The first `k` elements of `nums` must hold those elements.

## Original Attempt (Had Bugs)

```cpp
class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int n = nums.size();
        for (int i = 0; i < n; i++) {
            if (nums[i] == val) 
            {
            if (nums[i] == nums[i+1] || nums[i-1] == nums[i]) nums[i] = nums[i+2];
            else nums[i] = nums[i+1];
            }
        }
        return nums.size();
    }
};
```

### Issues Found

1. **Index out of bounds** — `nums[i+1]` and `nums[i+2]` can go past the last valid index when `i` is near the end.
2. **Wrong return value** — `nums.size()` always returns the original array size, not `k` (the count of valid elements).
3. **Broken shifting logic** — moving one element at a time when a match is found does not correctly compact all valid elements to the front, especially with repeated or trailing matches.

## Correct Solution: Two-Pointer Technique

```cpp
class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int k = 0; // write pointer: position for the next valid element

        // read pointer i scans the whole array
        for (int i = 0; i < nums.size(); i++) {
            // keep the element only if it is not the value to remove
            if (nums[i] != val) {
                nums[k] = nums[i]; // place valid element at position k
                k++;               // move write pointer forward
            }
            // if nums[i] == val, skip it (do nothing)
        }

        return k; // k = count of elements not equal to val
    }
};
```

## Logic Explanation

Think of ==`k` as a **write pointer** and `i` as a **read pointer**:==

- `i` reads every element in the array, from start to end.
- `k` only advances when a "keep-worthy" element (not equal to `val`) is found.
- Since `k` never moves faster than `i`, we never overwrite an element before it has been read.

### Trace: `nums = [3,2,2,3]`, `val = 3`

|i|nums[i]|Equal to val?|Action|k after|
|---|---|---|---|---|
|0|3|Yes|skip|0|
|1|2|No|nums[0] = 2, k++|1|
|2|2|No|nums[1] = 2, k++|2|
|3|3|Yes|skip|2|

Final array: `[2,2,2,3]` (only the first `k = 2` elements matter). Return `k = 2` — matches expected output.

## Complexity

- **Time:** O(n) — single pass through the array.
- **Space:** O(1) — in-place, no extra array used.

## Pattern Tag

#TwoPointers #InPlaceModification #ArrayCompaction