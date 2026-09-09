## Problem

An array sorted in ascending order is rotated between `1` and `n` times. Given the rotated array `nums` with ==unique== elements, return the minimum element. Must run in O(log n) time.

Example: `[0,1,2,4,5,6,7]` rotated 4 times becomes `[4,5,6,7,0,1,2]`.

## Idea

The ==minimum element== is the one point in the array ==where the order "breaks"== — that is, the point where a smaller value follows a larger value. If the array has not broken at all (it is still fully sorted), then the first element is the minimum.

We use binary search to find this break point:

1. Compare the middle element with the last element.
2. If the middle element is greater than the last element, the break point (and so the minimum) must be somewhere to the right of `mid`. Move `left` to `mid + 1`.
3. If the middle element is less than or equal to the last element, the right side from `mid` to the end is already sorted normally, so the break point (or the minimum) is at `mid` or to the left of it. Move `right` to `mid`.
4. Keep narrowing until `left` and `right` meet. That position holds the minimum.

This keeps cutting the search space in half each time, so it stays O(log n).

## C++ Code

```cpp
#include <vector>
using namespace std;

int findMin(vector<int>& nums) {
    int left = 0, right = nums.size() - 1;

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] > nums[right]) {
            // Minimum is to the right of mid
            left = mid + 1;
        } else {
            // Minimum is at mid or to the left of mid
            right = mid;
        }
    }

    return nums[left];
}
```

## Pseudocode Walkthrough

**1. Set up two pointers**

```
left = 0
right = length(nums) - 1
```

`left` and `right` mark the current range being searched. At the start, this is the whole array.

**2. Loop until the pointers meet**

```
while left < right:
```

Note this uses `left < right`, not `left <= right`. When `left` equals `right`, there is only one element left, and that element must be the minimum, so the loop can stop.

**3. Find the middle position**

```
mid = left + (right - left) / 2
```

Written this way to avoid integer overflow when `left` and `right` are large.

**4. Compare the middle element with the last element**

```
if nums[mid] > nums[right]:
    left = mid + 1
else:
    right = mid
```

- If `nums[mid] > nums[right]`, this means the array is still "out of order" somewhere between `mid` and `right`. This tells us the break point (where the minimum sits) has not happened yet by `mid`, so it must be further to the right. We move `left` to `mid + 1` to search that side.
    
- If `nums[mid] <= nums[right]`, this means the section from `mid` to `right` is already sorted normally, with no break in it. Since there is no break on the right side, the minimum must be at `mid` itself or somewhere to its left. We move `right` to `mid` (not `mid - 1`, because `mid` itself could still be the minimum, so we cannot rule it out).
    

**5. When the loop ends**

```
return nums[left]
```

At this point `left` equals `right`, and this position holds the minimum element.

## Example Trace

`nums = [4,5,6,7,0,1,2]`

- `left = 0, right = 6, mid = 3` → `nums[mid] = 7`, `nums[right] = 2`. Since `7 > 2`, the minimum is to the right → `left = mid + 1 = 4`.
- `left = 4, right = 6, mid = 5` → `nums[mid] = 1`, `nums[right] = 2`. Since `1 <= 2`, the minimum is at `mid` or to the left → `right = mid = 5`.
- `left = 4, right = 5, mid = 4` → `nums[mid] = 0`, `nums[right] = 1`. Since `0 <= 1`, the minimum is at `mid` or to the left → `right = mid = 4`.
- `left = 4, right = 4` → loop ends. Return `nums[4] = 0`.

## Why `right = mid` and not `right = mid - 1`

This is a common point of confusion, especially when comparing this problem with "Search in Rotated Sorted Array."

**In "Search in Rotated Sorted Array":**

```cpp
if (nums[left] <= target && target < nums[mid]) {
    right = mid - 1;
}
```

Here, `nums[mid] == target` was already checked at the top of the loop and it failed. So we know for certain that `mid` is not the answer. There is no reason to keep `mid` in the range anymore, so it is safe to exclude it with `mid - 1`.

**In this problem (Find Minimum):**

```cpp
if (nums[mid] > nums[right]) {
    left = mid + 1;
} else {
    right = mid;
}
```

Here, there is no check like `nums[mid] == target`. We only compare `nums[mid]` with `nums[right]` to figure out which side the minimum could be on.

When `nums[mid] <= nums[right]`, all we know is: the minimum is either at `mid`, or somewhere to the left of `mid`. We have not ruled out `mid` itself as being the minimum. If we set `right = mid - 1`, we could accidentally throw away the actual answer.

So we keep `mid` inside the search range by writing `right = mid`, and let future iterations keep testing it against smaller and smaller ranges until only one element is left.

**Why the loop is `left < right` here, but `left <= right` earlier**

Because we always keep `mid` as a possible answer here, using `left <= right` together with `right = mid` could cause the loop to stop making progress (for example, if `left = 4, right = 5`, `mid` computes to `4`, and `right` is set back to `4` — no shrinking would happen if the loop kept running with `<=`). Using `left < right` guarantees the loop always ends with exactly one element remaining, and that element must be the minimum, so it is safe to return `nums[left]` at the end.

**Simple rule of thumb**

- If `mid` has just been confirmed as _not_ the answer, exclude it: use `mid - 1` or `mid + 1`.
- If `mid` has _not_ been ruled out as the answer, keep it in play: use `right = mid`, paired with `left < right` in the loop.

## Complexity

- Time: O(log n) — the search range is cut in half at every step.
- Space: O(1) — only a few variables are used.