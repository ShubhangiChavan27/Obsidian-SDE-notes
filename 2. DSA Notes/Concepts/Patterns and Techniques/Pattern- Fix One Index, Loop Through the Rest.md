## Idea

For a large number of array problems, the brute force approach follows the same shape:

- The **outer loop** holds one index constant. This index usually represents a starting point, a fixed element, or a reference position.
- The **inner loop** (or loops) scans through the remaining indices, checking or accumulating something relative to the fixed index from the outer loop.

This is a general template, not tied to any single problem. It shows up whenever a problem requires ==examining every possible pair, subarray or combination involving a fixed reference point.==

## General Shape

```cpp
for (int i = 0; i < n; i++)        // fixed index, held constant
{
    // set up anything that depends only on i

    for (int j = ...; j < n; j++)  // scans through other indices
    {
        // compare, accumulate, or check something using i and j together
    }
}
```

## Examples of Problems That Fit This Shape

- **Maximum subarray sum (brute force):** `i` is the fixed starting index; `j` scans forward from `i`, extending the subarray and tracking the running sum.                                                        [[Pattern- Fix One Index, Loop Through the Rest]]
- **Two Sum (brute force):** `i` is fixed; `j` scans the remaining elements checking if `nums[i] + nums[j]` equals the target.
- **Finding pairs with a given difference or product:** `i` fixed, `j` scans to test the relationship between `nums[i]` and `nums[j]`.
- **Checking all subarrays for a property (e.g., subarray sums divisible by k):** `i` fixed as the start, `j` scans forward as the end of the subarray.

## Why This Matters

- Recognizing this shape early makes it easier to identify the brute force solution quickly, even for an unfamiliar problem.
- It also serves as a foundation for optimization: many efficient algorithms (like Kadane's algorithm, two-pointer techniques, or prefix sums) are built by removing the need for the inner loop, ==using information carried forward from previous iterations instead of recomputing it every time.==
- The typical time complexity of this pattern is O(n²), since for each of the `n` outer positions, the inner loop can run up to `n` times.

## Related

See [[Maximum Subarray]] for a concrete example of this pattern applied to the maximum subarray sum problem, including a common mistake made when trying to carry state between outer loop iterations.