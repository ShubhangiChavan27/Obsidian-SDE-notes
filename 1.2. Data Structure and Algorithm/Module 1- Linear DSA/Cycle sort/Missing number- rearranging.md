[[Missing Number- Sum]]

**Rearranging (Cyclic Sort) Method**

Problem: 
Given an array of `n` numbers, containing distinct values from `0` to `n`, find the one number that is missing from that range.

Example: `n = 3`, so the full range is `0, 1, 2, 3`. If the array is `[3, 0, 1]`, the number `2` is missing.

---

## Core Idea

If the array had no number missing, every value would sit at the index equal to its own value. That is, `nums[i] == i` for every position.

So the plan is:

1. Rearrange the array so that each value lands at its correct index (as far as possible).
2. Then scan through the array. The first index where `nums[i] != i` is the missing number.
3. If every index matches, the missing number is `n` (the largest possible value, which never got a spot in the array).

This is called **cyclic sort** style rearranging, because we keep swapping a value into its correct spot in a chain (cycle) until everything settles.

---

## Code

```cpp
class Solution {
public:
    int missingNumber(vector<int>& nums) {
        int n = nums.size();
        int index = 0;

        // Rearrange
        while (index < n) {
            int correctIndex = nums[index];
            if (nums[index] < n && nums[index] != index) {
                swap(nums[index], nums[correctIndex]);
            } else {
                index++;
            }
        }

        // Find missing number
        for (int i = 0; i < n; i++) {
            if (nums[i] != i)
                return i;
        }

        return n;
    }
};
```

### Why `nums[index] < n` is checked

The value `n` itself has no valid index in the array (indices only go from `0` to `n-1`). So if a value equals `n`, we skip trying to place it and just move on with `index++`.

### Why `nums[index] != index` is checked

If the value is already sitting at its correct index, there's nothing to do — move to the next index.

---

## Walkthrough 1: `[1, 2, 0]`

Goal: place `1` at index 1, `2` at index 2, `0` at index 0.

- `index = 0`: `nums[0] = 1`, correctIndex = 1, `nums[0] != 0` → swap `nums[0]` and `nums[1]` → array becomes `[2, 1, 0]`
- `index = 0`: `nums[0] = 2`, correctIndex = 2, `nums[0] != 0` → swap `nums[0]` and `nums[2]` → array becomes `[0, 1, 2]`
- `index = 0`: `nums[0] = 0`, matches index → `index++`
- `index = 1`: `nums[1] = 1`, matches index → `index++`
- `index = 2`: `nums[2] = 2`, matches index → `index++`
- Loop ends (`index = 3 = n`)

**Scan:** every `nums[i] == i`. No mismatch found. **Answer:** `n = 3` is the missing number.

---

## Walkthrough 2: `[3, 0, 1]`

`n = 3`. Valid indices are `0, 1, 2`. Value `3` has no valid index (since `3` is not `< n`).

- `index = 0`: `nums[0] = 3`. Since `3` is not `< n` (3 is not < 3), ==skip== placing it → `index++` → array stays `[3, 0, 1]`
- `index = 1`: `nums[1] = 0`, correctIndex = 0, `nums[1] != 1` → swap `nums[1]` and `nums[0]` → array becomes `[0, 3, 1]`
- `index = 1`: `nums[1] = 3`. `3` is not `< n` → skip → `index++`
- `index = 2`: `nums[2] = 1`, correctIndex = 1, `nums[2] != 2` → swap `nums[2]` and `nums[1]` → array becomes `[0, 1, 3]`
- `index = 2`: `nums[2] = 3`. `3` is not `< n` → skip → `index++`
- Loop ends (`index = 3 = n`)

**Scan:**

- `nums[0] = 0` ✓ matches
- `nums[1] = 1` ✓ matches
- `nums[2] = 3` ✗ does not match `2`

**Answer:** `2` is the missing number (found at the first mismatch).

---

## Summary

|Step|What happens|
|---|---|
|Rearranging|Move each value to the index equal to its own value, wherever possible|
|Values equal to `n`|Can't be placed (no valid index), so they get skipped and stay wherever they land|
|Final scan|First index where `nums[i] != i` is the missing number|
|Nothing mismatches|The missing number is `n` itself|

## Complexity

- **Time:** O(n) — each value is swapped into place at most once overall, even though it looks like nested loops.
- **Space:** O(1) — rearranging happens ==in place==, no extra array used.

## One-line takeaway

Put every number in the seat matching its own value; whichever seat doesn't get its rightful owner reveals the missing number.