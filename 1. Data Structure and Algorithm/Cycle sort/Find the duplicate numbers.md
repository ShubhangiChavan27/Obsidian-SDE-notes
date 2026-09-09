Find the Duplicate Number — Rearranging (Cyclic Sort) Method

Problem

An array has `n + 1` integers, and every value is in the range `1` to `n`. Exactly one value is duplicated — it appears twice — and every other value appears exactly once. Find the duplicate.

Example: `nums = [1, 3, 4, 2, 2]`. Array size is `5`, so `n = 4`, values range `1` to `4`. `2` appears twice. Answer: `2`.

---
## Core Idea

Same rearranging (cyclic sort) approach as [[Set Mismatch]]: value `v` belongs at index `v - 1`.

The array has one **extra slot** compared to the number of distinct values (`n + 1`) slots, but only `n` distinct values possible). Since the duplicate value has two copies, only one of those copies can win a "correct" seat — the other copy gets stuck at whatever index is left over, and that leftover index is exactly the extra slot mentioned above.

So after rearranging, every index except one will satisfy `nums[i] == i + 1`. The one exception holds the duplicate value.

**Why this works cleanly here, unlike Set Mismatch:** in Set Mismatch there were two separate problems tangled together (a missing number _and_ a duplicate at two different array positions). Here there's no "missing" number in a separate sense — the extra array slot itself absorbs the leftover duplicate. So the value sitting at the one mismatched index is directly the answer; there's no second piece of information to extract.

---
## Code

```cpp
class Solution {
public:
    int findDuplicate(vector<int>& nums) {
        int n = nums.size();
        int index = 0;
        int output = 0;

        // Rearrange
        while (index < n) {
            int correctIndex = nums[index] - 1;
            if (nums[index] != nums[correctIndex]) {
                swap(nums[index], nums[correctIndex]);
            } else {
                index++;
            }
        }

        // Find duplicate
        for (int i = 0; i < n; i++) {
            if (nums[i] != i + 1) {
                output = nums[i];
            }
        }

        return output;
    }
};
```

### Why comparing values (`nums[index] != nums[correctIndex]`), not index vs value

Same reasoning as the earlier problems: the duplicate value can never fully settle at both `index` and `correctIndex` (only one slot can hold it), so comparing raw index equality would either miss the stopping condition or loop forever. Comparing actual values correctly recognizes "these two spots already agree — nothing more to do here."

### Why the final loop keeps overwriting `output`

In this classic version of the problem, exactly one value is duplicated (appearing exactly twice), and everything else appears exactly once. So there will be **only one index** where `nums[i] != i + 1` — this loop happens to check every index, but only one of them will actually trigger the assignment. It's written as a simple scan rather than a scan-with-`break`, but since only one mismatch ever exists, the result is the same either way.

---

## Walkthrough: `[1, 3, 4, 2, 2]` (n = 5, array size)

**Rearranging:**

- `index=0`: `nums[0]=1`, correctIndex=0, trivial equal → `index++`
- `index=1`: `nums[1]=3`, correctIndex=2. `nums[1]=3` vs `nums[2]=4` → not equal → swap → `[1, 4, 3, 2, 2]`
- `index=1`: `nums[1]=4`, correctIndex=3. `nums[1]=4` vs `nums[3]=2` → not equal → swap → `[1, 2, 3, 4, 2]`
- `index=1`: `nums[1]=2`, correctIndex=1, trivial equal → `index++`
- `index=2`: `nums[2]=3`, correctIndex=2, trivial → `index++`
- `index=3`: `nums[3]=4`, correctIndex=3, trivial → `index++`
- `index=4`: `nums[4]=2`, correctIndex=1. `nums[4]=2` vs `nums[1]=2` → equal → `index++`

Final array: `[1, 2, 3, 4, 2]`

**Final scan:**

- `i=0`: `nums[0]=1`, expected `1` → matches
- `i=1`: `nums[1]=2`, expected `2` → matches
- `i=2`: `nums[2]=3`, expected `3` → matches
- `i=3`: `nums[3]=4`, expected `4` → matches
- `i=4`: `nums[4]=2`, expected `5` → **mismatch** → `output = 2`

**Answer:** `2`

---
## Summary

| Step                        | What happens                                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Rearranging                 | Move each value to index `value - 1`, wherever possible                                                      |
| Why one slot never resolves | There are `n+1` slots but only `n` distinct values — the duplicate's second copy has nowhere "correct" to go |
| Final scan                  | The one index where `nums[i] != i + 1` holds the duplicate value directly                                    |
## Complexity

- **Time:** O(n)
- **Space:** O(1) extra

## Comparison with related problems

|Problem|Array size vs value range|What the mismatch reveals|
|---|---|---|
|Missing Number|size `n`, values `0` to `n`|Missing value = `n` if no mismatch, else the mismatched index|
|Find Disappeared Numbers|size `n`, values `1` to `n`, duplicates allowed|Every mismatched index `+1` is a missing number|
|Set Mismatch|size `n`, values `1` to `n`, one dup + one missing|One mismatch reveals both: `nums[j]` = duplicate, `j+1` = missing|
|Find the Duplicate Number|size `n+1`, values `1` to `n`, one dup (twice)|One mismatch directly reveals the duplicate value|

## One-line takeaway

With one extra seat and one value trying to sit twice, rearranging leaves exactly one seat occupied by an impostor — that impostor's value is the duplicate.