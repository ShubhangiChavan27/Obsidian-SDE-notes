## Problem

Given an array of integers `nums` sorted in non-decreasing order, find the starting and ending position of a given target value.

If target is not found in the array, return `[-1, -1]`.

You must write an algorithm with O(log n) runtime complexity.

## Issues in the Original Code

1. `if(mid<target)` compares the index `mid` to `target`, instead of comparing the value at that index. It should be `if(input[mid] < target)`.
2. `mid` was declared inside the `while` loop, so it does not exist outside the loop. `return mid;` would not compile.
3. The function returns `vector<int>`, but a single `int` (`mid`) was being returned.
4. Only one binary search was written. To get both the first and last position, two binary searches are needed: one that pushes toward the left when it finds a match, and one that pushes toward the right.

## Logic

Run binary search twice on the same array:

- **First occurrence search**: when `nums[mid] == target`, save `mid` as a possible answer, but keep searching the left half (`high = mid - 1`) to see if an earlier match exists.
- **Last occurrence search**: when `nums[mid] == target`, save `mid` as a possible answer, but keep searching the right half (`low = mid + 1`) to see if a later match exists.

If the first search finds no match at all, the target is not in the array, so `[-1, -1]` can be returned right away without running the second search.

## Corrected Code

```cpp
class Solution {
public:
    vector<int> solve(vector<int>& nums, int target) {
        int firstPosition = findBound(nums, target, true);

        // If the target does not exist at all, no need to search again
        if (firstPosition == -1) {
            return {-1, -1};
        }

        int lastPosition = findBound(nums, target, false);
        return {firstPosition, lastPosition};
    }

private:
    // Finds either the leftmost or the rightmost index of target.
    // findFirst = true  -> looks for the first occurrence
    // findFirst = false -> looks for the last occurrence
    int findBound(vector<int>& nums, int target, bool findFirst) {
        int low = 0;
        int high = nums.size() - 1;
        int result = -1;   // -1 means "not found yet"

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (nums[mid] == target) {
                result = mid;              // this is a valid match, record it

                if (findFirst) {
                    high = mid - 1;         // keep checking the left side for an earlier match
                } else {
                    low = mid + 1;          // keep checking the right side for a later match
                }
            }
            else if (nums[mid] < target) {
                low = mid + 1;              // target is further right
            }
            else {
                high = mid - 1;             // target is further left
            }
        }

        return result;
    }
};
```

## Complexity

- **Time**: O(log n) — two binary searches, each cutting the search space in half.
- **Space**: O(1) — no extra data structures used.