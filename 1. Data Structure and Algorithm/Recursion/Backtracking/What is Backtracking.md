
Backtracking is a method for solving problems by ==trying out choices one at a time,== and going back (undoing the choice) whenever we find that a choice does not lead to a valid answer, or after we have explored everything that choice could lead to.

Think of it like walking through a maze:

- You walk forward and try a path.
- If it leads to a dead end, you walk back to the last point where you had a choice, and try a different path.
- You keep doing this until you have tried every possible path.

Backtracking is mainly used when a problem asks for ==**all possible ways** to do something== (all subsets, all combinations, all permutations, all valid arrangements), rather than just one answer.

---
## Core Idea

Every backtracking solution follows the same basic shape:

1. **Choose** — pick one option from the available choices.
2. **Explore** — move forward and repeat the process for the next decision, using this choice.
3. **Un-choose (backtrack)** — undo the choice, so we can try the next available option.

This is often written as a small template:

```
function backtrack(state):
    if state is a complete/valid answer:
        save the answer
        return

    for each choice available at this point:
        make the choice           // choose
        backtrack(new state)      // explore
        undo the choice           // un-choose (backtrack)
```

The "undo" step is the heart of backtracking. Without it, the choices from one path would stay mixed into the next path we try, and we would get wrong answers.

---

## Logic Explanation (using Subsets as example)

Let's use the subsets problem (`nums = [1,2,3]`) to explain how backtracking thinks about a problem.

At each number, we have two choices: ==**include it** or **skip it**.== So the whole process can be pictured as a tree, where each level of the tree is one number, and each branch is one choice.

- At the top, the subset is empty.
- At number `1`: branch into "include 1" and "skip 1".
- At number `2`: from each of those, branch again into "include 2" and "skip 2".
- At number `3`: same thing happens again.
- Every leaf (bottom) of the tree is one complete subset.

Because there are 3 numbers, and each has 2 choices, we get `2^3 = 8` leaves, which matches the 8 subsets in the expected output.

The key steps in code are:

1. **Save the current state** as soon as we reach it — in the subsets problem, every point in the tree (not just the leaves) is a valid subset, so we save the current subset at every step, not only at the end.
2. **Loop through remaining choices** — for subsets, this means looping through the numbers that come after the current one, so we never revisit an earlier number and create the same subset twice.
3. **Add the choice, recurse, then remove the choice** — this "add, recurse, remove" pattern is what lets us reuse the same variable (`currentSubset`) across all branches, instead of creating a new copy every time.

---
## Dry Run

Let's dry run `nums = [1,2,3]` step by step.

We call `backtrack(0, [])`, meaning: start at index 0, with an empty current subset.

```
backtrack(0, [])
  -> save []
  i=0: add 1 -> [1]
    backtrack(1, [1])
      -> save [1]
      i=1: add 2 -> [1,2]
        backtrack(2, [1,2])
          -> save [1,2]
          i=2: add 3 -> [1,2,3]
            backtrack(3, [1,2,3])
              -> save [1,2,3]
              (no more numbers, loop does not run)
          remove 3 -> back to [1,2]
      remove 2 -> back to [1]
      i=2: add 3 -> [1,3]
        backtrack(3, [1,3])
          -> save [1,3]
      remove 3 -> back to [1]
  remove 1 -> back to []
  i=1: add 2 -> [2]
    backtrack(2, [2])
      -> save [2]
      i=2: add 3 -> [2,3]
        backtrack(3, [2,3])
          -> save [2,3]
      remove 3 -> back to [2]
  remove 2 -> back to []
  i=2: add 3 -> [3]
    backtrack(3, [3])
      -> save [3]
  remove 3 -> back to []
```

Subsets saved, in this order:

`[] , [1] , [1,2] , [1,2,3] , [1,3] , [2] , [2,3] , [3]`

That is all 8 subsets, with no duplicates, and each one was built and then undone before the next one started.

---

## Code — C++

```cpp
class Solution {
  public:
    vector<int> subsetSums(vector<int>& arr) {
        vector<int> result;          // stores the sum of every possible subset
        findSums(0, 0, arr, result); // start at index 0, with running sum 0
        return result;
    }
  private:
    void findSums(int index, int currentSum, vector<int>& arr, vector<int>& result) {
        // Base case: we have made a decision (include/exclude) for every number
        // currentSum now represents one complete subset's total. Save it.
        if (index == arr.size()) {
            result.push_back(currentSum);
            return;
        }
        // Choice 1: include arr[index] in the sum
        findSums(index + 1, currentSum + arr[index], arr, result);
        // Choice 2: exclude arr[index] from the sum
        findSums(index + 1, currentSum, arr, result);
    }
};
```

---

## Teacher's Version (Same Logic, Different Variable Names)

This is the same include/exclude idea, just written by your teacher with different variable names. It uses ==`l` (current index) and `r` (last valid index)==, instead of a single `index` and `arr.size()`.

```cpp
void Subset(vector<int>& Arr, int l, int r, int sum, vector<int>& ans) {
    // Base case: l has gone past r, meaning we have made
    // a decision (include/exclude) for every number.
    // sum now represents one complete subset's total. Save it.
    if (l > r) {
        ans.push_back(sum);   // could also print(sum) instead of storing it
        return;
    }

    // Including Arr[l] in the sum
    Subset(Arr, l + 1, r, sum + Arr[l], ans);

    // Excluding Arr[l] from the sum
    Subset(Arr, l + 1, r, sum, ans);
}
```

**How it lines up with the earlier code:**

|Teacher's version|Earlier version|Meaning|
|---|---|---|
|`l`|`index`|current position being decided|
|`r`|`arr.size() - 1`|last valid position in the array|
|`l > r`|`index == arr.size()`|base case: no numbers left to decide|
|`sum`|`currentSum`|running total built so far|
|`ans.push_back(sum)`|`result.push_back(currentSum)`|saving one complete subset sum|

Both versions do exactly the same thing — they are just two ways of writing the stopping condition (`l > r` vs `index == arr.size()`).

---

## Why "index" Matters

The `index` parameter tells us which number we are currently deciding on. Since we always move forward (`index + 1`) and never go back to an earlier number, each number is considered exactly once per path — once as "included" and once as "excluded". This is what stops us from generating the same subset sum through the same combination twice.

---

## Complexity

||Value|
|---|---|
|Time|O(n · 2^n) — there are 2^n subsets, and copying each one into the result takes up to O(n) time|
|Space|O(n) for recursion depth and the current subset, not counting the space needed to store the output|

---

## When to Use Backtracking

Backtracking is a good fit when a problem asks for:

- All subsets, combinations, or permutations of something.
- All valid arrangements that satisfy some rule (like N-Queens, Sudoku, or word search).
- A path or sequence of decisions where some paths might need to be abandoned partway through (this is where "pruning" comes in — skipping a choice early if we can already tell it will not lead to a valid answer, which saves time).

