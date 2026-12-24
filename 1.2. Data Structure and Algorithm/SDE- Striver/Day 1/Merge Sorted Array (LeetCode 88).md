## Problem Statement

You are given two integer arrays `nums1` and `nums2`, sorted in non-decreasing order, and two integers `m` and `n`, representing the number of elements in `nums1` and `nums2` respectively.

Merge `nums1` and `nums2` into a single array sorted in non-decreasing order.

The final sorted array should not be returned by the function, but instead be stored inside the array `nums1`. To accommodate this, `nums1` has a length of `m + n`, where the first `m` elements denote the elements that should be merged, and the last `n` elements are set to `0` and should be ignored. `nums2` has a length of `n`.

**Example 1**

```
Input: nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3
Output: [1,2,2,3,5,6]
```

**Example 2**

```
Input: nums1 = [1], m = 1, nums2 = [], n = 0
Output: [1]
```

**Example 3**

```
Input: nums1 = [0], m = 0, nums2 = [1], n = 1
Output: [1]
Explanation: Because m = 0, there are no elements in nums1. The 0 is only there so the merged result can fit in nums1.
```

**Another example (same problem, different numbers)**

```
Input: nums1 = [-5, -2, 4, 5, 0, 0, 0], m = 4, nums2 = [-3, 1, 8], n = 3
Output: [-5, -3, -2, 1, 4, 5, 8]
```

## Source

- LeetCode 88 – Merge Sorted Array: https://leetcode.com/problems/merge-sorted-array/
- The version with negative numbers is the same problem with different examples.

## Logic Explanation

**Key idea:** Fill `nums1` from the back, not from the front.

If we start from the front, we would overwrite the real elements of `nums1` before we use them. The back of `nums1` is empty (zeros), so it is safe to write there.

The largest element of the final array must go to the last position. The largest element is either the last real element of `nums1` or the last element of `nums2`. So we compare those two and place the bigger one at the end. Then we move one step to the left and repeat.

**Three pointers:**

- `indexNums1` → last real element of `nums1` (starts at `m - 1`)
- `indexNums2` → last element of `nums2` (starts at `n - 1`)
- `writeIndex` → the position in `nums1` where we write next (starts at `m + n - 1`)

**Steps:**

1. While `nums2` still has elements:
2. If `nums1` still has elements and `nums1[indexNums1] > nums2[indexNums2]`, write the `nums1` element at `writeIndex` and move `indexNums1` left.
3. Otherwise, write the `nums2` element at `writeIndex` and move `indexNums2` left.
4. Move `writeIndex` left.

**Why do we stop when `nums2` is finished?** If `nums2` is finished, the remaining elements of `nums1` are already sorted and already in the correct positions. Nothing more to do.

## Code (C++)

```cpp
void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
    int indexNums1 = m - 1;       // last real element in nums1
    int indexNums2 = n - 1;       // last element in nums2
    int writeIndex = m + n - 1;   // position where the next largest value is placed

    // Continue until all elements of nums2 are placed
    while (indexNums2 >= 0) {
        // Take from nums1 only if it still has elements and its element is bigger
        if (indexNums1 >= 0 && nums1[indexNums1] > nums2[indexNums2]) {
            nums1[writeIndex] = nums1[indexNums1];
            indexNums1--;
        } else {
            // Otherwise take from nums2
            nums1[writeIndex] = nums2[indexNums2];
            indexNums2--;
        }
        writeIndex--;   // move to the next free position on the left
    }
}
```

## Dry Run

Input: `nums1 = [-5, -2, 4, 5, 0, 0, 0]`, `m = 4`, `nums2 = [-3, 1, 8]`, `n = 3`

Start: `indexNums1 = 3`, `indexNums2 = 2`, `writeIndex = 6`

|Step|Compare|Action|`nums1` after the step|
|---|---|---|---|
|1|`5 > 8`? No|`nums1[6] = 8`, `indexNums2 = 1`|[-5, -2, 4, 5, 0, 0, 8]|
|2|`5 > 1`? Yes|`nums1[5] = 5`, `indexNums1 = 2`|[-5, -2, 4, 5, 0, 5, 8]|
|3|`4 > 1`? Yes|`nums1[4] = 4`, `indexNums1 = 1`|[-5, -2, 4, 5, 4, 5, 8]|
|4|`-2 > 1`? No|`nums1[3] = 1`, `indexNums2 = 0`|[-5, -2, 4, 1, 4, 5, 8]|
|5|`-2 > -3`? Yes|`nums1[2] = -2`, `indexNums1 = 0`|[-5, -2, -2, 1, 4, 5, 8]|
|6|`-5 > -3`? No|`nums1[1] = -3`, `indexNums2 = -1`|[-5, -3, -2, 1, 4, 5, 8]|

`indexNums2 = -1`, so the loop stops.

Final result: `[-5, -3, -2, 1, 4, 5, 8]`

## Edge Cases

|Case|What happens|
|---|---|
|`n = 0` (nums2 is empty)|The loop does not run. `nums1` stays the same.|
|`m = 0` (nums1 has no real elements)|`indexNums1 = -1`, so every element of `nums2` is copied into `nums1`.|
|All elements of `nums2` are smaller|`nums1` elements shift right, then `nums2` fills the front.|

## Complexity

- **Time complexity:** O(m + n), because each element is placed exactly once.
- **Space complexity:** O(1), because we use only three pointers and no extra array.

## Common Mistakes

- Filling from the front. This overwrites real elements of `nums1`.
- Writing the loop as `while (indexNums1 >= 0 && indexNums2 >= 0)`. Then you must add a second loop for the leftover `nums2` elements. The version above handles this in one loop.
- Forgetting the check `indexNums1 >= 0` before reading `nums1[indexNums1]`. This reads outside the array when `m = 0`.

## Related

- [[Merge Sort]]
- [[7. Merge Two Sorted Arrays Without Extra Space]]