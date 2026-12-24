## Problem Statement

Given an integer array `nums` that **may contain duplicates**, return all possible subsets (the power set). The solution set **must ==not contain duplicate subsets**==. Return the solution in any order.

**Example:**

```
Input:  nums = [1, 2, 2]
Output: [[], [1], [1,2], [1,2,2], [2], [2,2]]
```

This is different from the plain "Subsets" problem in exactly one way: `nums` can have repeated numbers, and the output must still have no duplicate subsets. Without extra handling, the same include/exclude backtracking used for plain Subsets would produce the subset `[2]` twice (once for each `2` in the array) and `[2,2]` would also collide with itself in confusing ways.

### Logic Explanation

This is the same as the Subsets problem, with two additions.

1. **Sort the array first.** Sorting puts ==equal numbers next to each other,== so we can compare a number with the one before it.
2. **Skip a duplicate at the same level.** Inside the loop, if `i > startIndex` and `nums[i] == nums[i - 1]`, we skip this number. At the same level of recursion, we already used the same value as the first choice, so using it again would create a duplicate subset.

Use the same include/exclude backtracking as plain Subsets**, with one extra rule added to the loop:

> At any single recursive call, if we are about to try a number that is **equal to the previous number we already tried at this ==same call (this same level)**, skip it.==


**Why the check is `i != start && nums[i] == nums[i-1]:`**

- `nums[i] == nums[i-1]` — this candidate number is the same as the one right before it.
- `i != start` — but only skip it if there was _already an earlier choice made at this exact loop_, not if it's simply sitting next to a number used one level up. `start` marks the very first index this loop is allowed to try, so `i == start` means "this is the first number this loop is considering" — never skip that one.

- Think of it like this: if `nums = [2, 2]`, the first `2` at a given position can either be included or skipped. But the second `2` right after it ==should not be allowed to start a _new_ branch== on its own if the first `2` was skipped, because that would build the exact same subset a second time.

The rule in code is:

```cpp
if (i > start && nums[i] == nums[i - 1]) continue;
```

`i > start` means "==not the first choice at this recursion level==" — the very first number at a level is always allowed to be picked, since it hasn't been considered as a choice yet at this branch point.

## Recursion Tree View

Skipped branches (blocked by the duplicate rule) are marked in red. Obsidian renders this block as an actual diagram (Mermaid is supported natively).

```mermaid
graph TD
    A["empty"] --> B["1"]
    A --> F["2"]
    A -.skipped, dup of 2.-> X["2 again"]

    B --> C["1, 2"]
    B -.skipped, dup of 1-2.-> Y["1, 2 again"]

    C --> D["1, 2, 2"]

    F --> G["2, 2"]

    style X stroke:#f66,stroke-dasharray: 5 5
    style Y stroke:#f66,stroke-dasharray: 5 5
```

Reading the tree:

- Solid arrows are branches the code actually explores.
- Dashed red arrows mark where `continue` fired and the branch was never entered — that is exactly what stops a duplicate subset from being built.
- Compare this to the plain Subsets tree: it would have a `[1,3]`-style sibling branch under `[1]`, but here that branch is cut off before it starts.
## Code — C++

```cpp
class Solution {
public:
    vector<vector<int>> subsetsWithDup(vector<int>& nums) {
        // Sort so that equal numbers are next to each other
        sort(nums.begin(), nums.end());

        vector<vector<int>> allSubsets;
        vector<int> currentSubset;
        generateSubsets(nums, currentSubset, allSubsets, 0);
        return allSubsets;
    }

private:
    void generateSubsets(vector<int>& nums,
                         vector<int>& currentSubset,
                         vector<vector<int>>& allSubsets,
                         int startIndex) {
        // Every state of currentSubset is a valid subset, so save it
        allSubsets.push_back(currentSubset);

        // Try each remaining number as the next element
        for (int i = startIndex; i < nums.size(); i++) {
            // Skip a number equal to the previous one at the same level,
            // because it would create a duplicate subset
            if (i > startIndex && nums[i] == nums[i - 1]) {
                continue;
            }

            currentSubset.push_back(nums[i]);                        // choose
            generateSubsets(nums, currentSubset, allSubsets, i + 1); // explore
            currentSubset.pop_back();                            // undo the choice
        }
    }
};
```

## Dry Run

For `nums = [1, 2, 2]` (already sorted):

```
findSubset(start=0), currentSubset=[]
  save []                                    -> output = [[]]

  i=0 (value 1): push 1 -> [1]
    findSubset(start=1), currentSubset=[1]
      save [1]                               -> output = [[], [1]]

      i=1 (value 2): push 2 -> [1,2]
        findSubset(start=2), currentSubset=[1,2]
          save [1,2]                         -> output = [[], [1], [1,2]]

          i=2 (value 2): push 2 -> [1,2,2]
            findSubset(start=3), currentSubset=[1,2,2]
              save [1,2,2]                   -> output = [..., [1,2,2]]
              loop does not run (start=3=size); return
          pop -> [1,2]
          loop ends (i=2 was the only iteration); return
      pop -> [1]

      i=2 (value 2): check i != start (2 != 1, true) AND nums[2]==nums[1] (2==2, true)
                     -> SKIP this choice (duplicate at this level)
      loop ends; return
  pop -> []

  i=1 (value 2): push 2 -> [2]
    findSubset(start=2), currentSubset=[2]
      save [2]                               -> output = [..., [2]]

      i=2 (value 2): push 2 -> [2,2]
        findSubset(start=3), currentSubset=[2,2]
          save [2,2]                         -> output = [..., [2,2]]
          loop does not run; return
      pop -> [2]
      loop ends; return
  pop -> []

  i=2 (value 2): check i != start (2 != 0, true) AND nums[2]==nums[1] (2==2, true)
                 -> SKIP this choice (duplicate at this level)
  loop ends; return
```

**Final output:** `[[], [1], [1,2], [1,2,2], [2], [2,2]]` — 6 subsets, no duplicates, matching the expected result.

Notice the two `SKIP` lines above — those are exactly what stop `[2]` from being generated twice (once starting from index 1, once from index 2) and stop `[1,2]` and `[1,2,2]` from ever appearing more than once. Without the skip check, this same array would produce 8 subsets (`2^3`), with `[2]` and `[1,2]` each duplicated.

## Complexity

||Value|
|---|---|
|Time|O(n · 2^n) in the worst case (no duplicates) — sorting adds O(n log n), which is smaller than the subset generation cost|
|Space|O(n) for recursion depth and `currentSubset`, plus O(n · 2^n) for the output in the worst case|

## Key Difference from Plain Subsets

||Subsets|Subsets II|
|---|---|---|
|Input|unique elements|may contain duplicates|
|Extra step|none|sort first|
|Extra check in loop|none|`if (i != start && nums[i] == nums[i-1]) continue;`|
|Duplicate subsets in output|impossible anyway|must be actively prevented|

## Common Mistakes to Watch For

| Mistake                                                                      | Fix                                                         | Reason                                                                                                                                                  |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Forgetting to sort `nums` first                                              | `sort(nums.begin(), nums.end());` before backtracking       | The duplicate check `nums[i] == nums[i-1]` only works correctly ==if equal values are adjacent==                                                        |
| Using `if (i > 0 && nums[i] == nums[i-1]) continue;`                         | Use `if (i > start && ...)`                                 | `i > 0` would wrongly block picking a repeated number at the very start of a new recursion level; `i > start` only blocks repeats within the same level |
| Checking against `temp.back()` instead of `nums[i-1]`                        | Compare `nums[i]` with `nums[i-1]`                          | `temp` may not contain the previous number at all (if it was skipped), so comparing against `nums` directly is the reliable check                       |
| Using a `set<vector<int>>` to remove duplicates after generating all subsets | Skip duplicates during generation with the `i > start` rule | The set approach works but is slower and does unnecessary work; skipping early is more efficient                                                        |

## Complexity

- **Time:** O(2^n) in the worst case (no duplicates), since there are up to 2^n subsets for n numbers. With duplicates present, the actual number of unique subsets is smaller.
- **Space:** O(n) for recursion depth, not counting space used to store the answer.

## Related Patterns

- Subsets (no duplicates)
- Combination Sum II (duplicates + target sum)
- Permutations II (duplicates)