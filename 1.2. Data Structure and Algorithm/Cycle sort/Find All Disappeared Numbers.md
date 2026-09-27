**Problem**

Given an array of `n` numbers, with values from `1` to `n` (some values repeat, some are missing), find **all** the numbers in the range `1` to `n` that do not appear in the array.

Example: `n = 4`, array is `[4, 3, 2, 7]`... but since values must be between `1` and `n`, a valid example is `[4, 3, 2, 2]`. Here `1` never shows up, so it's the missing number. This method can find several missing numbers at once, not just one.

---
## Core Idea

This is the same rearranging (cyclic sort) idea used in the [[Missing number- rearranging]] problem, with one difference: here the values run from `1` to `n` instead of `0` to `n-1`.

Since value `1` belongs at index `0`, value `2` belongs at index `1`, and so on, the correct index for any value `v` is `v - 1`.

So the plan is:

1. Rearrange the array so every value lands at index `value - 1`, wherever possible.
2. Scan through the array. Any index `j` where `nums[j] != j + 1` means the correct value for that spot never arrived - so `j + 1` is a missing number.
3. Collect every such missing number into the output list.

---
## Code

```cpp
class Solution {
public:
    vector<int> findDisappearedNumbers(vector<int>& nums) {
        int n = nums.size();
        int index = 0;
        vector<int> output;  // empty - push_back()

        while (index < n) {
            int correctIndex = nums[index] - 1;
            if (nums[index] != nums[correctIndex]) {
                swap(nums[index], nums[correctIndex]);
            } else {
                index++;
            }
        }
        for (int j = 0; j < n; j++) {
            if (nums[j] != j + 1) {
                output.push_back(j + 1);
            }
        }

        return output;
    }
};
```

### Why the check is `nums[index] != nums[correctIndex]`, not `index != correctIndex`

In [[Missing number- rearranging]], values were unique, so checking `nums[index] != index` was enough.

Here, values can **repeat** (since some numbers are missing, others take their place twice). If we only checked `index != correctIndex`, a ==duplicate value could keep swapping with itself forever,== since two copies of the same number would never truly "match" by index alone. Comparing the actual values `nums[index]` and `nums[correctIndex]` avoids this — once both spots hold the same value, we stop and move on, even if it's a duplicate sitting in a spot that isn't strictly its own original position.

### Why no upper-bound check like `< n` is needed here

In this problem, every value is guaranteed to already be within `1` to `n`, so `correctIndex = nums[index] - 1` is always a valid index. That's different from Missing Number, where a value could equal `n` and have no valid slot.

---

## Walkthrough: `[4, 3, 2, 2]` (n = 4)

Goal: place `1` at index 0, `2` at index 1, `3` at index 2, `4` at index 3.

- `index = 0`: `nums[0] = 4`, correctIndex = 3, `nums[0]=4` vs `nums[3]=2` → not equal → swap → array becomes `[2, 3, 2, 4]`
- `index = 0`: `nums[0] = 2`, correctIndex = 1, `nums[0]=2` vs `nums[1]=3` → not equal → swap → array becomes `[3, 2, 2, 4]`
- `index = 0`: `nums[0] = 3`, correctIndex = 2, `nums[0]=3` vs `nums[2]=2` → not equal → swap → array becomes `[2, 2, 3, 4]`
- `index = 0`: `nums[0] = 2`, correctIndex = 1, `nums[0]=2` vs `nums[1]=2` → equal → `index++`
- `index = 1`: `nums[1] = 2`, correctIndex = 1, `nums[1]=2` vs `nums[1]=2` → equal (comparing with itself) → `index++`
- `index = 2`: `nums[2] = 3`, correctIndex = 2 → `nums[2]=3` vs `nums[2]=3` → equal → `index++`
- `index = 3`: `nums[3] = 4`, correctIndex = 3 → equal → `index++`
- Loop ends

Final array: `[2, 2, 3, 4]`

**Scan:**

- `nums[0] = 2`, expected `1` → mismatch → `1` is missing
- `nums[1] = 2`, expected `2` → matches
- `nums[2] = 3`, expected `3` → matches
- `nums[3] = 4`, expected `4` → matches

**Answer:** `[1]` is missing.

---
## Summary

|Step|What happens|
|---|---|
|Rearranging|Move each value to index `value - 1`, wherever possible|
|Duplicates|A repeated value can't fill two spots, so one of its "true" spots stays occupied by something else|
|Final scan|Every index `j` where `nums[j] != j + 1` reveals a missing number `j + 1`|
|Result|Can return more than one missing number, unlike the single-missing-number version|

## Complexity

- **Time:** O(n) — same reasoning as Missing Number; each value moves toward its correct spot at most once overall.
- **Space:** O(1) extra, aside from the output list (which the problem requires anyway).

## One-line takeaway

Same seating idea as Missing Number, but since values can repeat, some seats are never claimed at all — the empty seats are your answer.