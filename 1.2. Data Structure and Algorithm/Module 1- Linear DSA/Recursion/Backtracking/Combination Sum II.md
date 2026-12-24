### The problem in simple words

This is almost the same as Combination Sum (problem 39), but with two differences:

1. Each number can be used only **once** in a group (not unlimited times like before).
2. The `candidates` list can have **duplicate numbers** in it (for example, `[1, 1, 2, 5, 6]`), but your final answer must not have two identical groups.

Example: `candidates = [10, 1, 2, 7, 6, 1, 5]`, `target = 8` Answer: `[1,1,6]`, `[1,2,5]`, `[1,7]`, `[2,6]`

### Why we sort the array first

We sort `candidates` before we start. This is important for two reasons:

1. It puts ==duplicate numbers== (like the two `1`s) ==right next to each other==, which makes them easy to detect and skip.
2. Once `remain` goes below 0, every number after that will also make it go below 0 (since the list is sorted, numbers only get bigger). So checking `remain < 0` and stopping still works correctly.
### Full code with comments

```cpp
class Solution {
public:
    vector<vector<int>> combinationSum2(vector<int>& candidates, int target) {
        vector<vector<int>> ans;         // stores all valid, unique groups
        vector<int> currentCombination;  // the group we are currently building
        sort(candidates.begin(), candidates.end()); // sort so duplicates sit next to each other
        helper(candidates, ans, currentCombination, target, 0);
        return ans;
    }

private:
    void helper(vector<int>& candidates, vector<vector<int>>& ans,
                vector<int>& currentCombination, int remain, int start) {

        // Case 1: we added too much, this path is invalid
        if (remain < 0) {
            return;
        }

        // Case 2: we hit the target exactly, save this group
        if (remain == 0) {
            ans.push_back(currentCombination);
            return;
        }

        // Case 3: try each number once, starting from "start" onward
        for (int i = start; i < candidates.size(); i++) {

            // skip duplicate numbers at the same recursion level,
            // so we don't build the same group more than once
            if (i > start && candidates[i] == candidates[i - 1]) {
                continue;
            }

            currentCombination.push_back(candidates[i]);              // choose the number
            helper(candidates, ans, currentCombination,
                   remain - candidates[i], i + 1);                    // i + 1, so this number is not reused
            currentCombination.pop_back();                            // undo the choice before trying the next number
        }
    }
};
```
### What changes from Combination Sum I

**Change 1: start moves to i + 1, not i**

In problem 39, the recursive call used `start = i` because we were allowed to reuse the same number. Here==, each number can be picked only once,== so the next recursive call must begin searching from the **next index**:

```
helper(candidates, ans, currentCombination, remain - candidates[i], i + 1);
```

**Change 2: skip duplicate numbers at the same recursion level**

This is the line your teacher gave you:

```
if (i > start && candidates[i] == candidates[i - 1]) {
    continue;
}
```

### Why this duplicate-skipping line is needed

Since the array is sorted, duplicate numbers sit next to each other. Without this check, the same value could be picked more than once at the same position in the loop, creating two groups that look identical.

Let's break down the condition piece by piece:

- `candidates[i] == candidates[i - 1]` checks if the current number is the same as the one right before it in the sorted array.
- `i > start` checks that we are not at the very first position of this loop.

**Why do we need `i > start` and not just check for duplicates directly?**

This is the part that usually confuses people, so here is the key idea:

We are allowed to use a duplicate value **once per recursion level** (once per position in the group), just not **twice at the same level**.

Think of it like this, with `candidates = [1, 1, 2]`:

- We want to be allowed to pick the first `1` and go deeper into recursion with it.
- Separately, in a different, deeper branch, we also want to be allowed to pick the second `1` on its own.
- But we do NOT want to pick the first `1`, finish that whole branch, come back up, and then pick the second `1` **at that same loop position again**, because that would just create the exact same group a second time.

`i > start` makes sure we only skip a duplicate when it is not the very first choice being tried at this level. The very first number tried at any level is always allowed, even if it happens to be a duplicate of something used earlier in a completely different branch.
![[Combination Sum II.png]]
### Full logic of the helper function

**Step 1: Check if we went too far**

```
if (remain < 0) {
    return;
}
```

Same as before. We added too much, so this path is wrong.

**Step 2: Check if we found an answer**

```
if (remain == 0) {
    ans.add(currentCombination);
    return;
}
```

Same as before. `currentCombination` adds up exactly to the target, so we save it.

**Step 3: Try each number once, skipping duplicates at this level**

```
for (int i = start; i < candidates.size(); i++) {
    if (i > start && candidates[i] == candidates[i - 1]) {
        continue;
    }
    currentCombination.add(candidates[i]);
    helper(candidates, ans, currentCombination, remain - candidates[i], i + 1);
    currentCombination.pop_back();
}
```

### A small trace to see the duplicate skip in action

`candidates = [1, 1, 2]` (already sorted), `target = 3`

```
helper(currentCombination=[], remain=3, start=0)
  i=0: candidates[0]=1, i is not > start, so no skip
       pick 1 -> currentCombination=[1]
    helper(currentCombination=[1], remain=2, start=1)
      i=1: candidates[1]=1, i is not > start (i==start==1), so no skip
           pick 1 -> currentCombination=[1,1]
        helper(currentCombination=[1,1], remain=1, start=2)
          i=2: candidates[2]=2, pick 2 -> currentCombination=[1,1,2]
            helper(remain=-1) -> remain < 0, return
          pop_back() -> back to [1,1]
        (loop ends)
      pop_back() -> back to [1]
      i=2: candidates[2]=2, pick 2 -> currentCombination=[1,2]
        helper(currentCombination=[1,2], remain=0, start=3)
          remain == 0 -> ans.add([1,2])   FOUND!
      pop_back() -> back to [1]
    (loop ends)
  pop_back() -> back to []
  i=1: candidates[1]=1, i > start (1 > 0) AND candidates[1]==candidates[0] -> SKIP
  i=2: candidates[2]=2, pick 2 -> currentCombination=[2]
    helper(currentCombination=[2], remain=1, start=3)
      loop does not run (start=3 is out of range)
  pop_back() -> back to []

Final ans = [[1,1,2], [1,2]]
```

Notice at `i=1` in the outermost call, we skipped picking the second `1` again, because we already tried starting a group with `1` at that same level (`i=0`). Without the skip, we would have gotten `[1,1,2]` and `[1,2]` a second time, as duplicate entries.

### Key differences from Combination Sum I, side by side

|Combination Sum I (39)|Combination Sum II (40)|
|---|---|
|Numbers can repeat|Each number used once|
|Recursive call uses start = i|Recursive call uses start = i + 1|
|No sorting needed|Must sort first|
|No duplicate skip needed|Needs the i > start duplicate check|

### Key things to remember

- Sort first, so duplicates are next to each other and easy to spot
- `i + 1` in the recursive call means a number cannot be reused
- The duplicate skip only applies **within the same loop** (same recursion level), which is exactly what `i > start` checks for
- The very first choice tried at any level is never skipped, even if it matches something picked in an earlier, separate branch

If the duplicate-skip condition still feels confusing, tell me and I can walk through just that one part with a simpler example.