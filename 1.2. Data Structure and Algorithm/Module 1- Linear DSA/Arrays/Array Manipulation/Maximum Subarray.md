---
---
## Problem

Given an integer array `nums`, find the subarray with the largest sum, and return _its sum_.

**Example 1:**

**Input:** nums = [-2,1,-3,4,-1,2,1,-5,4]
**Output:** 6
**Explanation:** The subarray [4,-1,2,1] has the largest sum 6.

**Error:** 
Mixing brute-force (nested loop over all subarrays) with Kadane's-style reset logic, without resetting `currentSum` in the right place.

## Buggy Code

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int n = nums.size();
        int maxSum = INT_MIN;
        int currentSum = 0;

        for (int i = 0; i < n; i++)
        {
            for (int j = i; j < n; j++)
            {
                currentSum += nums[j];
                maxSum = max(currentSum, maxSum);
            }
            if (currentSum < 0) currentSum = 0; // wrong place for reset
        }

        return maxSum;
    }
};
```

## Why It's Only Partially Accepted

- `currentSum` should start fresh (`0`) at the **beginning of every outer loop iteration** (every new starting index `i`).
- Instead, the reset only happens **after** the inner loop finishes, and only if the leftover value is negative.
- So when the outer loop moves to a new `i`, `currentSum` still carries leftover value from the previous `i`'s full inner-loop run.
- This means sums computed for `i > 0` are **not real subarray sums** — they're inflated by leftover value.

### Trace Example

`nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`

- `i = 0`: inner loop runs `j` 0→8 correctly (`currentSum` starts at 0).
- After that loop, `currentSum = 1` (not negative) → **no reset**.
- `i = 1`: inner loop starts at `j = 1`, but `currentSum` is still `1` from before instead of `0`.
- Every sum from here on is wrong (inflated).

This corruption keeps compounding whenever the leftover sum isn't negative. Sometimes the true best subarray starts near index 0, so the corruption doesn't affect the max — that's why some test cases still pass ("partially accepted").

### Full Trace — Failing Case (Expected 6, Got 17)

`nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`

|`i`|`currentSum` entering (leftover)|after inner loop|`maxSum` so far|
|---|---|---|---|
|0|0|1|2|
|1|1 (should be 0)|4|5|
|2|4 (should be 0)|6|7|
|3|6 (should be 0)|11|12|
|4|11 (should be 0)|12|13|
|5|12 (should be 0)|14|15|
|6|14 (should be 0)|14|15|
|7|14 (should be 0)|13|15|
|8|13 (should be 0)|17|**17**|

The correct answer (6) comes from subarray `[4, -1, 2, 1]`. But `currentSum` never goes negative after `i = 0`, so the buggy reset condition never fires — the leftover value snowballs across every outer iteration and eventually overwhelms the true max.

### Why `maxSum` and the final `currentSum` can differ

`maxSum` tracks the highest value `currentSum` reaches at **any point during the inner loop**, not just the value `currentSum` happens to end at. These are two different things.

Step-by-step for `i = 0`:

|`j`|`nums[j]`|`currentSum`|`maxSum`|
|---|---|---|---|
|0|-2|-2|-2|
|1|1|-1|-1|
|2|-3|-4|-1|
|3|4|0|0|
|4|-1|-1|0|
|5|2|1|1|
|6|1|2|2|
|7|-5|-3|2|
|8|4|1|2|

At `j = 6`, `currentSum` climbs to its peak of `2`, so `maxSum` updates to `2` at that moment. Afterward, `currentSum` drops (to `-3`, then `1`), but `maxSum` does not drop with it — it holds onto the best value it has ever seen. So by the end of the inner loop, `currentSum = 1` (the final running total) while `maxSum = 2` (the best value seen along the way). `currentSum` answers "where am I right now"; `maxSum` answers "what is the best I have found so far."

## Fix: Correct Brute Force (O(n²))

Reset `currentSum` inside the outer loop, every time:

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int n = nums.size();
        int maxSum = INT_MIN;

        for (int i = 0; i < n; i++)
        {
            int currentSum = 0;   // reset for every new starting index
            for (int j = i; j < n; j++)
            {
                currentSum += nums[j];
                maxSum = max(currentSum, maxSum); 
            }
        }

        return maxSum;
    }
};
```
## Clarification: Does a Subarray Include Prefix Indices?

No. A subarray starting at index `i` (`for j = i...`) only ever includes elements from `i` onward- it never includes anything before `i`. That's why `currentSum` must not carry over between different values of `i`: each `i` starts a brand-new, unrelated subarray.

### Example: `[1, -2, 9]`

With `currentSum` properly reset for every `i`:

- `i = 0`: running sums are `1`, `-1`, `8` → ends at `8`
- `i = 1`: running sums are `-2`, `7` → ends at `7`
- `i = 2`: running sum is `9` → ends at `9`

`maxSum` across all of these = `9`.

### "Reset after `j` loop" vs. "reset before `j` loop" — same instant

Resetting `currentSum = 0` **after** iteration `i`'s inner loop ends happens at the exact same moment as resetting it **before** iteration `i+1`'s inner loop starts — there's no code between those two points, so they're equivalent. The actual bug in the original code wasn't _where_ the reset was placed — it was the `if (currentSum < 0)` condition, which only reset when negative. Whenever the leftover sum was positive, it silently carried into the next `i`'s subarray sum, corrupting it. The fix resets **unconditionally**, every time, for every `i`.

## Key Takeaway

> A reset variable must be reset at the **start of the scope it belongs to**, not conditionally at the end of a different scope. Misplacing a reset can produce code that looks like it works (passes some tests) while being fundamentally incorrect.


## Better: Real Kadane's Algorithm (O(n))

The brute force approach above is correct, but it will exceed the time limit on LeetCode. Its ==running time grows with the square of the array length,== and LeetCode allows arrays with up to 300,000 elements — far too many operations to finish in time, even though the logic is sound.

Kadane's algorithm solves this in a single pass through the array:

```cpp
int maxSubArray(vector<int>& nums) {
    int maxSum = nums[0];
    int currentSum = nums[0];
    for (int i = 1; i < nums.size(); i++) { //input[i] already counted
//Decide whether to extend existing subarray or start a fresh with current index
        currentSum = max(nums[i], currentSum + nums[i]);
        maxSum = max(maxSum, currentSum);
    }
    return maxSum;
}
```

At each index, the algorithm decides ==whether to extend the existing subarray== (`currentSum + nums[i]`) ==or start fresh from the current== element alone (`nums[i]`), keeping whichever is larger. This single decision, made once per element, replaces the entire inner loop from the brute force version.

### Why the loop starts at `i = 1`, not `i = 0`

Index `0` is not skipped — it is handled before the loop begins, through these two lines:

```cpp
int maxSum = nums[0];
int currentSum = nums[0];
```

Both variables start out holding `nums[0]`, representing the ==base case of a subarray containing just the first element.== The loop then starts at `i = 1` because index `0` has already been used to set these starting values; running the same decision on it again would be redundant.

Starting the loop at `i = 0` instead would require initializing `currentSum` to some other value first, such as `0`. That introduces a risk: if `nums[0]` is negative, initializing `currentSum` to `0` would incorrectly treat `0` as if it were part of the array. Starting `currentSum` with `nums[0]` directly avoids this edge case.

**Problem:**

Find the maximum sum of a contiguous subarray within a one-dimensional array of numbers (LeetCode: Maximum Subarray).

## Attempt 1: Brute Force (Time Limit Exceeded)

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int n = nums.size();
        int maxSum = nums[0];
        int currentSum = 0;

        for (int i = 0; i < n; i++)
        {
            currentSum = 0;
            for (int j = i; j < n; j++)
            {
                currentSum += nums[j];
                maxSum = max(currentSum, maxSum);
            }
        }
        return maxSum;
    }
};
```

**Why it fails:** This is O(n²) — two nested loops recompute sums for every possible starting point. For large arrays (e.g. 100,000 elements), this results in around 10 billion operations. Most judges expect roughly 10⁸ operations or fewer, so this times out.

## Attempt 2: Kadane's Algorithm (Logic Error)

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int n = nums.size();
        int maxSum = nums[0];
        int currentSum = nums[0];

        for (int i = 0; i < n; i++)
        {
            currentSum = max(currentSum, currentSum + nums[i]);
            maxSum = max(currentSum, maxSum);
        }
        return maxSum;
    }
};
```

**Error 1 — Wrong comparison:** `currentSum = max(currentSum, currentSum + nums[i]);` `currentSum` appears on both sides, so this only checks whether `nums[i]` is positive or negative. It never allows the ==subarray to restart at the current index.== The correct comparison is between starting fresh and extending the previous subarray: `currentSum = max(nums[i], currentSum + nums[i]);`

**Error 2 — Index 0 counted twice:** `currentSum` and `maxSum` are both initialized using `nums[0]`, but the loop still starts at `i = 0`, so `nums[0]` gets added into `currentSum` again in the first iteration. The loop should start at `i = 1`.

## Corrected Version

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int n = nums.size();
        int maxSum = nums[0];
        int currentSum = nums[0];

        for (int i = 1; i < n; i++)  // start from index 1, not 0
        {
//Decide whether to extend existing subarray or start a fresh with current index
            currentSum = max(nums[i], currentSum + nums[i]); 
            maxSum = max(currentSum, maxSum);
        }
        return maxSum;
    }
};
```

## Key Takeaways

- Kadane's Algorithm runs in O(n) time — one pass, constant extra space.
- At each index, decide: extend the previous subarray, or start a new one at the current element.
- `currentSum` = best sum of a subarray ending exactly at the current index.
- `maxSum` = best value seen across all positions so far.
- When initializing both `currentSum` and `maxSum` with `nums[0]`, the loop must start at index 1 to avoid double-counting.
