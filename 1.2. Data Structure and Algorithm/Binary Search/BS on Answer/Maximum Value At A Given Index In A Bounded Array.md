## Problem Statement

You are given three integers `n`, `index`, and `maxSum`. Construct an array `nums` of length `n` such that:

- Each element in the array is a positive integer.
- The absolute difference between adjacent elements is at most 1.
- The sum of all elements does not exceed `maxSum`.

Your goal is to maximize the value at position `index`. Return the maximum possible value of `nums[index]` that satisfies all the given conditions.

**Example 1:** 
Input: n = 4, index = 2, maxSum = 6, Output: 2 
Explanation: One valid array is [1,2,2,1]. The sum of the elements is 6, which does not exceed maxSum. There is no valid array with nums[2] equal to 3, so the maximum possible value is 2.

---
## Logic

### Why Binary Search on Answer applies

- Let `peak` be the value we place at `index`.
- If a valid array exists with a certain `peak` value using sum `<= maxSum`, then any smaller `peak` value is also achievable (we can always lower every element and still respect all conditions).
- This means: "can we build a valid array with `nums[index] = peak`?" is a monotonic yes/no condition as `peak` increases. This is the exact shape needed for Binary Search on Answer - we search over `peak` from 1 to `maxSum`, and find the largest one that still keeps the total sum within budget.

### Building the cheapest possible array for a given peak

To check whether a given `peak` value is achievable, we don't need to check every possible array - we only need to check the **cheapest possible one**, since if even the cheapest array exceeds `maxSum`, no array with that peak can work.

The cheapest array for a fixed `peak` at `index` is built by:

- Placing `peak` at `index`.
- Decreasing by 1 as we move outward in both directions (left and right), because the "adjacent difference at most 1" rule allows this, and decreasing keeps the sum as small as possible.
- Never going below 1, since every element must be a positive integer. Once we hit 1, all remaining elements on that side just stay at 1.

### Sum formula for one side

Suppose one side (left or right of `index`) has `cnt` elements. We need the minimum sum of `cnt` elements that decrease from `peak - 1` down to 1, and then hold at 1:

**Case 1: `peak > cnt`** (the decreasing sequence never touches 1 within this side) Elements are: `peak-1, peak-2, ..., peak-cnt` Sum = `cnt * peak - (cnt * (cnt+1)) / 2` (This is `cnt` copies of `peak`, minus the total amount subtracted: 1+2+...+cnt)

**Case 2: `peak <= cnt`** (the sequence hits 1 and then flattens out) The decreasing part has `peak - 1` elements: `peak-1, peak-2, ..., 1` Sum of decreasing part = `(peak-1) * peak / 2` Remaining elements = `cnt - (peak - 1)`, each equal to 1 Total = `(peak-1) * peak / 2 + (cnt - (peak-1))`

### Total sum for a candidate peak

```
totalSum(peak) = peak + sumSide(peak, leftCount) + sumSide(peak, rightCount)
```

where:

- `leftCount = index` (number of elements to the left of index)
- `rightCount = n - index - 1` (number of elements to the right of index)

### Binary Search

- Search `peak` in the range `[1, maxSum]`.
- If `totalSum(peak) <= maxSum`, this peak is achievable - try a larger one.
- Otherwise, this peak is too expensive - try a smaller one.
- Return the largest achievable peak.

---
## Dry Run

**Input:** n = 4, index = 2, maxSum = 6

- leftCount = index = 2
- rightCount = n - index - 1 = 4 - 2 - 1 = 1

**Binary search steps:** (lo = 1, hi = 6)

**Step 1:** mid = 1 + (6-1+1)/2 = 4

- sumSide(4, 2): peak(4) > cnt(2) -> sum = 2_4 - (2_3)/2 = 8 - 3 = 5
- sumSide(4, 1): peak(4) > cnt(1) -> sum = 1_4 - (1_2)/2 = 4 - 1 = 3
- totalSum = 4 + 5 + 3 = 12 > 6 -> too expensive -> hi = mid - 1 = 3

**Step 2:** lo = 1, hi = 3, mid = 1 + (3-1+1)/2 = 2

- sumSide(2, 2): peak(2) not > cnt(2), so Case 2 -> full = peak-1 = 1, decreasingSum = 1*2/2 = 1, remainingOnes = 2-1 = 1, sum = 1 + 1 = 2
- sumSide(2, 1): peak(2) > cnt(1) -> sum = 1_2 - (1_2)/2 = 2 - 1 = 1
- totalSum = 2 + 2 + 1 = 5 <= 6 -> achievable -> lo = mid = 2

**Step 3:** lo = 2, hi = 3, mid = 2 + (3-2+1)/2 = 3

- sumSide(3, 2): peak(3) > cnt(2) -> sum = 2_3 - (2_3)/2 = 6 - 3 = 3
- sumSide(3, 1): peak(3) > cnt(1) -> sum = 1_3 - (1_2)/2 = 3 - 1 = 2
- totalSum = 3 + 3 + 2 = 8 > 6 -> too expensive -> hi = mid - 1 = 2

**Step 4:** lo = 2, hi = 2 -> loop ends

**Output: 2** (matches expected output - the array [1,2,2,1] has nums[2] = 2)

---
## C++ Code

```cpp
class Solution {
public:
    // Minimum sum of 'cnt' elements adjacent to the peak,
    // decreasing by 1 each step but never going below 1
    long long sumSide(long long peak, long long cnt) {
        if (peak > cnt) {
            // sequence: peak-1, peak-2, ..., peak-cnt (all stay positive)
            return cnt * peak - (cnt * (cnt + 1)) / 2;
        } else {
            // sequence decreases from peak-1 down to 1, then stays at 1
            long long full = peak - 1;        // elements that actually decrease
            long long decreasingSum = full * (full + 1) / 2;
            long long remainingOnes = cnt - full;     // rest of the elements, each equal to 1
            return decreasingSum + remainingOnes;
        }
    }

    // Total sum of the cheapest array achieving nums[index] = peak
    long long totalSum(long long peak, int n, int index) {
        long long leftCount = index;
        long long rightCount = n - index - 1;
        return peak + sumSide(peak, leftCount) + sumSide(peak, rightCount);
    }

    int maxValue(int n, int index, int maxSum) {
        long long lo = 1, hi = maxSum;

    // Binary search for the largest peak value that keeps totalSum within budget
        while (lo < hi) {
    // Bias mid towards the upper half, since we're searching for the
    // largest valid value (avoids an infinite loop when lo and hi are adjacent)
            long long mid = lo + (hi - lo + 1) / 2;

            if (totalSum(mid, n, index) <= maxSum) {
                lo = mid;       // mid is achievable, try something larger
            } else {
                hi = mid - 1;   // mid is too expensive, try something smaller
            }
        }

        return (int)lo;
    }
};
```

---
## Complexity

- Time: O(log(maxSum)) - binary search over the range of possible peak values; each check (`totalSum`) runs in O(1).
- Space: O(1) - only a constant number of variables are used.

## Notes

- `long long` is used throughout because `maxSum` and intermediate sums (like `cnt * peak`) can be large enough to overflow a regular `int`.
- The mid calculation uses ==`lo + (hi - lo + 1) / 2`== instead of the usual `lo + (hi - lo) / 2`. This upper-biased midpoint is needed because we keep `lo = mid` (not `lo = mid + 1`) when a value works - without the `+1` bias, `lo` and `hi` could get stuck at adjacent values and loop forever.
- The core trick of the problem is recognizing that we only need to test the **cheapest possible array** for each candidate peak, since if even that fails the budget, no array with that peak can succeed.