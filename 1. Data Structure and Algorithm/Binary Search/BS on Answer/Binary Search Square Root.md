## Problem
Find the integer square root of a non-negative number `x`. That means the largest integer `squareroot` such that `squareroot * squareroot <= x`.

## Core Idea
Instead of checking every number from 1 to x (slow), use binary search on the *answer* itself. The ==possible answers lie between 1 and x==, and this range has a special property: if a number `mid` satisfies `mid * mid <= x`, then every smaller number also satisfies it. This "==monotonic==" pattern is exactly what binary search needs.

## Logic Explanation

1. **Set the search range**: `low = 1` and `high = x`, since the answer must lie somewhere in this range.
2. **Track the best answer found so far** in `squareroot`, starting at 0 (this default matters — see Edge Case section below).
3. **Loop while `low <= high`**:
    - Calculate `mid` using `low + (high - low) / 2` instead of `(low + high) / 2`. This avoids integer overflow when `low` and `high` are both large.
    - If `mid * mid <= x`, then `mid` is a valid candidate. Save it in `squareroot`, and move `low` up to `mid + 1` to search for a possibly larger valid answer.
    - Otherwise, `mid` is too large, so move `high` down to `mid - 1` to search smaller values.
4. Once `low` crosses `high`, the loop ends, and `squareroot` holds the largest valid value found.

## Code with Comments (Corrected)

```cpp
class Solution {
public:
    int mySqrt(int x) {
        long low = 1;              // smallest possible answer
        long high = x;             // largest possible answer
        int squareroot = 0;        // best valid answer found so far (0 handles x=0 case)

        while (low <= high) {
            long long mid = low + (high - low) / 2;   // avoids overflow

            if (mid * mid <= x) {
                squareroot = mid;      // mid is valid, save it
                low = mid + 1;         // try to find a larger valid answer
            } else {
                high = mid - 1;        // mid is too large, search smaller values
            }
        }

        return squareroot;
    }
};
```

## Why the Data Types Matter

- `low` and `high` are declared as `long` (not `int`) because `x` can be as large as 2,147,483,647 (max int value), and during the search, values could briefly exceed the normal `int` range in intermediate calculations.
- `mid` is declared as `long long` because `mid * mid` could be a very large number, and multiplying two large `long` values needs extra space to avoid overflow.

## Edge Case: x = 0 (Bug Found and Fixed)

**The bug:** The original code initialized `squareroot = 1`. For `x = 0`, the search range is `low = 1`, `high = 0`. Since `low <= high` is false right away (`1 <= 0`), the loop body never runs, and the wrong initial value (`1`) gets returned instead of the correct answer (`0`).

**The fix:** Initialize `squareroot = 0` instead. This way, if the loop never runs, the correct default is still returned. It has no effect on any other input, since the loop always overwrites `squareroot` for positive `x`.

**Lesson for revision:** Whenever a ==variable is initialized before a loop, always check what the function returns if the loop body never executes even once== (empty range, zero-length input, etc.). This is a very common source of edge-case bugs.

## Dry Run Example (x = 8)

|low|high|mid|mid*mid|Comparison|Action|
|---|---|---|---|---|---|
|1|8|4|16|16 > 8|high = 3|
|1|3|2|4|4 <= 8|squareroot = 2, low = 3|
|3|3|3|9|9 > 8|high = 2|
|loop ends (low=3 > high=2)|||||return 2|

Result: mySqrt(8) = 2, which is correct since 2_2=4 <= 8 and 3_3=9 > 8.

## Dry Run Example (x = 0, edge case)

|low|high|Loop runs?|Return value|
|---|---|---|---|
|1|0|No (1 <= 0 is false)|squareroot = 0 (initial value)|

Result: mySqrt(0) = 0, correct after the fix.

## Complexity

- **Time Complexity**: O(log x) — binary search halves the range each time.
- **Space Complexity**: O(1) — only a few variables are used, no extra data structures.

## Key Takeaways for Revision

- This is a classic "binary search on answer" pattern, not binary search on a sorted array.
- The condition `mid * mid <= x` acts like the sorted property that binary search relies on.
- Always use `low + (high - low) / 2` instead of `(low + high) / 2` to prevent overflow.
- When squaring numbers that could be large, use a wider data type like `long long` for the calculation.
- Always test loop-based solutions against inputs that could make the loop skip entirely (x = 0, empty array, etc.) — the initial value of your tracking variable becomes the answer in those cases.