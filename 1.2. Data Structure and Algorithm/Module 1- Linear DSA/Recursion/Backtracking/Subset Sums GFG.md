Given an array **`arr`** of integers, return the sums of all subsets in the list.  Return the sums in any order.

Input:                              arr[] = [2, 3]
Output:                            [0, 2, 3, 5]

**Explanation:** When no elements are taken then Sum = 0. When only 2 is taken then Sum = 2. When only 3 is taken then Sum = 3. When elements 2 and 3 are taken then Sum = 2+3 = 5.

For `arr = [1, 2, 1]`, each level of the tree decides one element: level 1 decides `arr[0]=1`, level 2 decides `arr[1]=2`, level 3 decides `arr[2]=1`. At every box, going left means "include this element in the sum," going right means "exclude it."

Following all 8 paths from root to leaf gives the sums: `4, 3, 2, 1, 3, 2, 1, 0` — which is exactly the output `[0, 1, 1, 2, 2, 3, 3, 4]`, just in a different order (the teal boxes are the 8 leaves, one for each possible subset).

Notice the value `1` and `2` each appear twice among the leaves — that happens because the array has a repeated value (`1` at both index 0 and index 2), so two different subsets can land on the same total.
![[subset_sums_recursion_tree.png]]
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

| Earlier version                | Meaning                              |
| ------------------------------ | ------------------------------------ |
| `index`                        | current position being decided       |
| `arr.size() - 1`               | last valid position in the array     |
| `index == arr.size()`          | base case: no numbers left to decide |
| `currentSum`                   | running total built so far           |
| `result.push_back(currentSum)` | saving one complete subset sum       |

---

## Why "index" Matters

The `index` parameter tells us which number we are currently deciding on. Since we always move forward (`index + 1`) and never go back to an earlier number, each number is considered exactly once per path — once as "included" and once as "excluded". This is what stops us from generating the same subset sum through the same combination twice.

---
## Subset Sums: Why There Is No Undo Step

### Short Answer

We do not need `pop_back` because `currentSum` is passed **by value**. Each function call gets its own copy of the number. When a call ends, its copy disappears, and the caller's `currentSum` is not changed.

### Logic Explanation

Compare the two problems:
||Subsets|Subset Sum|
|---|---|---|
|Changing data|`vector<int>& currentSubset`|`int currentSum`|
|How it is passed|By reference (one shared copy)|By value (a new copy for every call)|
|Does a call change the caller's data?|Yes|No|
|Undo step needed?|Yes, `pop_back()`|No|

- In Subsets, all calls share one vector. If we add a number and do not remove it, the next branch will still see it. So we must undo the change.
- In Subset Sum, `currentSum + arr[index]` creates a new value for the next call only. The current call still has the old `currentSum` for the second choice.
  
  ### If We Used a Reference

If the parameter was `int& currentSum`, all calls would share one number, and we would need an undo step:

cpp

```cpp
currentSum += arr[index];                       // choose
findSums(index + 1, currentSum, arr, result);   // explore
currentSum -= arr[index];                       // undo the choice
findSums(index + 1, currentSum, arr, result);   // exclude
```

## Complexity

||Value|
|---|---|
|Time|O(n · 2^n) — there are 2^n subsets, and copying each one into the result takes up to O(n) time|
|Space|O(n) for recursion depth and the current subset, not counting the space needed to store the output|
 
 Dry Run — findSums for arr = [2, 7, 9, -1]
## The One Rule That Matters Most

> Every call has two children — include and exclude. A call is not done until BOTH children have returned. Never let a `return` skip past a call's own second branch.

> **"We go back to where we called it from"**

This is the exact step that gets missed most often when dry-running recursion by hand: after the include branch finishes and returns, the exclude branch still has to run before the call is truly done.

## Code Being Traced

```cpp
void findSums(int index, int currentSum, vector<int>& arr, vector<int>& result) {
    if (index == arr.size()) {
        result.push_back(currentSum);
        return;
    }
    findSums(index + 1, currentSum + arr[index], arr, result);   // include
    findSums(index + 1, currentSum, arr, result);                // exclude
}
```

## Expected Count

Array has 4 numbers, so:

- Total results = `2^4 = 16`
- Total function calls = `2^5 - 1 = 31`

This table logs each call's **two actions** (its include call, and its exclude call) as **separate rows**. So an internal call appears as two rows — once when it makes its include call, and again later when it resumes to make its exclude call. That is why the table below has more than 31 rows even though there are only 31 actual calls.

## Full Call Table (just for understanding)

| Function call | i=        | sum=       | fs(i+1,sum+a[i]) | fs(i+1,sum)      | result      | return  |
| ------------- | --------- | ---------- | ---------------- | ---------------- | ----------- | ------- |
| 1 (main)      | 0         | 0          | fs(1,2)          |                  |             |         |
| 2             | 1         | 2          | fs(2,9)          |                  |             |         |
| 3             | 2         | 9          | fs(3,18)         |                  |             |         |
| 4             | 3         | 18         | fs(4,17)         |                  |             |         |
| 5             | 4         | 17         |                  |                  | [17]        | call 4  |
| ==**6**==     | ==**3**== | ==**18**== |                  | ==**fs(4,18)**== |             |         |
| 7             | 4         | 18         |                  |                  | [17,18]     | call 3  |
| ==8==         | ==**2**== | ==**9**==  |                  | ==fs(3,9)==      |             |         |
| 9             | 3         | 9          | fs(4,8)          |                  |             |         |
| 10            | 4         | 8          |                  |                  | [17,18,8]   | call 9  |
| 11            | **3**     | **9**      |                  | fs(4,9)          |             |         |
| 12            | 4         | 9          |                  |                  | [17,18,8,9] | call 2  |
| 13            | **1**     | **2**      |                  | fs(2,2)          |             |         |
| 14            | 2         | 2          | fs(3,11)         |                  |             |         |
| 15            | 3         | 11         | fs(4,10)         |                  |             |         |
| 16            | 4         | 10         |                  |                  | [...,10]    | call 15 |
| 17            | 3         | 11         |                  | fs(4,11)         |             |         |
| 18            | 4         | 11         |                  |                  | [...,11]    | call 14 |
| 19            | 2         | 2          |                  | fs(3,2)          |             |         |
| 20            | 3         | 2          | fs(4,1)          |                  |             |         |
| 21            | 4         | 1          |                  |                  | [...,1]     | call 20 |
| 22            | 3         | 2          |                  | fs(4,2)          |             |         |
| 23            | 4         | 2          |                  |                  | [...,2]     | call 1  |
| ==24==        | ==0==     | ==0==      |                  | ==fs(1,0)==      |             |         |
| 25            | 1         | 0          | fs(2,7)          |                  |             |         |
| 26            | 2         | 7          | fs(3,16)         |                  |             |         |
| 27            | 3         | 16         | fs(4,15)         |                  |             |         |
| 28            | 4         | 15         |                  |                  | [...,15]    | call 27 |
| 29            | 3         | 16         |                  | fs(4,16)         |             |         |
| 30            | 4         | 16         |                  |                  | [...,16]    | call 26 |
| 31            | 2         | 7          |                  | fs(3,7)          |             |         |
| 32            | 3         | 7          | fs(4,6)          |                  |             |         |
| 33            | 4         | 6          |                  |                  | [...,6]     | call 32 |
| 34            | 3         | 7          |                  | fs(4,7)          |             |         |
| 35            | 4         | 7          |                  |                  | [...,7]     | call 25 |
| 36            | 1         | 0          |                  | fs(2,0)          |             |         |
| 37            | 2         | 0          | fs(3,9)          |                  |             |         |
| 38            | 3         | 9          | fs(4,8)          |                  |             |         |
| 39            | 4         | 8          |                  |                  | [...,8]     | call 38 |
| 40            | 3         | 9          |                  | fs(4,9)          |             |         |
| 41            | 4         | 9          |                  |                  | [...,9]     | call 37 |
| 42            | 2         | 0          |                  | fs(3,0)          |             |         |
| 43            | 3         | 0          | fs(4,-1)         |                  |             |         |
| 44            | 4         | -1         |                  |                  | [...,-1]    | call 43 |
| 45            | 3         | 0          |                  | fs(4,0)          |             |         |
| 46            | 4         | 0          |                  |                  | [...,0]     | call 24 |

**Note on row 24:** this row is **call 1 resuming** to make its exclude call - so it stays at `i=0, sum=0` (the same state as row 1), and only the target of the call, `fs(1,0)`, has moved to `i=1`. The new call that `fs(1,0)` points to is what starts at row 25.

## Full Call Table

| Call #   | i=  | sum= | Include → calls | Exclude → calls | Result saved | Returns to |
| -------- | --- | ---- | --------------- | --------------- | ------------ | ---------- |
| 1 (main) | 0   | 0    | call 2          | call 17         | —            | — (root)   |
| 2        | 1   | 2    | call 3          | call 10         | —            | call 1     |
| 3        | 2   | 9    | call 4          | call 7          | —            | call 2     |
| 4        | 3   | 18   | call 5          | call 6          | —            | call 3     |
| 5        | 4   | 17   | —               | —               | 17           | call 4     |
| 6        | 4   | 18   | —               | —               | 18           | call 4     |
| 7        | 3   | 9    | call 8          | call 9          | —            | call 3     |
| 8        | 4   | 8    | —               | —               | 8            | call 7     |
| 9        | 4   | 9    | —               | —               | 9            | call 7     |
| 10       | 2   | 2    | call 11         | call 14         | —            | call 2     |
| 11       | 3   | 11   | call 12         | call 13         | —            | call 10    |
| 12       | 4   | 10   | —               | —               | 10           | call 11    |
| 13       | 4   | 11   | —               | —               | 11           | call 11    |
| 14       | 3   | 2    | call 15         | call 16         | —            | call 10    |
| 15       | 4   | 1    | —               | —               | 1            | call 14    |
| 16       | 4   | 2    | —               | —               | 2            | call 14    |
| 17       | 1   | 0    | call 18         | call 25         | —            | call 1     |
| 18       | 2   | 7    | call 19         | call 22         | —            | call 17    |
| 19       | 3   | 16   | call 20         | call 21         | —            | call 18    |
| 20       | 4   | 15   | —               | —               | 15           | call 19    |
| 21       | 4   | 16   | —               | —               | 16           | call 19    |
| 22       | 3   | 7    | call 23         | call 24         | —            | call 18    |
| 23       | 4   | 6    | —               | —               | 6            | call 22    |
| 24       | 4   | 7    | —               | —               | 7            | call 22    |
| 25       | 2   | 0    | call 26         | call 29         | —            | call 17    |
| 26       | 3   | 9    | call 27         | call 28         | —            | call 25    |
| 27       | 4   | 8    | —               | —               | 8            | call 26    |
| 28       | 4   | 9    | —               | —               | 9            | call 26    |
| 29       | 3   | 0    | call 30         | call 31         | —            | call 25    |
| 30       | 4   | -1   | —               | —               | -1           | call 29    |
| 31       | 4   | 0    | —               | —               | 0            | call 29    |

## How Each Step Was Reasoned (Step-by-Step Logic)

This is the same explanation logic used for the earlier tree diagram of `[1, 2, 1]`, now laid out as a call table:

1. **Call 1** starts at `index=0, sum=0`. Since `0 ≠ 3` (array size), it is not a leaf. It first runs its **include** branch, which means: "add `arr[0]=1` to the sum, move to `index=1`." That becomes **Call 2**, with `sum = 0+1 = 1`.
2. **Call 2** is at `index=1, sum=1`. Again not a leaf. Its include branch adds `arr[1]=2`, giving **Call 3** at `sum = 1+2 = 3`.
3. **Call 3** is at `index=2, sum=3`. Its include branch adds `arr[2]=1`, giving **Call 4** at `index=3, sum=4`. Since `index=3` now equals the array size, this is a **leaf** — save `4` and return to Call 3.
4. Back in **Call 3**, the include branch (Call 4) has finished, so it now must run its **exclude** branch: skip `arr[2]`, stay at `sum=3`, move to `index=3`. That is **Call 5** — a leaf, saving `3`. Call 3 has now finished both branches, so it returns to Call 2.
5. Back in **Call 2**, the include branch (Call 3, and everything under it) is done. Now Call 2 must run its own **exclude** branch: skip `arr[1]=2`, stay at `sum=1`, move to `index=2`. That is **Call 6**.
6. **Call 6** repeats the same pattern one level down: include `arr[2]=1` → **Call 7** (leaf, saves `2`), then exclude `arr[2]` → **Call 8** (leaf, saves `1`). Call 6 then returns to Call 2, and Call 2 — having now finished both its own branches — returns to Call 1.
7. Back in **Call 1**, the entire include branch (everything under Call 2) is done. Call 1 now must run its own **exclude** branch: skip `arr[0]=1`, stay at `sum=0`, move to `index=1`. That is **Call 9**.
8. **Call 9** mirrors Call 2's whole pattern, but starting from `sum=0` instead of `sum=1`, because `arr[0]` was excluded this time. It branches into Call 10 (include `arr[1]=2`) and Call 13 (exclude `arr[1]`), and each of those branches again into two leaves — exactly like Calls 2, 3, and 6 did above.
9. Once Call 9 finishes both of its branches, it returns to Call 1 — and since Call 1 has now finished both of its branches too, the whole recursion is complete.

**The pattern to notice:** the right half of the table (Calls 9–15) has exactly the same shape as the left half (Calls 2–8) — the only difference is that `sum` starts from `0` instead of `1`, because the very first decision (include or exclude `arr[0]`) was different.

## Final Result

Values, in the order they were saved:

`[17, 18, 8, 9, 10, 11, 1, 2, 15, 16, 6, 7, 8, 9, -1, 0]`

That is 16 values, matching `2^4`. Note `8` and `9` each appear twice — different combinations of `2, 7, 9, -1` can add up to the same total, ==so repeated values in the result are expected==, not an error.

## How to Revise This Table

Every internal call has exactly two rows: the row where it makes its ==include call==, and a later row where it resumes to make its ==exclude call== (same `i` and `sum` both times). Follow the include column down until you hit a leaf (a row with a saved result), then find that call's resume row and follow its exclude column — do not skip further back up until that resume row has also been followed.

If you get stuck on your own dry run, check which row in this table your work stops matching — that row is where the missed branch is.