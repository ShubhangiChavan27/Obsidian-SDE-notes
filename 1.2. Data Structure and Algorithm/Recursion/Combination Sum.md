### The problem in simple words

You get a list of numbers (called `candidates`) and a `target` number. You need to find all the different groups of numbers from the list that add up exactly to the target. You are allowed to use the same number more than once.

Example: `candidates = [2, 3, 6, 7]`, `target = 7` Answer: `[2, 2, 3]` and `[7]`

### Why recursion is used here

At each step, you have a choice: "Do I add this number to my current group, or do I move to the next number?"

This is a decision tree. Recursion is a natural fit because you try one path, go as deep as needed, and then come back and try another path. This "==trying, then coming back==" pattern has a name: **backtracking**.

### Understanding the two functions in the image

There are two functions here, not one.

**Function 1 (the main function)** This is the function that starts everything. It creates:

- `ans` - an empty list, to store all the final valid groups
- `currentCombination` - an empty list, used to build one group step by step

Then it calls the helper function once, and finally returns `ans`.

**Function 2 (the helper function)** This is where the real logic lives. It takes five things:

- `candidates` - the original list of numbers
- `ans` - the list where we save correct answers
- `currentCombination` - the group we are currently building
- `remain` - how much target amount is still left to reach
- `start` - the index we should start looking from in `candidates`
### Full code with comments

```cpp
class Solution {
public:
    vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
        vector<vector<int>> ans;   // stores all valid groups we find
        vector<int> currentCombination;          // the group we are currently building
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

        // Case 3: try each number starting from "start" onward
        for (int i = start; i < candidates.size(); i++) {
            currentCombination.push_back(candidates[i]);              // choose the number
            helper(candidates, ans, currentCombination,
                   remain - candidates[i], i);           // explore with it (i, not i+1, allows reuse)
            currentCombination.pop_back();                             // undo the choice before trying the next number
        }
    }
};
```

Or instead of for loop call the function again
![[Combination Sum.png]]


### Step by step logic of the helper function

**Step 1: Check if we went too far**

```
if remain < 0:
    return
```

If `remain` becomes less than 0, it means we added numbers that together are more than the target. This path is wrong, so we stop and go back (this is the "backtrack" part).

**Step 2: Check if we found an answer**

```
if remain == 0:
    ans.add(currentCombination)
    return
```

If `remain` becomes exactly 0, it means the numbers in `currentCombination` add up perfectly to the target. So we save a copy of `currentCombination` into `ans`. Then we return, because there is nothing more to add.

**Step 3: Try every possible next number**

```
for i = start; i < candidates.size(); i++:
    currentCombination.add(candidates[i])
    helper(candidates, ans, currentCombination, remain - candidates[i], i)
    currentCombination.pop_back()
```

This is the important part. Let's go through it slowly:

1. `currentCombination.add(candidates[i])` - we pick a number and add it to our current group.
2. `helper(..., remain - candidates[i], i)` - we call the helper function again, but now:
    - `remain` is reduced by the number we just picked
    - `start` is still `i` (not `i + 1`), because we are allowed to reuse the same number again
3. `currentCombination.pop_back()` - after that recursive call finishes completely (meaning it explored every possibility from that choice), we remove the number we added.

### Why does `currentCombination.pop_back()` matter so much?

This is usually the confusing part, so here is the key idea:

`currentCombination` is **one single list** that is shared across all the recursive calls. It is not a new copy each time.

So when we go "deep" into recursion by adding a number, we must "undo" that step (remove the number) once we come back out - otherwise `currentCombination` would keep growing wrong and mix up numbers from paths that did not actually lead anywhere together.

Think of it like walking through a maze and marking your path with chalk. When a path leads to a dead end, you erase your chalk mark before trying a different direction. `pop_back()` is that eraser.

### Why does `start` stay the same instead of moving to `i + 1`?

Because the same number can be picked again and again (the problem allows reusing numbers). If we moved to `i + 1`, we would only be allowed to use each number once, which is a different problem (Combination Sum II).

### A small trace to see it in action

`candidates = [2, 3]`, `target = 5`

```
helper(currentCombination=[], remain=5, start=0)
  i=0: pick 2 -> currentCombination=[2]
    helper(currentCombination=[2], remain=3, start=0)
      i=0: pick 2 -> currentCombination=[2,2]
        helper(currentCombination=[2,2], remain=1, start=0)
          i=0: pick 2 -> currentCombination=[2,2,2]
            helper(remain=-1) -> remain < 0, return
          currentCombination.pop_back() -> back to [2,2]
          i=1: pick 3 -> currentCombination=[2,2,3]
            helper(remain=-2) -> remain < 0, return
          currentCombination.pop_back() -> back to [2,2]
        (loop ends, this call returns)
      currentCombination.pop_back() -> back to [2]
      i=1: pick 3 -> currentCombination=[2,3]
        helper(currentCombination=[2,3], remain=0, start=1)
          remain == 0 -> ans.add([2,3])  FOUND!
      currentCombination.pop_back() -> back to [2]
    (loop ends, this call returns)
  currentCombination.pop_back() -> back to []
  i=1: pick 3 -> currentCombination=[3]
    helper(currentCombination=[3], remain=2, start=1)
      i=1: pick 3 -> currentCombination=[3,3]
        helper(remain=-1) -> remain < 0, return
      currentCombination.pop_back() -> back to [3]
    (loop ends, this call returns)
  currentCombination.pop_back() -> back to []

Final ans = [[2,3]]
```

### Key things to remember

- `remain < 0` means stop, this path failed
- `remain == 0` means success, save the group
- `start` stays the same in the recursive call because numbers can repeat
- `pop_back()` after the recursive call is what makes `currentCombination` usable again for the next choice, without it your groups would be wrong

If any single part above is still unclear (for example, the trace or why `currentCombination` is shared), tell me which part and I will go deeper into just that.