## Problem

Given an array of numbers, find all possible subsets (the power set). The array has no duplicate numbers.            [[Recursion vs Iteration]]

### Naming Review

|Current name|Suggested name|Reason|
|---|---|---|
|`findSubset`|`generateSubsets`|The function builds all subsets, not one|
|`start`|`startIndex`|Shows that it is an index into `nums`|
|`answer`|`allSubsets`|Says what the list contains|
|`currentSubset`|`currentSubset`|Already clear, keep it|

### Logic Explanation

1. At every step, `currentSubset` is already a valid subset, so we save it first.
2. Then we try to add each remaining number, starting from `startIndex` (not from the beginning), so we ==never repeat combinations or reuse== a number.
3. After adding a number, we call the function again with `i + 1`. This means we only move forward, so we never create the same subset in a different order (for example, `[1,2]` and `[2,1]`).  
4. After the call returns, we remove the number (`pop_back`) to go back to the previous state. This step is called backtracking.

Think of it like a tree: each node is a subset, and each branch either includes or skips a number.
## Solution

``` cpp
class Solution {
public:
    vector<vector<int>> subsets(vector<int>& nums) {
        vector<vector<int>> allSubsets;   // will hold all subsets
        vector<int> currentSubset;       // current subset being built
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
            currentSubset.push_back(nums[i]);                // choose
            generateSubsets(nums, currentSubset, allSubsets, i + 1); // explore
            currentSubset.pop_back();                        // undo the choice
        }
    }
};
```
## Dry Run — The Simple Way: Include or Skip

Forget the code for a moment. For `nums = [1, 2, 3]`, you look at each number **one at a time** and make just one decision for it:

- **Include it** in the subset being built, or
- **Skip it**

That is the entire idea. Every subset is just one sequence of include/skip decisions, one decision per number.

**Decide about 1**, starting from `[]`:

- Include 1 → `[1]`
- Skip 1 → `[]`

**Decide about 2**, for each of those:

- From `[1]`: include 2 → `[1,2]` — or skip 2 → `[1]`
- From `[]`: include 2 → `[2]` — or skip 2 → `[]`

**Decide about 3**, for each of those:

- From `[1,2]`: include 3 → `[1,2,3]` — or skip 3 → `[1,2]`
- From `[1]`: include 3 → `[1,3]` — or skip 3 → `[1]`
- From `[2]`: include 3 → `[2,3]` — or skip 3 → `[2]`
- From `[]`: include 3 → `[3]` — or skip 3 → `[]`

Once every number has been decided on, whatever you are holding is one finished subset:

```
[], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3]
```

That is 8 subsets total, which matches 2^3 (since `nums` has 3 elements).

### How this maps to the code

The code ==never writes an explicit "include vs skip" if-else==. It gets the same effect through the loop and recursion:

- **"Include a number"** = `temp.push_back(nums[i])`, then call `Helper` again - this walks one step deeper into that path.
- **"Skip a number"** = simply not calling `Helper` with that number at all - the `for` loop just moves on to the next `i`.
- **`pop_back()`** = "undo the include" - this puts `temp` back to how it was, so the same position can now be explored as if that number had been skipped.

The `start` index is just the code's way of saying =="only look at numbers that come after the ones already decided on,"== which is what stops the same subset from being built more than once in a different order.

## Expected Count

`nums` has 3 numbers, so there are `2^3 = 8` subsets in total.

## Naming the Calls

To make the table easy to follow, each recursive call is given a letter/number as soon as it starts:

| Call          | start= | newSubset when it starts |
| ------------- | ------ | ------------------------ |
| Call 1 (main) | 0      | `[]`                     |
| Call 2        | 1      | `[1]`                    |
| Call 3        | 2      | `[1,2]`                  |
| Call 4        | 3      | `[1,2,3]`                |
| Call 5        | 3      | `[1,3]`                  |
| Call 6        | 2      | `[2]`                    |
| Call 7        | 3      | `[2,3]`                  |
| Call 8        | 3      | `[3]`                    |

## Full Step-by-Step Table (Every pop_back Included)

| Step | Call | Action                                                    | newSubset after | ans after                |
| ---- | ---- | --------------------------------------------------------- | --------------- | ------------------------ |
| 1    | 1    | starts, saves newSubset                                   | `[]`            | `[[]]`                   |
| 2    | 1    | loop i=0: push 1                                          | `[1]`           |                          |
| 3    | 2    | starts, saves newSubset                                   | `[1]`           | `[[],[1]]`               |
| 4    | 2    | loop i=1: push 2                                          | `[1,2]`         |                          |
| 5    | 3    | starts, saves newSubset                                   | `[1,2]`         | `[[],[1],[1,2]]`         |
| 6    | 3    | loop i=2: push 3                                          | `[1,2,3]`       |                          |
| 7    | 4    | starts, saves newSubset                                   | `[1,2,3]`       | `[[],[1],[1,2],[1,2,3]]` |
| 8    | 4    | loop does not run (start=3=size); returns to call 3       | `[1,2,3]`       |                          |
| 9    | 3    | pop_back after call 4 returns                             | `[1,2]`         |                          |
| 10   | 3    | loop ends (i=2 was its only iteration); returns to call 2 | `[1,2]`         |                          |
| 11   | 2    | pop_back after call 3 returns                             | `[1]`           |                          |
| 12   | 2    | loop i=2: push 3                                          | `[1,3]`         |                          |
| 13   | 5    | starts, saves newSubset                                   | `[1,3]`         | `[...,[1,3]]`            |
| 14   | 5    | loop does not run; returns to call 2                      | `[1,3]`         |                          |
| 15   | 2    | pop_back after call 5 returns                             | `[1]`           |                          |
| 16   | 2    | loop ends (i=1,2 both done); returns to call 1            | `[1]`           |                          |
| 17   | 1    | pop_back after call 2 returns                             | `[]`            |                          |
| 18   | 1    | loop i=1: push 2                                          | `[2]`           |                          |
| 19   | 6    | starts, saves newSubset                                   | `[2]`           | `[...,[2]]`              |
| 20   | 6    | loop i=2: push 3                                          | `[2,3]`         |                          |
| 21   | 7    | starts, saves newSubset                                   | `[2,3]`         | `[...,[2,3]]`            |
| 22   | 7    | loop does not run; returns to call 6                      | `[2,3]`         |                          |
| 23   | 6    | pop_back after call 7 returns                             | `[2]`           |                          |
| 24   | 6    | loop ends (i=2 was its only iteration); returns to call 1 | `[2]`           |                          |
| 25   | 1    | pop_back after call 6 returns                             | `[]`            |                          |
| 26   | 1    | loop i=2: push 3                                          | `[3]`           |                          |
| 27   | 8    | starts, saves newSubset                                   | `[3]`           | `[...,[3]]`              |
| 28   | 8    | loop does not run; returns to call 1                      | `[3]`           |                          |
| 29   | 1    | pop_back after call 8 returns                             | `[]`            |                          |
| 30   | 1    | loop ends (i=0,1,2 all done); call 1 finishes             | `[]`            | — done —                 |

## Final Result

`ans = [[], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3]]`

That is 8 subsets, matching `2^3` - and no duplicates, since `start` always moves forward and never revisits an earlier number.

## The Detail That's Easiest to Compress by Mistake

Every single recursive call has exactly one `pop_back()` waiting for it, right after it returns - even when that call didn't loop at all (like calls 4, 5, 7, and 8 above). It is tempting to jump straight from "a subset was saved" to "the next subset was saved," skipping the pop_back steps in between. But each pop_back is a real state change to `newSubset`, and skipping it on paper is exactly how a dry run can look like it "worked" while actually hiding a missed step - the same way returning to the wrong call did in the `findSums` dry runs.

**Good practice for revision:** cover the "newSubset after" column and try to predict it purely from the "Action" column - if you can consistently get the pop_back steps right without peeking, you've internalized this part.

## Dry Run - Table with Levels

This is the same trace as a table, with a **level** column added. The level is just the value of `start` for that call — it tells you exactly where in the recursion you are, which matters when you "return" from a call, because that level's `for` loop may still have more numbers left to try.

| level (start)   | action                                     | temp    | ans after this point            |
| --------------- | ------------------------------------------ | ------- | ------------------------------- |
| 0               | i=0, push 1                                | [1]     |                                 |
| 1               | i=1, push 2                                | [1,2]   |                                 |
| 2               | i=2, push 3                                | [1,2,3] |                                 |
| 3               | loop doesn't run (start == size)           | [1,2,3] | [ ], [1], [1,2], [1,2,3]        |
| back to level 2 | pop 3 → [1,2]; loop ends (no i=3)          | [1,2]   |                                 |
| back to level 1 | pop 2 → [1]; loop continues, i=2, push 3   | [1,3]   |                                 |
| 3               | loop doesn't run                           | [1,3]   | [ ], [1], [1,2], [1,2,3], [1,3] |
| back to level 1 | pop 3 → [1]; loop ends (no i=3)            | [1]     |                                 |
| back to level 0 | pop 1 → [ ]; loop continues, i=1, push 2   | [2]     |                                 |
| 1               | i=2, push 3                                | [2,3]   |                                 |
| 3               | loop doesn't run                           | [2,3]   | ..., [2], [2,3]                 |
| back to level 1 | pop 3 → [2]; loop ends                     | [2]     |                                 |
| back to level 0 | pop 2 → [ ]; loop continues, i=2, push 3   | [3]     |                                 |
| 2               | loop doesn't run                           | [3]     | ..., [2], [2,3], [3]            |
| back to level 0 | pop 3 → [ ]; loop ends (i=3 stops, size=3) | [ ]     | done                            |

**Final `ans`:**

```
[ ], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3]
```

**The key thing this table makes clear:** returning from a recursive call does not mean that level is finished. Level 0's loop starts with `i=0` (the number 1), but after that whole branch is done, level 0's loop is still not over — it moves on to try `i=1` (the number 2), and later `i=2` (the number 3). ==Every level keeps running its own `for` loop until it runs out of numbers to try==, no matter how deep the recursion inside one iteration went.

This is also why the tree has exactly three main branches at the top — one for each starting number (1, 2, and 3) — while every level below the top only branches into the numbers that come _after_ it.

## Recursion Tree View

This is the same dry run as a tree. Each node is a call to `Helper`, labeled with `temp` at that point. Obsidian renders the block below as an actual diagram (Mermaid is supported natively).

```mermaid
graph TD
    A["[ ]"] --> B["[1]"]
    A --> F["[2]"]
    A --> H["[3]"]

    B --> C["[1,2]"]
    B --> E["[1,3]"]

    C --> D["[1,2,3]"]

    F --> G["[2,3]"]
```

Reading the tree:

- Every node itself is a saved subset (that is the `ans.push_back(temp)` line running before the loop starts).
- Going down a branch = "choose" a number (push).
- Coming back up a branch = "un-choose" (pop), so the code can try a sibling branch.
- A leaf is reached when `start` has moved past the last index, so the `for` loop has nothing left to try.

## Call Stack View

This shows the same trace as a stack, growing downward when a call is made and shrinking upward when a call returns (after its pop).

```
Helper(temp=[], start=0)                         ans=[[]]
│
├─ push 1 → Helper(temp=[1], start=1)            ans=[[],[1]]
│   │
│   ├─ push 2 → Helper(temp=[1,2], start=2)      ans=[...,[1,2]]
│   │   │
│   │   └─ push 3 → Helper(temp=[1,2,3], start=3) ans=[...,[1,2,3]]
│   │       └─ (loop empty, return)
│   │   pop 3 → temp=[1,2]
│   │   (loop ends, return)
│   pop 2 → temp=[1]
│   │
│   ├─ push 3 → Helper(temp=[1,3], start=3)      ans=[...,[1,3]]
│   │   └─ (loop empty, return)
│   pop 3 → temp=[1]
│   (loop ends, return)
pop 1 → temp=[]
│
├─ push 2 → Helper(temp=[2], start=2)            ans=[...,[2]]
│   │
│   └─ push 3 → Helper(temp=[2,3], start=3)      ans=[...,[2,3]]
│       └─ (loop empty, return)
│   pop 3 → temp=[2]
│   (loop ends, return)
pop 2 → temp=[]
│
├─ push 3 → Helper(temp=[3], start=3)            ans=[...,[3]]
│   └─ (loop empty, return)
pop 3 → temp=[]
(loop ends, return)
```

Each indent level here is one ==stack frame== — one active call to `Helper` sitting on the call stack, waiting for its recursive child to return before it can pop and move to the next `i`.

## Common Mistakes (from earlier draft)

| Mistake                             | Fix                                         | Reason                                                                                     |
| ----------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `ans.add(temp)`                     | `ans.push_back(temp)`                       | C++ vectors use `push_back`, not ==`add` (that is a Java method)==                         |
| `temp.add(nums[i])`                 | `temp.push_back(nums[i])`                   | Same reason                                                                                |
| `temp.pop_back(); temp.remove(...)` | `temp.pop_back();`                          | Only one removal is needed; `remove()` on a vector this way is not valid                   |
| `Helper(ans, nums, ans, temp, 0)`   | `Helper(nums, ans, temp, 0)`                | Arguments must match the function definition's order, and `ans` should not be passed twice |
| `ans` declared as `vector<int>`     | `ans` declared as `vector<vector<int>>`     | `ans` holds a list of subsets, so it must be a vector of vectors                           |
| `temp` passed by value              | `temp` passed by reference (`vector<int>&`) | Avoids copying the vector at every recursive call                                          |

## Complexity

- **Time:** O(2^n) — there are 2^n subsets for n numbers.
- **Space:** O(n) for recursion depth (not counting space used to store the answer).

## Related Patterns

- Subsets II (array with duplicates)
- Combination Sum
- Permutations

