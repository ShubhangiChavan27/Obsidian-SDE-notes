## Problem

Given an array `nums`, return an array `answer` where `answer[i]` is the product of all elements of `nums` except `nums[i]`, without using division, in O(n) time.

**Example** Input: `[1, 2, 3, 4]` Output: `[24, 12, 8, 6]`

## Why not just divide?

The straightforward approach would be: total product of the array, then divide by `arr[i]` for each position. This is not allowed here (division may not be permitted, and it also breaks if any element is `0`). Building prefix and suffix products avoids division entirely.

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


## Logic

For each index `i`, the answer is:

- the product of everything **before** index `i`
- multiplied by the product of everything **after** index `i`

So we build two helper arrays:

- `prefixProduct[i]` = product of all elements **before** index `i` (does not include `arr[i]`)
- `suffixProduct[i]` = product of all elements **after** index `i` (does not include `arr[i]`)

Then:

```
answer[i] = prefixProduct[i] * suffixProduct[i]
```

Because both arrays already exclude the current element, we combine them at the **same index** — ==no shifting by `i-1` or `i+1` is needed.==

## Pseudocode

```
n = length of arr

prefixProduct = array of size n
suffixProduct = array of size n
answer = array of size n

// Build prefixProduct: product of everything BEFORE index i
prefixProduct[0] = 1                              // nothing before index 0
for i from 1 to n-1:
    prefixProduct[i] = prefixProduct[i-1] * arr[i-1]

// Build suffixProduct: product of everything AFTER index i
suffixProduct[n-1] = 1                            // nothing after the last index
for i from n-2 down to 0:
    suffixProduct[i] = suffixProduct[i+1] * arr[i+1]

// Combine
for i from 0 to n-1:
    answer[i] = prefixProduct[i] * suffixProduct[i]

return answer
```

## Code (C++)

```cpp
#include <vector>
using namespace std;

vector<int> productExceptSelf(vector<int>& nums) {
    int n = nums.size();

    // prefixProduct[i] holds the product of all elements BEFORE index i
    vector<int> prefixProduct(n, 1);
    // suffixProduct[i] holds the product of all elements AFTER index i
    vector<int> suffixProduct(n, 1);
    vector<int> answer(n, 1);

    // Fill prefixProduct left to right
    for (int i = 1; i < n; i++) {
        prefixProduct[i] = prefixProduct[i - 1] * nums[i - 1];
    }

    // Fill suffixProduct right to left
    for (int i = n - 2; i >= 0; i--) {
        suffixProduct[i] = suffixProduct[i + 1] * nums[i + 1];
    }

    // Combine both at the same index
    for (int i = 0; i < n; i++) {
        answer[i] = prefixProduct[i] * suffixProduct[i];
    }

    return answer;
}
```

### Walkthrough with [1, 2, 3, 4]

|index|arr|prefixProduct (before i)|suffixProduct (after i)|answer|
|---|---|---|---|---|
|0|1|1|24|24|
|1|2|1|12|12|
|2|3|2|4|8|
|3|4|6|1|6|
**Time complexity:** O(n) — three separate passes over the array. 
**Space complexity:** O(n) for the two helper arrays (can be reduced to O(1) extra space, not counting the output array, by folding the suffix pass directly into the answer array).

## Common mix-up to avoid

You may see the formula written as `prefixProduct[i-1] * suffixProduct[i+1]` in some references. That version uses a **different convention**, where `prefixProduct[i]` is defined to ==_include_ `arr[i]` itself.== Under that convention, ==you must shift the index== to exclude the current element.

The version in this note defines `prefixProduct[i]` and `suffixProduct[i]` to _already exclude_ `arr[i]`, so no shifting is needed — just multiply same-index values. ==Pick one convention and stay consistent; do not mix the two.==

## Related pattern

See also: **Trapping Rain Water**, which uses prefix max + suffix max, but _including_ self (opposite convention from this problem).  [[Rain water trapping]]    [[Prefix Suffix Arrays]]