## Problem

Given an array of integers `nums` sorted in non-decreasing order, find the starting and ending position of a given `target` value. If `target` is not found, return `[-1, -1]`. Must run in O(log n) time.

Example: `nums = [5,7,7,8,8,10]`, `target = 8` → Output: `[3,4]`

## Idea

A normal binary search finds _one_ occurrence of the target, but this problem needs the _first_ and _last_ occurrence. The trick is to run binary search twice, with a small tweak each time:

1. **Find the first position** — when the middle element equals the target, don't stop immediately. Instead, keep searching to the left, since there might be an earlier occurrence.
2. **Find the last position** — same idea, but keep searching to the right, since there might be a later occurrence.

Each search is still a standard binary search with O(log n) time, so doing it twice keeps the overall time at O(log n).

## C++ Code

```cpp
#include <vector>
using namespace std;

int findBound(vector<int>& nums, int target, bool findFirst) {
    int left = 0, right = nums.size() - 1;
    int result = -1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target) {
            result = mid;
            if (findFirst) {
                right = mid - 1; // keep searching left for an earlier occurrence
            } else {
                left = mid + 1;  // keep searching right for a later occurrence
            }
        } else if (nums[mid] < target) {
            left = mid + 1;         //Search later occurence
        } else {
            right = mid - 1;        //Search earlier occurence
        }
    }

    return result;
}

vector<int> searchRange(vector<int>& nums, int target) {
    int first = findBound(nums, target, true);
    if (first == -1) {
        return {-1, -1}; // target not present at all
    }
    int last = findBound(nums, target, false);
    return {first, last};
}
```

## Pseudocode Walkthrough

**1. Helper function: `findBound(nums, target, findFirst)`**

This does one binary search, but instead of stopping the moment it finds the target, it keeps narrowing the search further in one direction to find the boundary.

```
left = 0
right = length(nums) - 1
result = -1
```

`result` stores the best matching index found so far. It starts at `-1` in case the target is never found.

**2. Loop while there is a range left**

```
while left <= right:
    mid = left + (right - left) / 2
```

Same middle-finding logic as standard binary search, written to avoid integer overflow.

**3. If the middle element matches the target**

```
if nums[mid] == target:
    result = mid
    if findFirst:
        right = mid - 1
    else:
        left = mid + 1
```

This is the key difference from a normal binary search. Instead of returning right away, we:

- Save `mid` as the best answer so far (`result = mid`).
- If we're hunting for the **first** occurrence, we don't stop — we shrink `right` to `mid - 1` to keep checking the left side for an even earlier match.
- If we're hunting for the **last** occurrence, we shrink `left` to `mid + 1` to keep checking the right side for an even later match.

Since `result` is updated every time a match is found, it always holds the most extreme (leftmost or rightmost) match seen by the time the loop ends.

**4. If the middle element is less than the target**

```
else if nums[mid] < target:
    left = mid + 1
```

The target must be further right, so move `left` forward — this is just normal binary search behavior.

**5. If the middle element is greater than the target**

```
else:
    right = mid - 1
```

The target must be further left, so move `right` backward.

**6. Return the result**

```
return result
```

If the target was never found, `result` stays `-1`.

**7. Main function: `searchRange(nums, target)`**

```
first = findBound(nums, target, true)
if first == -1:
    return [-1, -1]
last = findBound(nums, target, false)
return [first, last]
```

- First, look for the first occurrence.
- If it isn't found at all, the target doesn't exist in the array, so return `[-1, -1]` immediately — no need to run the second search.
- Otherwise, run the second search to find the last occurrence, and return both positions.

## Example Trace

`nums = [5,7,7,8,8,10]`, `target = 8`

**Finding the first occurrence:**

- `left = 0, right = 5, mid = 2` → `nums[mid] = 7 < 8` → `left = mid + 1 = 3`
- `left = 3, right = 5, mid = 4` → `nums[mid] = 8`, matches! `result = 4`. Since finding first, `right = mid - 1 = 3`
- `left = 3, right = 3, mid = 3` → `nums[mid] = 8`, matches! `result = 3`. `right = mid - 1 = 2`
- `left = 3, right = 2` → loop ends. Return `3`.

**Finding the last occurrence:**

- `left = 0, right = 5, mid = 2` → `nums[mid] = 7 < 8` → `left = mid + 1 = 3`
- `left = 3, right = 5, mid = 4` → `nums[mid] = 8`, matches! `result = 4`. Since finding last, `left = mid + 1 = 5`
- `left = 5, right = 5, mid = 5` → `nums[mid] = 10 > 8` → `right = mid - 1 = 4`
- `left = 5, right = 4` → loop ends. Return `4`.

Final answer: `[3, 4]`, which matches the expected output.

## Handling the Empty Array Case

If `nums` is empty, `right` starts at `-1` (since `length(nums) - 1 = -1`), so the condition `left <= right` (`0 <= -1`) is false right away. The loop never runs, `result` stays `-1`, and `[-1, -1]` is returned — no special-case code needed for this.

## Why This Is Still O(log n)

Even though the function runs binary search twice, two O(log n) searches still add up to O(log n) overall (constants are dropped in complexity analysis). This is different from, say, running a search inside another loop that scales with `n` — that would push the complexity higher.

## Complexity

- Time: O(log n) — two binary searches, each cutting the range in half at every step.
- Space: O(1) — only a few variables are used.