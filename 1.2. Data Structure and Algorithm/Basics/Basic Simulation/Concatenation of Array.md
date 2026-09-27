[[Index Mapping]]
## Problem

Given an integer array `nums` of length `n`, build an array `ans` of length `2n` such that:

- `ans[i] == nums[i]` for `0 <= i < n`
- `ans[i + n] == nums[i]` for `0 <= i < n`

In simple words, `ans` is just `nums` written twice, one after the other.

### Example 1

Input: `nums = [1,2,1]` Output: `[1,2,1,1,2,1]`

### Example 2

Input: `nums = [1,3,2,1]` Output: `[1,3,2,1,1,3,2,1]`

## Pattern Name: Index Mapping

This is called **Index Mapping** because one index in the source array maps to more than one index in the destination array.

Normal loops usually do this:

```
source[i] → destination[i]
```

But here, one source index maps to two destination positions:

```
source[i] → destination[i]
source[i] → destination[i + n]
```

So for every element we read once from `nums`, but we write it twice into `ans`.

## Logic Explanation

1. Find `n`, the size of the input array.
2. Create a new array `ans` of size `2n`.
3. Loop through the source array only once, using index `i` from `0` to `n-1`.
4. For each `i`:
    - Place `nums[i]` at position `i` in `ans`.
    - Place `nums[i]` again at position `i + n` in `ans`.
5. Return `ans`.

Because we only loop through the source array (size `n`), the time complexity is `O(n)`, even though the output array is of size `2n`.

## Code (C++)

```cpp
class Solution {
public:
    vector<int> getConcatenation(vector<int>& nums) {
        int n = nums.size();          // size of source array
        vector<int> ans(2 * n);       // destination array, double the size

        for (int i = 0; i < n; i++)   // loop only over source index
        {
            // index mapping: one source value goes to two destination positions
            ans[i] = ans[i + n] = nums[i];
        }

        return ans;
    }
};
```

## Key Takeaway

- Look at the loop variable carefully: is it tied to the **source** array size or the **destination** array size?
- Here, the loop variable `i` belongs to the source array (`nums`, size `n`), not the destination array (`ans`, size `2n`).
- Whenever one input feeds multiple output positions, think of it as **Index Mapping**: write down the relationship between the source index and each destination index before coding the loop.
- One source index → multiple destination indices. Pattern : [[Index Mapping]]

## Complexity

- Time Complexity: `O(n)`
- Space Complexity: `O(n)` for the output array (not counting the output, extra space is `O(1)`)

- **Can concatenation of array have O(log n) solution?**

No. This problem cannot have an O(log n) solution.

**Reason:** The output array `ans` has `2n` elements, and every single element must be written at least once. Any algorithm that produces the output must touch all `2n` positions, so the time complexity can never go below `O(n)`.

O(log n) solutions are only possible when you can skip most of the input or output — for example, binary search on a sorted array, where you rule out half the data at each step. Here, there is nothing to rule out: every value in `nums` must appear twice in the final answer, so you cannot avoid visiting each element.

So `O(n)` is already the best possible (optimal) time complexity for this problem, both in theory and in practice.