Pattern - Counting Growth in Backtracking: 2^n vs n! vs nCk

[[What is Backtracking]], [[Subsets II (With Duplicates)]], and [[Recursive- Permutation]] 

## Why This Matters

Three backtracking problems can look almost identical in code — a loop, a choose/explore/un-choose pattern, a base case — but produce a completely different **number** of results. Recognizing _why_ a problem grows like `2^n`, `n!`, or `n choose k` helps you predict the size of the answer before writing any code, and helps you sanity-check a dry run: if your result count doesn't match the expected formula, you know something was skipped or double-counted.

## The Core Question to Ask

> **At each step, how many choices are actually available, and does that number of choices shrink as we go deeper?**

This single question tells you which growth pattern a problem follows.
## Pattern 1  Fixed Choices Per Step → `2^n` (Subsets)

In Subsets, each number in the array gets exactly **one decision**: include it, or don't. That decision has exactly **2 options**, and this stays true no matter how many numbers have already been decided.

- Number 1: 2 choices (include / exclude)
- Number 2: 2 choices (include / exclude)
- Number 3: 2 choices (include / exclude)
- …

Multiplying: `2 × 2 × 2 × ... (n times) = 2^n`.

**The identifying feature:** every element gets looked at exactly once, and it always has the same 2 options, regardless of what has already been decided.
## Pattern 2  Shrinking Choices Per Step → `n!` (Permutations)

In Permutations, every position in the arrangement asks "which number goes here?" — and the answer is "any number that hasn't been placed yet." The number of _available_ choices is not fixed; it shrinks by exactly one every time a number gets placed.

- Position 1: `n` numbers are available (none placed yet)
- Position 2: `n - 1` numbers are available (one is already placed)
- Position 3: `n - 2` numbers are available
- …
- Last position: only `1` number is left

Multiplying: `n × (n-1) × (n-2) × ... × 1 = n!`.

**The identifying feature:** the same set of numbers gets reused across every branch, but each one can only be placed once _per arrangement_, so the pool of available options drains as the arrangement fills up.
## Pattern 3  Fixed Choices, But a Fixed Result Size Too → `n choose k` (Combinations)

Combinations asks: "pick exactly `k` numbers out of `n`, order doesn't matter." This looks like Subsets (each number is either picked or not), but with one extra rule: **stop as soon as `k` numbers have been picked**, and never let the result be smaller or larger than `k`.

- Like Subsets, moving a `start` index forward prevents picking the same number twice or generating the same group in two different orders.
- Unlike Subsets, we don't save _every_ state - only the states where the current group has reached exactly size `k`. States that run out of remaining numbers before reaching size `k` are simply dead ends (this is a natural place for **pruning**: if there aren't enough numbers left to reach size `k`, stop early instead of continuing anyway). 

**Dictionary** : Pruning is a process of cutting away dead, overgrown, or unwanted parts from a plant, tree

**Worked example:** choose 2 numbers out of `[1, 2, 3]` (`n=3, k=2`):

```
Result: [[1,2], [1,3], [2,3]]
```

That's `3! / (2! × (3-2)!) = 6 / (2×1) = 3` combinations — far fewer than the `2^3 = 8` subsets of all sizes, because we're only keeping the ones with exactly 2 elements.

**The identifying feature:** the problem ==fixes a target _size_== for every result (e.g., "return all combinations of size `k`"), and stops building a group as soon as that size is reached, rather than saving every partial group like Subsets does.
## Side-by-Side Comparison

||Subsets|Permutations|Combinations|
|---|---|---|---|
|Question asked at each step|"Include this number or not?"|"Which unused number goes in this position?"|"Include this number in the group or not?"|
|Choices available at a step|Always exactly 2|Starts at `n`, shrinks by 1 each level|Always exactly 2 (like Subsets)|
|Does order matter in the result?|No  `[1,2]` is the same subset regardless of build order|Yes  `[1,2]` and `[2,1]` are different results|No  `[1,2]` is the same combination regardless of build order|
|Is every state saved, or only some?|Every state saved (any size counts)|Only complete arrangements (size = `n`) are saved|Only states where the group has reached exactly size `k` are saved|
|How "already used" is tracked in code|A `start` index that only moves forward (never revisit earlier numbers)|A `used[]` array (any number can go in any position, so a moving index isn't enough)|A `start` index that only moves forward (same as Subsets)|
|Growth formula|`2^n`|`n!`|`n! / (k! × (n-k)!)`|
|Example (`n=3`)|`2^3 = 8` results|`3! = 6` results|`n=3, k=2` → `3` results|
|Example (`n=4`)|`2^4 = 16` results|`4! = 24` results|`n=4, k=2` → `6` results|
## How to Tell Which Pattern a New Problem Follows

Ask these questions about the problem:

1. **Does every element get a yes/no decision, independent of the others, and does every partial group count as a valid result (==any size allowed==)?** → If yes, suspect `2^n` (==Subsets==-style).
    
2. **Does the problem require arranging or ordering _all_ the elements, where a used element can never be reused within the same result?** → If yes, suspect `n!` (Permutations-style).
    
3. **Does the problem fix a target size `k` for every result, where order inside the group doesn't matter?** → If yes, suspect `n choose k` (Combinations-style) — and look for a chance to stop early (prune) once there aren't enough numbers left to reach size `k`.
    
## Quick Self-Check While Dry-Running

Before trusting a dry run's final result list, compute the expected count first:

- Fixed number of elements, each with a yes/no choice, any size counts → expect `2^n`
- Arranging every element in some order → expect `n!`
- Picking exactly `k` out of `n`, order doesn't matter → expect `n! / (k! × (n-k)!)`

If your traced result list doesn't match that count, stop and check for a skipped branch or a duplicate — the same way a ==missing `pop_back()` or a missing "exclude" call== showed up as a wrong count in the earlier dry runs.