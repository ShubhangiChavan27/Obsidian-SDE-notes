[[Recursive- Permutation]]
## The Problem

```cpp
if(currentPermutation.size()==nums.size()){
    output.push_back(currentPermutation);
    // missing: return;
}

for(int i=0;i<nums.size();i++){
    currentPermutation.push_back(nums[i]);
    usedFlag[i]=true;
    findPermutation(nums,output,currentPermutation,usedFlag);
    currentPermutation.pop_back();
    usedFlag[i]=false;
}
```

When `currentPermutation` reaches its full size, the code correctly saves the result into `output` - but then execution **falls through** to the `for` loop right below, instead of stopping there. The function keeps trying to push more elements onto an already-full `currentPermutation`, recursing deeper and deeper with no way to stop.

---
## Result: Infinite Recursion → Stack Overflow

Each recursive call keeps calling itself again, since nothing ever tells the function "stop here." This exhausts the call stack and crashes with an error such as:

```
AddressSanitizer: stack-overflow
```

A crash trace from this kind of bug typically shows the **same line number repeated hundreds of times** - this is the same recursive call being hit again and again, confirming the function never actually returns.

---
## The Fix

```cpp
if(currentPermutation.size()==nums.size()){
    output.push_back(currentPermutation);
    return;   // stops further recursion once a full permutation is found
}
```

A single `return;` after the base-case work is what tells the function =="this path is complete, stop exploring further"== — without it, the base case behaves like it never fires at all, because control keeps moving forward regardless.

---

## The Habit to Build

**Whenever a base case saves a result (pushes to output, updates a counter, prints an answer, etc.), check immediately: does control need to stop here, or is it allowed to continue?**

In recursive/backtracking code, a ==base case is almost always meant to **stop** that branch of recursion==. If the base case's job is only to record something and then stop, it needs an explicit `return` right after doing that work. Forgetting it is easy to miss during a quick read, because the code "looks complete" — the correct answer does get pushed to `output` before the crash, so the mistake isn't visible in the logic itself, only in the control flow after it.

**A quick self-check before finishing any recursive function:** trace what happens on the line immediately after the base case's closing brace. If there's more code below it that shouldn't run once the base case has been hit, a ==`return` (or an `else` around the rest of the function) is required.==

---

## Related Reminder

This is different from a **logic** bug (like a wrong duplicate-skip condition) — this is a ==**control-flow**== bug. The recursion doesn't produce a wrong answer; it produces no terminating condition at all, so the program never gets the chance to reach a wrong or right answer — it crashes instead.