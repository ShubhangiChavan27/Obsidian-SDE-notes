## Problem Statement

Given two sorted arrays `nums1` (size `m`) and `nums2` (size `n`), return the **median** of all their elements combined. Time must be `O(log(m + n))`.

## Input

- `nums1`: sorted array, length `m` from 0 to 1000
- `nums2`: sorted array, length `n` from 0 to 1000
- `1 <= m + n <= 2000`
- Values can be negative (the constraint got cut off in your paste, so I assume the usual range of about ±10⁶)

## Output

- One double: the median of the merged array.

```
nums1 = [1,3], nums2 = [2]    → 2.00000
nums1 = [1,2], nums2 = [3,4]  → 2.50000
```

## Pattern

- **Binary search on the partition** (search on the smaller array)
- Memory line: _"Cut both arrays so the left half is as big as the right half, and every left value is ≤ every right value."_

## Logic (one line)

> Binary search how many elements to take from `nums1` for the left half. The rest of the left half comes from `nums2`. A cut is correct when `maxLeft <= minRight` across both arrays.

## Data Structure

- No extra structure, just the two input arrays
- Variables: `low`, `high` (search range on `nums1`), `cut1`, `cut2` (cut positions)
- `INT_MIN` / `INT_MAX` as sentinels for "nothing on this side"

## Hints to Solve

1. The median splits the merged array into a **left half** and a **right half** of (almost) equal size.
2. Left half size = `(m + n + 1) / 2`. This works for both odd and even totals.
3. If you take `cut1` elements from `nums1`, you must take `cut2 = half - cut1` from `nums2`.
4. A cut is valid when:  
    `nums1[cut1-1] <= nums2[cut2]` and `nums2[cut2-1] <= nums1[cut1]`.
5. `cut1` is the only unknown, and the check is monotonic, so **binary search** it.
6. Always search on the **smaller** array. This keeps `cut2` from going negative.

## Approach on Paper

1. Make sure `nums1` is the smaller array (swap if not).
2. `half = (m + n + 1) / 2`. Search `cut1` in `[0, m]`.
3. For each `cut1`, set `cut2 = half - cut1`.
4. Read the four border values:
    - `left1 = nums1[cut1-1]`, `right1 = nums1[cut1]`
    - `left2 = nums2[cut2-1]`, `right2 = nums2[cut2]`
    - Use `INT_MIN` or `INT_MAX` when the index is out of range.
5. Decide:
    - `left1 <= right2` and `left2 <= right1` → **found**
    - `left1 > right2` → took too many from `nums1`, move `high = cut1 - 1`
    - otherwise → took too few, move `low = cut1 + 1`
6. Answer:
    - total odd → `max(left1, left2)`
    - total even → `(max(left1, left2) + min(right1, right2)) / 2.0`

```
nums1 = [1,2]   nums2 = [3,4]   half = 2

cut1=1, cut2=1:   left: [1 | 2]  [3 | 4]
  left1=1 right1=2 left2=3 right2=4
  left2(3) > right1(2)  → too few from nums1 → low = 2

cut1=2, cut2=0:   left: [1 2 |]  [| 3 4]
  left1=2 right1=INF left2=-INF right2=3
  2 <= 3 and -INF <= INF → found
  even → (max(2,-INF) + min(INF,3)) / 2 = (2+3)/2 = 2.5
```

## Logic (step by step)

- **Left half size:** `half = (m + n + 1) / 2`
- **Search range:** `low = 0`, `high = m` (number of items taken from `nums1`)
- **Cut:** `cut1 = (low + high) / 2`, `cut2 = half - cut1`
- **Valid cut:** `left1 <= right2 && left2 <= right1`
- **Too far right in nums1:** `left1 > right2` → `high = cut1 - 1`
- **Too far left in nums1:** `left2 > right1` → `low = cut1 + 1`
- **Result:** odd → `max(left1, left2)`; even → average of `max(left1, left2)` and `min(right1, right2)`

> **Why `(m + n + 1) / 2`?** For an odd total, the left half gets the extra element, so the median is simply the max of the left side. For an even total, both halves are equal.

## Memorisation Steps

Remember **"S-H-C-V-A"**: _Small, Half, Cut, Verify, Answer._

1. **S**mall: binary search on the smaller array
2. **H**alf: `half = (m + n + 1) / 2`
3. **C**ut: `cut1` from the search, `cut2 = half - cut1`
4. **V**erify: `left1 <= right2` and `left2 <= right1`, else move `low` or `high`
5. **A**nswer: odd → max of lefts; even → average of max-left and min-right

## Common Mistakes

- Searching on the **larger** array. `cut2` can then become negative or too big.
- Forgetting sentinels (`INT_MIN`, `INT_MAX`) when a cut is at the edge (0 or full length).
- Using `(m + n) / 2` for `half`. Odd totals then break.
- Using `high = m - 1`. The cut can be `m` (take all of `nums1`), so `high = m`.
- Moving the wrong pointer: `left1 > right2` means **go left** (`high = cut1 - 1`).
- Integer division in the final average. Use `/ 2.0`.
- Not handling an **empty** array. It works only if the smaller array is the empty one and the code is swapped correctly.
- Overflow with sentinels: don't add them, only compare them.

## Code (C++), Optimised: Binary Search on Partition, O(log(min(m, n)))

```cpp
class Solution {
public:
    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
        // S: always search on the smaller array
        if (nums1.size() > nums2.size()) return findMedianSortedArrays(nums2, nums1);

        int m = nums1.size(), n = nums2.size();
        int half = (m + n + 1) / 2;                    // H
        int low = 0, high = m;

        while (low <= high) {
            int cut1 = (low + high) / 2;               // C
            int cut2 = half - cut1;

            int left1  = (cut1 == 0) ? INT_MIN : nums1[cut1 - 1];
            int right1 = (cut1 == m) ? INT_MAX : nums1[cut1];
            int left2  = (cut2 == 0) ? INT_MIN : nums2[cut2 - 1];
            int right2 = (cut2 == n) ? INT_MAX : nums2[cut2];

            if (left1 <= right2 && left2 <= right1) {  // V: valid cut
                if ((m + n) % 2 == 1) return max(left1, left2);        // A
                return (max(left1, left2) + min(right1, right2)) / 2.0;
            }
            if (left1 > right2) high = cut1 - 1;       // took too many from nums1
            else low = cut1 + 1;                       // took too few from nums1
        }
        return 0.0;                                    // never reached for valid input
    }
};
```

## Code (C++), Simpler: Merge Two Arrays, O(m + n)

```cpp
class Solution {
public:
    double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
        int m = nums1.size(), n = nums2.size();
        vector<int> merged;
        int left = 0, right = 0;

        while (left < m && right < n) {
            if (nums1[left] <= nums2[right]) merged.push_back(nums1[left++]);
            else merged.push_back(nums2[right++]);
        }
        while (left < m) merged.push_back(nums1[left++]);
        while (right < n) merged.push_back(nums2[right++]);

        int total = m + n;
        if (total % 2 == 1) return merged[total / 2];
        return (merged[total / 2 - 1] + merged[total / 2]) / 2.0;
    }
};
```

Easy and correct, so a good first answer in an interview. But it is O(m + n), so it does not meet the log requirement. Mention it, then improve.

## Complexity

`m = nums1.length`, `n = nums2.length`

|Version|Time|Space|
|---|---|---|
|Binary search on partition|O(log(min(m, n)))|O(1)|
|Merge|O(m + n)|O(m + n)|

(`O(log(min(m, n)))` is within the required `O(log(m + n))`.)

## Dry Run

`nums1 = [1,3]`, `nums2 = [2]` → `m = 2, n = 1`

`nums1` is larger, so swap: `nums1 = [2]`, `nums2 = [1,3]`, now `m = 1, n = 2`.  
`half = (1 + 2 + 1) / 2 = 2`, `low = 0`, `high = 1`.

|Round|low|high|cut1|cut2|left1|right1|left2|right2|Check|
|---|---|---|---|---|---|---|---|---|---|
|1|0|1|0|2|-INF|2|3|INF|`left2(3) > right1(2)` → too few from nums1, `low = 1`|
|2|1|1|1|1|2|INF|1|3|`2 <= 3` and `1 <= INF` → **valid**|

Total = 3 is odd → `max(left1, left2) = max(2, 1) = 2`.

**Answer:** `2.00000` ✔

**Quick extra check (empty array):** `nums1 = []`, `nums2 = [5]` → `m = 0, n = 1`, `half = 1`, `low = high = 0`. `cut1 = 0`, `cut2 = 1`: `left1 = -INF`, `right1 = INF`, `left2 = 5`, `right2 = INF`. Valid. Total is odd → `max(-INF, 5) = 5`.

## Possible Interview Questions

1. **Why binary search on the smaller array?** It keeps `cut2 = half - cut1` inside `[0, n]`, and it makes the search `O(log(min(m, n)))`.
2. **What does a "valid cut" mean?** Every element on the left is ≤ every element on the right. Within each array this already holds (sorted), so only the cross checks are needed.
3. **Why `(m + n + 1) / 2`?** One formula covers both odd and even totals. The left half gets the extra element when the total is odd.
4. **Why sentinels?** When a cut is at the edge, one side of that array is empty. `INT_MIN` or `INT_MAX` make the comparisons pass naturally.
5. **What if one array is empty?** The smaller array is empty, so `cut1 = 0` and the median comes from the other array alone.
6. **Can you do it with the "k-th element" method?** Yes. Find the k-th smallest by discarding `k/2` elements from one array each step. It is also O(log(m + n)).
7. **Why not just merge?** It is O(m + n), which fails the log requirement.
8. **Is there a two-pointer version without extra space?** Yes. Walk `(m + n) / 2 + 1` steps, tracking the last two values. It is O(m + n) time and O(1) space.
9. **Why is `high = m` and not `m - 1`?** Taking all of `nums1` into the left half is a valid cut.