## The Habit

When an inner `while` loop moves an index, check that the index is still inside the array **in the inner loop condition too**. Do not depend on the outer loop check.

```cpp
while (index < n && nums[index] == value) {
    index++;
}
```

## Why the Outer Check Is Not Enough

- The outer loop checks `left < n` only **once per round**, at the start.
- The inner loop can move `left` many times in the same round.
- Nothing checks the outer condition between these moves.
- So `left` can become `n` while the inner loop is running. Then `nums[left]` reads `nums[n]`, which is outside the array. This is **undefined behavior** in C++ (it may crash, or return a garbage value, or seem to work).

## Rule: Put the Bounds Check First

```cpp
// Correct: bounds check comes first
while (index < n && nums[index] == value)

// Wrong: reads nums[index] before checking index
while (nums[index] == value && index < n)
```

`&&` is evaluated from left to right and stops at the first false part (short-circuit). If `index < n` is false, `nums[index]` is never read. So the order is important.

## Example from LeetCode 532 (K-diff Pairs in an Array)

Skipping duplicates after a match:

```cpp
// Skip all duplicates of the left value
while (left < n && nums[left] == leftValue) {
    left++;
}
// Skip all duplicates of the right value
while (right < n && nums[right] == rightValue) {
    right++;
}
```

## Dry Run

Input: `nums = [1, 1, 3, 4, 5]` (sorted), `n = 5`, the last match is `3` and `5`.

At that moment: `right = 4`, `rightValue = 5`.

|Step|right|right < n|nums[right]|nums[right] == 5|Action|
|---|---|---|---|---|---|
|1|4|true|5|true|right++ (right becomes 5)|
|2|5|false|not read|not checked|Loop stops|

- With the correct order, at step 2 the check `right < n` is false, so `nums[5]` is never read.
- Without the check, step 2 would read `nums[5]`, which is outside the array.

## Where This Habit Applies

- Skipping duplicates in sorted arrays (Two Sum, 3Sum, 4Sum, K-diff Pairs)                                    [[Two Sum - Sort and Two Pointers]]  [[K-diff Pairs in an Array]]
 - Two pointer loops that move several steps in one round
- Reading a number or a word from a string character by character
- Merging sorted arrays or linked lists
- Any loop that uses `index + 1` or `index - 1` (check `index + 1 < n` and `index - 1 >= 0`)

## Quick Checklist Before Submitting

- [ ] Does every inner loop that moves an index have its own bounds check?
- [ ] Is the bounds check written **before** the array access?
- [ ] Did I test with an array of size 1 and an array where all values are equal?
- [ ] Did I test the case where the pointer reaches the end of the array?