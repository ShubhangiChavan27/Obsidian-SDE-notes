![[Permutation approach I(ds).png]]

## Problem Statement

Given an array `nums` of **distinct** integers, return all possible permutations (every possible ordering of all the elements). Return the answer in any order.

**Example:**

```
Input:  nums = [1, 2, 3]
Output: [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]
```

## How This Is Different from Subsets  

Subsets asks "==which numbers do I include?==" - order doesn't matter, and each number is used at most once per subset, but not every number has to appear.  

Permutations asks "==in what order do I arrange **all** of the numbers?==" - every number must appear in every result, and the same set of numbers in a different order counts as a **different**, valid answer (`[1,2,3]` and `[2,1,3]` are both counted separately).
[[Recursion- Counting Growth in Backtracking]]

Because of this, the code shape changes in two ways:

1. The stopping condition is "the arrangement being built has used every number" (`currentPermutation.size() == nums.size()`), not "we've made a decision for every index."
2. Instead of moving a `start` index forward (which would block reusing an earlier number), we need a ==**`used[]`** marker for each number==, since any number can go into any position as long as it hasn't been placed yet in this particular arrangement.

## Logic Explanation

At every step, we try placing **each number that hasn't been used yet** into the next open position of the arrangement we're building:

1. Loop over every number in `nums`.
2. If that number is already marked `used`, skip it — it's already somewhere in the current arrangement.
3. Otherwise: **choose** it - add it to `currentPermutation` and mark it `used`.
4. **Explore** - recurse to fill the next position.
5. **Un-choose** - remove it from `currentPermutation` and mark it `unused` again, so the loop can try a different number in this position.
6. Base case: once `currentPermutation` holds as many numbers as `nums` has, every number has been placed - save a copy of `currentPermutation` into the result.

Approach 2: using Swap and re-swap 
![[Permutation approach II (Swap).png]]
## Code : C++ (cleaned up, with reasonable variable names)

```cpp
class Permutations {
public:
    vector<vector<int>> solve(vector<int>& nums) {
        vector<vector<int>> result;
        vector<int> currentPermutation;
        vector<bool> used(nums.size(), false);   // tracks which numbers are already placed

        findPermutation(nums, result, currentPermutation, used);
        return result;
    }

private:
    void findPermutation(vector<int>& nums, vector<vector<int>>& result, vector<int>& currentPermutation, vector<bool>& used) {
    // Base case: every number has been placed, so this is a complete permutation
        if (currentPermutation.size() == nums.size()) {
            result.push_back(currentPermutation);
            return;
        }

        for (int i = 0; i < nums.size(); i++) {
            if (used[i]) continue;   // this number is already somewhere in the current arrangement- so skip

            currentPermutation.push_back(nums[i]);   // choose
            used[i] = true;

            findPermutation(nums, result, currentPermutation, used);  // explore

            used[i] = false;                          // un-choose (backtrack)
            currentPermutation.pop_back();
        }
    }
};
```

### What Changed from the Original Code (and Why)

| Original                                                        | Cleaned up                                     | Why                                                                                                                                                                                                                                                                                                                       |
| --------------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `int freq[input.size()]={0};` then a loop setting it to 0 again | `vector<bool> used(nums.size(), false);`       | The array was being initialized twice (redundant). Also, `int freq[input.size()]` is a **variable-length array**, which is not standard C++ (it works on some compilers like GCC as an extension, but isn't portable) — `vector<bool>` is the safe, standard choice. `bool` is also clearer than `int` for a yes/no flag. |
| `void findPermutation(vector<int> input, ...)` (no `&`)         | `void findPermutation(vector<int>& nums, ...)` | `input`/`nums` is never modified — it's only read. Passing it by value silently copies the entire array on **every single recursive call**, which wastes time and memory for no benefit. See [[Recursion- Pass by Reference (vs Pass by Value)]].                                                                         |
| `freq` / `ds` / `input`                                         | `used` / `currentPermutation` / `nums`         | Names that describe what the variable actually represents make the code easier to read and revise later.                                                                                                                                                                                                                  |

The core logic in the original code was already correct — this is about efficiency and code habits, not a correctness bug.

## Dry Run

For `nums = [1, 2, 3]`:

```
findPermutation(currentPermutation=[], used=[F,F,F])
  i=0 (1): not used -> push 1, used=[T,F,F] -> currentPermutation=[1]
    findPermutation(currentPermutation=[1], used=[T,F,F])
      i=0: used, skip
      i=1 (2): not used -> push 2, used=[T,T,F] -> currentPermutation=[1,2]
        findPermutation(currentPermutation=[1,2], used=[T,T,F])
          i=0: used, skip
          i=1: used, skip
          i=2 (3): not used -> push 3, used=[T,T,T] -> currentPermutation=[1,2,3]
            findPermutation(currentPermutation=[1,2,3], used=[T,T,T])
              size == 3 -> SAVE [1,2,3]; return
          pop -> currentPermutation=[1,2], used=[T,T,F]
          loop ends (i=2 was last); return
      pop -> currentPermutation=[1], used=[T,F,F]
      i=2 (3): not used -> push 3, used=[T,F,T] -> currentPermutation=[1,3]
        findPermutation(currentPermutation=[1,3], used=[T,F,T])
          i=0: used, skip
          i=1 (2): not used -> push 2, used=[T,T,T] -> currentPermutation=[1,3,2]
            findPermutation(currentPermutation=[1,3,2], used=[T,T,T])
              size == 3 -> SAVE [1,3,2]; return
          pop -> currentPermutation=[1,3], used=[T,F,T]
          i=2: used, skip
          loop ends; return
      pop -> currentPermutation=[1], used=[T,F,F]
      loop ends (i=1,2 both tried); return
  pop -> currentPermutation=[], used=[F,F,F]

  i=1 (2): not used -> push 2, used=[F,T,F] -> currentPermutation=[2]
    (same pattern as above, but starting with 2)
    -> eventually SAVE [2,1,3]
    -> eventually SAVE [2,3,1]
  pop -> currentPermutation=[], used=[F,F,F]

  i=2 (3): not used -> push 3, used=[F,F,T] -> currentPermutation=[3]
    (same pattern again, starting with 3)
    -> eventually SAVE [3,1,2]
    -> eventually SAVE [3,2,1]
  pop -> currentPermutation=[], used=[F,F,F]

  loop ends (i=0,1,2 all tried); return
```

**Final result, in the order saved:**

`[[1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]]`

This is 6 permutations, matching `3! = 6`, and it lines up exactly with the example output.

## Why `n!` (Factorial), Not `2^n`

==Subsets uses `2^n`== because each number has exactly 2 choices (include or exclude), independent of the others. Permutations uses `n!` because the ==number of _available_ choices shrinks by one== at every level:  [[Recursion- Counting Growth in Backtracking]]

- Position 1: any of the `n` numbers can go first → `n` choices
- Position 2: any of the remaining numbers → `n - 1` choices
- Position 3: → `n - 2` choices
- … and so on down to 1 choice for the last position

Multiplying these together gives `n × (n-1) × (n-2) × ... × 1 = n!`.

## Complexity

||Value|
|---|---|
|Time|O(n · n!) - there are `n!` permutations, and copying each one into the result takes O(n)|
|Space|O(n) for the `used` array and recursion depth, plus O(n · n!) for the output|

This is a stack overflow caused by **infinite recursion** — there's a missing `return` statement, so the base case never actually stops the function.

## The Bug

```cpp
if(currentPermutation.size()==nums.size()){
    output.push_back(currentPermutation);
    // missing: return;
}
```

When `currentPermutation` reaches full size, the code correctly saves it into `output` — but then execution **falls through** to the `for` loop right below, instead of stopping. This means the function keeps trying to push _more_ elements onto an already-full `currentPermutation`, recursing deeper and deeper, forever. That unbounded recursion is exactly what exhausts the call stack and produces:

```
AddressSanitizer: stack-overflow
```

The repeated line `solution.cpp:11:13` in the crash trace, appearing hundreds of times, is the recursive call inside the `for` loop being hit again and again — confirming the function never returns and keeps calling itself.   [[Recursion- Always Return After the Base Case Is Handled]]

## The Fix

```cpp
if(currentPermutation.size()==nums.size()){
    output.push_back(currentPermutation);
    return;   // <-- stops further recursion once a full permutation is found
}
```

## Second, Separate Bug: No Duplicate Handling and No `usedFlag[i]` Check

Even after adding `return`, this code has another problem — it doesn't check `usedFlag[i]` at all before using `nums[i]`:

```cpp
for(int i=0;i<nums.size();i++){
    currentPermutation.push_back(nums[i]);   // no check for usedFlag[i]
    usedFlag[i]=true;
    findPermutation(nums,output,currentPermutation,usedFlag);
    currentPermutation.pop_back();
    usedFlag[i]=false;
}
```

Since there's no `if(usedFlag[i]) continue;` at the top of the loop, the ==same index can be picked more than once within a single permutation== — for example, index 0 could be used at every position, producing `[nums[0], nums[0], nums[0], ...]` instead of using each element exactly once. This is a **correctness bug**, separate from the stack overflow, and it means this code isn't solving the intended problem (standard permutations) at all yet, let alone the unique-permutations version.

## The Full Fix

```cpp
for(int i=0;i<nums.size();i++){
    if(usedFlag[i]) continue;      // skip an index already placed in this path

    currentPermutation.push_back(nums[i]);
    usedFlag[i]=true;
    findPermutation(nums,output,currentPermutation,usedFlag);
    currentPermutation.pop_back();
    usedFlag[i]=false;
}
```

## Summary

| Issue                               | Type            | Effect                                                                       |
| ----------------------------------- | --------------- | ---------------------------------------------------------------------------- |
| Missing `return` after base case    | Critical bug    | Infinite recursion → stack overflow crash                                    |
| Missing `if(usedFlag[i]) continue;` | Correctness bug | Same element reused multiple times in one permutation; wrong output entirely |
