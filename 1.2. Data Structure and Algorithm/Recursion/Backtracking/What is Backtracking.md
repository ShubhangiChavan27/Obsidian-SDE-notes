
Backtracking is a method for solving problems by trying out choices one at a time, and going back (undoing the choice) whenever we find that a choice does not lead to a valid answer, or after we have explored everything that choice could lead to.

Think of it like walking through a maze:

- You walk forward and try a path.
- If it leads to a dead end, you walk back to the last point where you had a choice, and try a different path.
- You keep doing this until you have tried every possible path.

Backtracking is mainly used when a problem asks for **all possible ways** to do something (all ==subsets==, all ==combinations==, all ==permutations==, all ==valid arrangements==), rather than just one answer.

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

The "==undo==" step is the ==heart of backtracking.== Without it, the choices from one path would stay mixed into the next path we try, and we would get wrong answers.

---

## Logic Explanation (using Subsets as example)

Let's use the subsets problem (`nums = [1,2,3]`) to explain how backtracking thinks about a problem.

At each number, we have two choices: **include it** or **skip it**. So the whole process can be pictured as a ==tree==, where each level of the tree is one number, and each branch is one choice.

- At the top, the subset is empty.
- At number `1`: branch into "include 1" and "skip 1".
- At number `2`: from each of those, branch again into "include 2" and "skip 2".
- At number `3`: same thing happens again.
- Every leaf (bottom) of the tree is one complete subset.

Because there are 3 numbers, and each has 2 choices, we get `2^3 = 8` leaves, which matches the 8 subsets in the expected output.

The key steps in code are:

1. **Save the current state** as soon as we reach it — in the ==subsets problem, every point== in the tree (not just the leaves) is a ==valid subset==, so we save the current subset at every step, not only at the end.
2. **Loop through remaining choices** — for subsets, this means looping through the numbers that come after the current one, so we never revisit an earlier number and create the same subset twice.
3. **Add the choice, recurse, then remove the choice** — this =="add, recurse, remove==" pattern is what lets us reuse the same variable (`currentSubset`) across all branches, instead of creating a new copy every time.

---
Example : [[Subsets (Power Set)]]  [[Subsets II (With Duplicates)]]