## Problem

`nums` is sorted in ascending order with distinct values, then possibly left rotated at an unknown index `k`. Given `nums` after rotation and a `target`, return the index of `target`, or `-1` if it is not present. Must run in O(log n) time.

Example: `[0,1,2,4,5,6,7]` rotated left by 3 becomes `[4,5,6,7,0,1,2]`.
## Idea

Even though the whole array is not sorted after rotation, if you split it into two halves at any middle point, at least one of the two halves is always sorted normally. So at each step:

1. Find the middle element.
2. Check if it matches the target.
3. Figure out which half (left or right of middle) is sorted normally.
4. Check if the target falls inside that sorted half's value range.
5. Move the search into whichever half could contain the target.
6. Repeat until found or the range is empty.

This ==keeps cutting the search space in half each time==, so it stays O(log n), just like normal ==binary search.==    [[Binary search]]

## C++ Code

```cpp
#include <vector>
using namespace std;

int search(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target) {
            return mid;
        }

        if (nums[left] <= nums[mid]) {
            // Left half is sorted normally
            if (nums[left] <= target && target < nums[mid]) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        } else {
            // Right half is sorted normally
            if (nums[mid] < target && target <= nums[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
    }

    return -1;
}
```

## Pseudocode Walkthrough

**1. Set up two pointers**

```
left = 0
right = length(nums) - 1
```

`left` marks the start of the range still being searched, `right` marks the end. At the start, this covers the whole array.

**2. Loop while there is a range left**

```
while left <= right:
```

If `left` passes `right`, the whole array has been checked and the target was not found.

**3. Find the middle position**

```
mid = left + (right - left) / 2
```

Written this way instead of `(left + right) / 2` to avoid integer overflow when `left` and `right` are large.

**4. Check if the middle is the target**

```
if nums[mid] == target:
    return mid
```

**5. Decide which half is sorted normally**

```
if nums[left] <= nums[mid]:
```

If the value at `left` is less than or equal to the value at `mid`, the left half (from `left` to `mid`) is sorted normally. Otherwise, the right half (from `mid` to `right`) must be the sorted one.

**6a. If the left half is sorted normally**

```
if nums[left] <= target and target < nums[mid]:
    right = mid - 1
else:
    left = mid + 1
```

If the target falls inside the left half's value range, search the left half. Otherwise, search the right half.

**6b. If the right half is sorted normally**

```
if nums[mid] < target and target <= nums[right]:
    left = mid + 1
else:
    right = mid - 1
```

Same idea, but checking the right half's value range.

**7. If the loop ends without a match**

```
return -1
```

The target does not exist in the array.

## Example Trace

`nums = [4,5,6,7,0,1,2]`, `target = 0`

- `left = 0, right = 6, mid = 3` → `nums[mid] = 7`, not a match.
- `nums[left] = 4 <= nums[mid] = 7`, so the left half `[4,5,6,7]` is sorted.
- Is `4 <= 0 < 7`? No. Target is in the right half → `left = mid + 1 = 4`.
- `left = 4, right = 6, mid = 5` → `nums[mid] = 1`, not a match.
- `nums[left] = 0 <= nums[mid] = 1`, so the left half `[0,1]` is sorted.
- Is `0 <= 0 < 1`? Yes. Target is in this half → `right = mid - 1 = 4`.
- `left = 4, right = 4, mid = 4` → `nums[mid] = 0`, matches the target. Return `4`.

## Complexity

- Time: O(log n) — the search range is cut in half at every step.
- Space: O(1) — only a few variables are used.