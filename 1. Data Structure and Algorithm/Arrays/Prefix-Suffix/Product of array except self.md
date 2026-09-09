## Problem

Given an array `nums`, return an array `answer` where `answer[i]` is the product of all elements of `nums` except `nums[i]`, without using division, in O(n) time.

## Bugs in the original attempt

1. `int n = 0;` — `n` was never set to `nums.size()`, so the main loop never ran.
2. `product = 0, suffix_prod = 0, prefix_prod = 0;` — starting a running product at 0 keeps it at 0 forever, since anything times 0 is 0. ==Running products must start at 1.==
3. `for (int i = i + 1; i <= n; i++)` — this inner loop declares a new `i` that hides the outer loop's `i`. Confusing and incorrect.
4. `product = suffix_prod + prefix_prod;` — this adds the two values instead of multiplying them. The answer at each index is a product, not a sum.
5. Nested loops recompute products for every index, which is inefficient. A cleaner method uses two passes.

## Correct approach

Use two passes over the array:

- **Prefix pass (left to right):** `answer[i]` is filled with the product of everything before index `i`.
- **Suffix pass (right to left):** multiply `answer[i]` by the product of everything after index `i`.

This gives O(n) time and O(1) extra space (excluding the output array).

## Corrected code

```cpp
class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        int n = nums.size();
        vector<int> answer(n, 1);

        // prefix[i] = product of all elements before index i
        int prefix = 1;
        for (int i = 0; i < n; i++) {
            answer[i] = prefix;
            prefix *= nums[i];
        }

        // suffix[i] = product of all elements after index i
        int suffix = 1;
        for (int i = n - 1; i >= 0; i--) {
            answer[i] *= suffix;
            suffix *= nums[i];
        }

        return answer;
    }
};
```

## Key takeaways

- A running **product** must start at `1`, not `0`.
- Don't reuse a loop variable name (`i`) inside a nested loop that already uses it — it shadows the outer one.
- "Except self" problems are a classic case for **prefix/suffix pass** technique: compute one side first, then fold in the other side in a second pass.