## Problem

Given an array `nums` containing `n` distinct numbers taken from the range `[0, n]`, find the one number that is missing from the range.

## Approach — Sum Formula

The numbers `0` to `n` should add up to `n*(n+1)/2` (the sum of the first `n` natural numbers, extended by one). Subtract the actual sum of the array from this expected sum. Whatever is left over is the missing number.

## Code

```cpp
class Solution {
public:
    int missingNumber(vector<int>& nums) {
        int n = nums.size();
        int found = 0;
        int sum = (n * (n + 1)) / 2;

        for (int i = 0; i < n; i++) {
            found += nums[i];
        }

        found = sum - found;

        return found;
    }
};
```

## Complexity

- Time: O(n)
- Space: O(1)

## Notes on Style

- `found` is ==reused==: first it holds the sum of the array, then it's ==overwritten== to hold the answer (missing number).
- This is acceptable for a small function like this — the meaning at each point is clear, and there's no need for the original array sum afterward.
- A separate variable (e.g. `arraySum`) would only be worth it if:
    - The original sum is needed again later in the function, or
    - The reuse makes the logic harder to follow for a reader.
- In this case, one variable keeps the code compact without hurting readability.

## Syntax Reminder

Original draft was missing two closing braces:

- One for the `missingNumber` function
- One for the `Solution` class

Always count opening `{` against closing `}` before considering a function complete, especially with nested class/function structures.