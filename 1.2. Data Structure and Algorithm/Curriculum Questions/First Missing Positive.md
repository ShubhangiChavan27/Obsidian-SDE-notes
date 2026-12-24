## Problem Statement

Given an unsorted array `nums`, return the **smallest positive integer** that is not in it. Time must be `O(n)` and extra space `O(1)`.

## Input

- `nums`: integer array, length `n` from 1 to 10⁵
- Values can be negative, zero, or huge (up to about ±2³¹)

## Output

- One integer: the smallest missing positive number.

```
nums = [1,2,0]        → 3
nums = [3,4,-1,1]     → 2
nums = [7,8,9,11,12]  → 1
```

## Pattern

- **Cyclic sort / index as hash** (use the array itself as a hash table)
- Memory line: _"Put number x at index x-1. The first index that is wrong tells the answer."_

## Logic (one line)

> The answer is always in the range `1` to `n+1`. Place each number `x` (where `1 <= x <= n`) at index `x - 1`. Then scan for the first spot where `nums[idx] != idx + 1`.

## Data Structure

- The input array `nums` itself (modified in place)
- No extra array, no set, so O(1) space
- `swap` is the only tool needed

## Hints to Solve

1. With `n` numbers, the answer can't be bigger than `n + 1`. (If the array holds exactly `1..n`, the answer is `n+1`.)
2. So negatives, zeros, and numbers greater than `n` are **useless**. Ignore them.
3. A hash set would work but costs O(n) space. Can the array act as the set?
4. Number `x` has a "home": index `x - 1`.
5. After everyone is home, the first index with the wrong number is the answer.

## Approach on Paper

1. Walk through the array with `left`.
2. If `nums[left]` is in `[1, n]` **and** is not already at its home, swap it to its home (`nums[left] - 1`).
3. Keep swapping at the same `left` until the number there is useless or already home.
4. After this, scan from the start. The first `left` where `nums[left] != left + 1` gives the answer `left + 1`.
5. If all are correct, the answer is `n + 1`.

```
nums = [3,4,-1,1]   n = 4

left=0: 3 goes to index 2  → [-1,4,3,1]
left=0: -1 is useless, move on
left=1: 4 goes to index 3  → [-1,1,3,4]
left=1: 1 goes to index 0  → [1,-1,3,4]
left=1: -1 useless, move on
left=2: 3 home. left=3: 4 home.

Final: [1,-1,3,4]
Index 1 holds -1, not 2  → answer 2
```

## Logic (step by step)

- **Range of answer:** `1` to `n + 1`
- **Home of x:** index `x - 1`
- **Place loop:** `while (1 <= nums[left] <= n && nums[nums[left]-1] != nums[left])` swap `nums[left]` with `nums[nums[left]-1]`
- **Check loop:** first `left` with `nums[left] != left + 1` returns `left + 1`
- **Fallback:** return `n + 1`

> **Why check `nums[nums[left]-1] != nums[left]`?** It stops duplicates from swapping forever. If the home already holds the same value, there is nothing to do.

## Memorisation Steps

Remember **"R-H-S-C"**: _Range, Home, Swap, Check._

1. **R**ange: only care about `1..n`
2. **H**ome: value `x` lives at index `x - 1`
3. **S**wap: keep swapping until the current spot is useless or correct
4. **C**heck: first index where `nums[idx] != idx + 1` is the answer, else `n + 1`

## Common Mistakes

- Swapping with `if` instead of `while`. The swapped-in number may also need placing.
- Skipping the duplicate check, which causes an **infinite loop** (e.g. `[1,1]`).
- Using `nums[left] - 1` as an index before checking the range. This gives an out-of-bounds crash.
- Mixing up home: it is `x - 1`, not `x`.
- Returning `n` instead of `n + 1` when all numbers are in place.
- Writing the swap as `swap(nums[left], nums[nums[left]-1])`. The second argument changes after the first is assigned in a hand-written swap. Use `swap()` carefully, or store the target index in a variable first.
- Sorting the array. That is O(n log n), too slow for the requirement.

## Code (C++), Optimised: Cyclic Sort, O(n) time, O(1) space

```cpp
class Solution {
public:
    int firstMissingPositive(vector<int>& nums) {
        int n = nums.size();

        // Step 1: send each number to its home
        for (int left = 0; left < n; left++) {
            while (nums[left] >= 1 && nums[left] <= n &&
                   nums[nums[left] - 1] != nums[left]) {
                int home = nums[left] - 1;        // store first, then swap
                swap(nums[left], nums[home]);
            }
        }

        // Step 2: first wrong spot is the answer
        for (int left = 0; left < n; left++) {
            if (nums[left] != left + 1) return left + 1;
        }
        return n + 1;
    }
};
```

## Code (C++), Simpler: Hash Set (not O(1) space)

```cpp
class Solution {
public:
    int firstMissingPositive(vector<int>& nums) {
        unordered_set<int> seen(nums.begin(), nums.end());
        int n = nums.size();
        for (int value = 1; value <= n; value++) {
            if (!seen.count(value)) return value;
        }
        return n + 1;
    }
};
```

Easy to write and correct, but it uses O(n) extra space, so it breaks the rule. Good as a first answer in an interview, then improve it.

**Another simple one:** sort the array, then walk and look for the gap. It is O(n log n) time, also too slow for the rule.

## Complexity

`n = nums.length`

|Version|Time|Space|
|---|---|---|
|Cyclic sort|O(n)|O(1)|
|Hash set|O(n)|O(n)|

**Why is cyclic sort O(n) even with a `while` inside a `for`?** Each swap puts one number at its final home, and a number at its home never moves again. So there are at most `n` swaps in total.

## Dry Run

`nums = [3,4,-1,1]`, `n = 4`

**Step 1: place numbers**

|left|nums[left]|home|action|array after|
|---|---|---|---|---|
|0|3|2|`nums[2] = -1 != 3`, swap|[-1,4,3,1]|
|0|-1||out of range, stop|[-1,4,3,1]|
|1|4|3|`nums[3] = 1 != 4`, swap|[-1,1,3,4]|
|1|1|0|`nums[0] = -1 != 1`, swap|[1,-1,3,4]|
|1|-1||out of range, stop|[1,-1,3,4]|
|2|3|2|already home, stop|[1,-1,3,4]|
|3|4|3|already home, stop|[1,-1,3,4]|

**Step 2: check**

|left|nums[left]|expected (left+1)|match?|
|---|---|---|---|
|0|1|1|yes|
|1|-1|2|**no** → return **2**|

**Answer:** `2` ✔

**Quick extra checks**

- `[1,2,0]` → after placing: `[1,2,0]`; index 2 holds 0, expected 3 → answer **3**
- `[7,8,9,11,12]` → all out of range, nothing moves; index 0 holds 7, expected 1 → answer **1**
- `[1,1]` → duplicate check stops the loop; index 1 holds 1, expected 2 → answer **2**

## Possible Interview Questions

1. **Why is the answer always between 1 and n+1?** `n` numbers can cover at most `1..n`. If they all do, the next is `n+1`. Otherwise a gap appears at or before `n`.
2. **Why ignore negatives, zeros, and values above n?** They can never be the answer, so they don't matter.
3. **How is this O(1) space if you change the array?** We use the input array itself as the hash table, with no extra structure. (Ask if modifying the input is allowed.)
4. **Why is it O(n) with a nested loop?** Each swap places one number permanently, so total swaps ≤ n.
5. **What if duplicates exist?** The check `nums[home] != nums[left]` stops infinite swapping.
6. **What if we must not modify the input?** Then O(1) space is not possible this way. Use a hash set (O(n) space).
7. **Other O(1) space method?** The sign-marking method: turn negatives and zeros into `n+1`, then mark index `|x|-1` negative for each `x` in range. The first positive index is the answer.
8. **How is this related to "Find All Duplicates" or "Missing Number"?** Same trick: use index as a hash with values mapped to `x - 1`.
9. **Why not sort?** Sorting is O(n log n). The problem needs O(n).