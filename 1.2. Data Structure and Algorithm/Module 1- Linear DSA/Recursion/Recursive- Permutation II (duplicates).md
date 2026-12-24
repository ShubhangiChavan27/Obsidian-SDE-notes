## Problem

Given a collection of numbers, `nums`, that might contain duplicates, return all possible unique permutations, in any order.

**Example** Input: `nums = [1,1,2]` Output: `[[1,1,2], [1,2,1], [2,1,1]]`

## Understanding the Problem

We need all **unique** permutations of a list that may contain duplicate numbers. A plain  (permutation algorithm will generate the same permutation more than once when ==duplicate== numbers are swapped into the same position. We need a way to ==avoid== generating a permutation that has already been produced.

---
## Why a Simple Swap-Based Approach Fails

A common first attempt swaps elements into the current position and recurses. When two elements have the same value, swapping them still counts as a "different" swap in code, but the resulting array is identical to one already generated. The swap approach does not track "has this value already been placed at this position," so duplicates slip through.

---
## Approach

1. **Sort** the input first. This places equal values next to each other.
2. Build permutations by **choosing one number at a time** to place next, instead of swapping.
3. Keep a `usedFlag` array to mark which numbers have already been placed in the current path.
4. **Skip duplicates at the same recursion level**: if the current number is equal to the previous number, and the previous number is _not currently used_ (meaning it was already tried and fully explored at this level, then backtracked), skip the current one. This prevents choosing the same value twice for the same "slot," which is what causes duplicate results.

---
## Code (C++)

```cpp
class Permutation {
public:
    vector<vector<int>> solve(vector<int> nums) {
        vector<vector<int>> result;      // stores all unique permutations
        vector<int> currentPath;         // the permutation being built
        vector<bool> usedFlag(nums.size(), false); // tracks which indices are placed

        // Sorting brings equal numbers next to each other,
        // which is required for the duplicate-skip check to work
        sort(nums.begin(), nums.end());

        buildPermutations(nums, usedFlag, currentPath, result);
        return result;
    }

private:
    void buildPermutations(
        vector<int>& nums,
        vector<bool>& usedFlag,
        vector<int>& currentPath,
        vector<vector<int>>& result
    ) {
        // Base case: a full permutation has been built
        if (currentPath.size() == nums.size()) {
            result.push_back(currentPath);
            return;
        }

        for (int i = 0; i < nums.size(); i++) {
            // Skip a number that is already placed in the current path
            if (usedFlag[i]) {
                continue;
            }

            // Skip duplicate values at the same recursion level.
            // nums[i] == nums[i-1]   -> same value as the previous one
            // !usedFlag[i-1]         -> the previous equal value was already
            //                          fully explored and backtracked from,
            //                          so using it again here would repeat work
            if (i > 0 && nums[i] == nums[i - 1] && !usedFlag[i - 1]) {
                continue;
            }

            // Choose nums[i]
            usedFlag[i] = true;
            currentPath.push_back(nums[i]);

            // Explore further with this choice
            buildPermutations(nums, usedFlag, currentPath, result);

            // Un-choose nums[i] (backtrack)
            currentPath.pop_back();
            usedFlag[i] = false;
        }
    }
};
```

---
## Walkthrough with nums = [1,1,2]

1. Sort: `[1,1,2]`
2. At the first position, we try index 0 (value `1`) — allowed, since it is the first element.
3. At the same level, when we reach index 1 (also value `1`), we check: `nums[1] == nums[0]` and `usedFlag[0]` is currently `false` (already backtracked) — so it gets **skipped**, avoiding a duplicate path.
4. This produces exactly: `[1,1,2]`, `[1,2,1]`, `[2,1,1]` — no repeats.

---
## Complexity

- **Time:** O(n! × n) in the worst case — generating all permutations, each of length n.
- **Space:** O(n) for recursion depth and the `usedFlag` / `currentPath` arrays, not counting the space used to store the output.

---

## Key Takeaway

Sort first, then skip a duplicate value at the same recursion level whenever the identical value right before it has already been fully explored (`!usedFlag[i-1]`). This single check is what turns a general permutation generator into one that produces only unique results.

---
## Question

Why is this condition used?

```cpp
if ((i != 0) && (nums[i] == nums[i-1]) && usedFlag[i]) continue;
```

## Short Answer

As written, this line checks `usedFlag[i]` — the flag for the **current** index — not `usedFlag[i-1]`. This is very likely a small mistake. The condition does nothing useful in this form.

---

## Why usedFlag[i] Does Not Work

Look at the order of checks inside the loop:

```cpp
for (int i = 0; i < nums.size(); i++) {
    if (usedFlag[i]) continue;   // skip if index i is already placed

    if ((i != 0) && (nums[i] == nums[i-1]) && usedFlag[i]) continue;
    // this line can never trigger a skip here,
    // because the line above already guarantees usedFlag[i] is false
    // by the time execution reaches this point
    ...
}
```

By the time execution reaches the second `if`, we already know `usedFlag[i]` is `false` — otherwise the first `if` would already have skipped it. So the condition `usedFlag[i]` inside the second check is always `false`, and `continue` never runs. The check does nothing, and duplicate permutations would still appear in the output.

---

## The Correct Condition

The correct check compares against the **previous** index's flag, with a negation:

```cpp
if ((i != 0) && (nums[i] == nums[i-1]) && !usedFlag[i-1]) continue;
```

---

## Why !usedFlag[i-1] Is Correct

Think of two identical values, say two `1`s at index `0` and index `1`, after sorting.

- `usedFlag[i-1]` being `false` at this moment means: the previous `1` (index 0) is **not currently part of the path** — it was ==already placed earlier==, used to build full permutations, and then backtracked (removed).
- If we now try to place the second `1` (index 1) into the **same open slot**, we would just be repeating the exact same choice as before, only using a different index. The resulting permutation would be identical to one already built.
- So the rule is: **only allow the first occurrence of a repeated value to be tried at each open slot**. If the earlier identical value has already been tried and removed (`!usedFlag[i-1]`), skip trying the next identical value at this same slot.

If the condition instead required `usedFlag[i-1]` to be `true` (not negated), it would mean the previous `1` is still active in the current path — but that cannot happen here anyway, since one slot holds only one value at a time. So that version would also never skip anything.

---
## Quick Trace

`nums = [1, 1, 2]`, filling the first slot:

|i|nums[i]|usedFlag[i-1]|Skip?|
|---|---|---|---|
|0|1|— (i = 0, no check)|No, place it|
|1|1|`false` (index 0 was placed, then backtracked)|**Yes, skip**|
|2|2|not equal to nums[1]|No, place it|

This is exactly what prevents index 1's `1` from starting a second, duplicate branch.

---

## Key Takeaway

The condition needs `!usedFlag[i-1]`, not `usedFlag[i]`. Checking the current index's flag is redundant, since the loop already guarantees it is `false` at that point — it can never stop duplicates. Checking the **previous** index's flag, negated, is what correctly detects "this identical value was already fully explored and removed," which is the signal to skip.

## Code Under Review

```cpp
class Permutation {
public:
     vector<vector<int>> solve(vector<int> input) {
          sort(input.begin(),input.begin());
          vector<vector<int>> output;
          vector<int> currentPermutation;
          vector<bool> usedFlag(input.size(),false);
          findPermutation(input,output,currentPermutation,usedFlag);
          return output;		
     }
     void findPermutation(vector<int> &input,vector<vector<int>>& output,
                         vector<int> &currentPermutation,vector<bool> usedFlag){
          if(currentPermutation.size()==input.size()){
               output.push_back(currentPermutation);
               return;
          }
          for(int i=0;i<input.size();i++){
               if(usedFlag[i]) continue;
               if((i!=0) && (input[i]==input[i-1]) && !usedFlag[i-1]) {continue; }
               currentPermutation.push_back(input[i]);
               usedFlag[i]=true;
               findPermutation(input,output,currentPermutation,usedFlag);
               currentPermutation.pop_back();
               usedFlag[i]=false;
          }
     }
};
```

## Bug 1: Sort Range Is Empty

```cpp
sort(input.begin(),input.begin());
```

Both arguments here are `input.begin()` — the same iterator, referring to the same position. This tells `sort` to sort the range from `begin()` to `begin()`, which is an empty range containing zero elements. **Nothing gets sorted.** The array stays in its original input order.

### The Fix

```cpp
sort(input.begin(), input.end());
```

### Why This Matters

The duplicate-skip condition only works correctly when **equal values sit next to each other** in the array. Sorting is what guarantees this adjacency.

Without sorting:

- For an input like `[2,1,1]`, the two `1`s happen to already be adjacent by coincidence, so the bug might not surface here.
- For an input like `[1,2,1]`, the two `1`s are **not adjacent**. The condition `input[i] == input[i-1]` never becomes true for these two values, so the skip never triggers, and duplicate permutations appear in the final output.

This is the kind of bug that can pass some test cases and fail others, depending on whether the specific input already happens to have duplicates positioned next to each other.

---

## Bug 2 (Minor): usedFlag Passed by Value

```cpp
void findPermutation(vector<int> &input, vector<vector<int>>& output,
                      vector<int> &currentPermutation, vector<bool> usedFlag)
```

Here, `input` and `currentPermutation` are passed **by reference** (`&`), but `usedFlag` is passed **by value** (no `&`).

This is **not a correctness bug** — since `usedFlag[i] = true` is set right before the recursive call and reset to `false` right after it returns, each stack frame still sees the correct state whenever it needs it. However, it does mean a full copy of the `usedFlag` vector is created on **every single recursive call**, adding unnecessary time and memory overhead compared to passing it by reference.

### The Fix (for consistency and performance)

```cpp
void findPermutation(vector<int> &input, vector<vector<int>>& output,
                      vector<int> &currentPermutation, vector<bool> &usedFlag)
```

---

## Summary Table

|Issue|Type|Effect|
|---|---|---|
|`sort(input.begin(), input.begin())`|Correctness bug|Array never actually gets sorted; duplicate permutations can appear for inputs where equal values are not already adjacent, e.g. `[1,2,1]`|
|`usedFlag` passed by value|Performance issue only|Extra copying on every recursive call; does not affect correctness|

---

## Key Takeaway

`sort(begin(), begin())` is a classic typo — it compiles fine and runs without error, but sorts nothing because the range has zero elements. Always double-check that the second argument to `sort` is `end()`, not a repeated `begin()`. A correctness bug like this can silently pass test cases where duplicates happen to already be adjacent, and only fail on inputs where they are not — making it easy to miss during casual testing.