**Set Mismatch — Rearranging (Cyclic Sort) Method**
## Problem

An array of `n` numbers should contain every value from `1` to `n` exactly once. Instead, one number got duplicated (appears twice) and, because of that, another number is missing. Find both: `[duplicate, missing]`.

Example: `n = 4`, array `[1, 2, 2, 4]`. Here `2` is duplicated and `3` is missing. Answer: `[2, 3]`.

---
## Core Idea

Same rearranging (cyclic sort) idea as [[Find All Disappeared Numbers]]: value `v` belongs at index `v - 1`.

The important difference from that problem: here there is **exactly one** duplicate and **exactly one** missing number — nothing more. Because of that, after rearranging, there will be **exactly one** index `j` where `nums[j] != j + 1`. At that single spot:

- `nums[j]` is the number that's duplicated (it's sitting in a spot that isn't its own, because its real spot is already taken by another copy of itself)
- `j + 1` is the number that's missing (its rightful owner never showed up to claim this spot)

So once the rearranging is done, one single pass finds both answers together, at the same index.

---

## The Rearranging Step (this part works correctly)

```cpp
int n = nums.size();
int index = 0;

while (index < n) {
    int correctIndex = nums[index] - 1;
    if (nums[index] != nums[correctIndex]) {
        swap(nums[index], nums[correctIndex]);
    } else {
        index++;
    }
}
```

This is identical to the [[Find All Disappeared Numbers]] rearranging step — comparing actual values (not just index positions) is what keeps a duplicate value from causing an infinite swapping loop.

---

## ⚠️ Bug in the Original Final Loop

The original code tried to find the duplicate and the missing number using a `count` variable:

```cpp
// Original (buggy) version
int count = 0;
for (int j = 0; j < n; j++) {
    if (nums[j] == j + 1) {
        count++;
    }
    if (nums[j] != j + 1) {
        output.push_back(j + 1);
    } else if (count > 1) {
        output.push_back(nums[j]);
    }
}
```

**Why this is wrong:** `count` just tracks how many positions are correctly placed so far. Once `count` passes `1`, the `else if (count > 1)` branch starts triggering on every future correctly-placed position — not just on the duplicate. So the output ends up with extra, unrelated numbers.

**Example of the bug:** with `nums = [1, 2, 2, 4]`, the rearranged array is `[1, 2, 2, 4]`. The buggy loop returns `[2, 3, 4]` instead of the correct `[2, 3]` — it wrongly adds `4`, which is just a correctly-placed value, not the duplicate.

---
## Corrected Final Loop

Since only one mismatch index exists, there's no need to count anything — just find that one spot:

```cpp
class Solution {
public:
    vector<int> findErrorNums(vector<int>& nums) {
        vector<int> output;
        int n = nums.size();
        int index = 0;

        // Rearrange
        while (index < n) {
            int correctIndex = nums[index] - 1;
            if (nums[index] != nums[correctIndex]) {
                swap(nums[index], nums[correctIndex]);
            } else {
                index++;
            }
        }

        // Find the one mismatch: duplicate and missing sit at the same spot
        for (int j = 0; j < n; j++) {
            if (nums[j] != j + 1) {
                output.push_back(nums[j]);   // duplicate
                output.push_back(j + 1);     // missing
                break;
            }
        }

        return output;
    }
};
```

---

## Walkthrough: `[1, 2, 2, 4]` (n = 4)

**Rearranging:**

- `index=0`: `nums[0]=1`, correctIndex=0, `nums[0]==nums[0]` → equal → `index++`
- `index=1`: `nums[1]=2`, correctIndex=1, `nums[1]==nums[1]` → equal → `index++`
- `index=2`: `nums[2]=2`, correctIndex=1, `nums[2]=2` vs `nums[1]=2` → equal → `index++`
- `index=3`: `nums[3]=4`, correctIndex=3, equal → `index++`

Array stays `[1, 2, 2, 4]`.

**Final scan:**

- `j=0`: `nums[0]=1`, expected `1` → matches
- `j=1`: `nums[1]=2`, expected `2` → matches
- `j=2`: `nums[2]=2`, expected `3` → **mismatch found** → `nums[2]=2` is the duplicate, `j+1=3` is the missing number → `break`

**Answer:** `[2, 3]`

---

## Summary

| Step          | What happens                                                                                                               |
| ------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Rearranging   | Move each value to index `value - 1`, wherever possible (same as [[Find All Disappeared Numbers]])                         |
| Key fact      | Exactly one duplicate and one missing means exactly one mismatched index remains                                           |
| At that index | `nums[j]` = the duplicate, `j + 1` = the missing number                                                                    |
| Pitfall       | Don't try to count matches to "detect" the duplicate — a single direct mismatch check is enough and avoids false positives |

## Complexity

- **Time:** O(n)
- **Space:** O(1) extra, aside from the output list

## One-line takeaway

With only one duplicate and one missing number, rearranging leaves exactly one seat wrong — whoever is sitting there is the duplicate, and the seat number itself is the missing value.