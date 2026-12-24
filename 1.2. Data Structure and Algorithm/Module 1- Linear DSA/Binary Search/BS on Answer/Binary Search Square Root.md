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
        long low = 1;           // smallest possible answer
        long high = x;          // largest possible answer
        int squareroot = 0;  // best valid answer found so far (0 handles x=0 case)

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

# Square Root of a Number with Precision

## Problem

Given an integer `n` and a number `p`, find the square root of `n` correct up to `p` digits after the decimal point.

Example: `n = 10`, `p = 2` gives `3.16`

## Logic Explanation

The solution has two steps.

### Step 1: Find the integer part (binary search)

- The integer part is the largest whole number `x` such that `x * x <= n`.
- Search between `0` and `n`.
- If `mid * mid <= n`, then `mid` is a possible answer. Save it and look for a bigger one on the right side.
- Otherwise, look on the left side.

### Step 2: Find the decimal digits one by one

- Start with `step = 0.1`.
- Keep adding `step` to the result while `(result + step)^2 <= n`.
- Then make the step 10 times smaller (`0.01`, `0.001`, ...) and repeat.
- Do this `p` times. Each round finds one more digit.
- Each round adds at most 9 times, because adding 10 steps would be the same as one bigger step from the previous round.

### Problems in the original code

1. **Overflow:** `mid * mid` uses `int`. For large `n` it goes above the `int` limit. Use `long long`.
2. **Unneeded `+ 1e-15`:** Because `n` is an integer and the integer part is already exact, this value does nothing useful. For large `n` it is lost completely, because a `double` cannot store such a small difference next to a big number.
3. **Search start:** `answer = n` is a weak starting value. Starting from `0` is cleaner and also handles `n = 0`.

## Code

```cpp
class Solution {
  public:
    double squareRoot(int n, int p) {
        // Step 1: find the integer part using binary search
        long long low = 0;
        long long high = n;
        long long integerPart = 0;

        while (low <= high) {
            long long mid = low + (high - low) / 2;

            if (mid * mid <= n) {
                integerPart = mid;   // mid is a valid answer, try a bigger one
                low = mid + 1;
            } else {
                high = mid - 1;      // mid is too big
            }
        }

        // Step 2: find the decimal digits one by one
        double result = (double)integerPart;
        double step = 0.1;

        for (int digit = 0; digit < p; digit++) {
            // add the current step as many times as possible (at most 9 times)
            while ((result + step) * (result + step) <= n) {
                result += step;
            }
            step /= 10.0;            // move to the next decimal place
        }

        return result;
    }
};
```

## Dry Run

Input: `n = 10`, `p = 2`

### Step 1: Integer part

|Round|low|high|mid|mid * mid|Action|integerPart|
|---|---|---|---|---|---|---|
|1|0|10|5|25|25 > 10, so high = 4|0|
|2|0|4|2|4|4 <= 10, so save, low = 3|2|
|3|3|4|3|9|9 <= 10, so save, low = 4|3|
|4|4|4|4|16|16 > 10, so high = 3|3|

Now `low (4) > high (3)`, so the loop stops. `integerPart = 3`.

### Step 2: Decimal digits

Start: `result = 3`

**Digit 1 (step = 0.1):**

- 3.1 squared = 9.61, which is <= 10, so `result = 3.1`
- 3.2 squared = 10.24, which is > 10, so stop
- Next step = 0.01

**Digit 2 (step = 0.01):**

- 3.11 squared = 9.6721, so `result = 3.11`
- 3.12, 3.13, 3.14, 3.15 are all valid, so `result = 3.15`
- 3.16 squared = 9.9856, which is <= 10, so `result = 3.16`
- 3.17 squared = 10.0489, which is > 10, so stop
- Next step = 0.001

The loop ran `p = 2` times. Return `3.16`.

The real value is 3.1622..., so the answer is **cut off** (truncated), not rounded.

## Complexity

- **Time:** O(log n + 9 * p). The binary search takes O(log n), and each decimal digit needs at most 9 checks.
- **Space:** O(1)

## Notes

- Repeated `result += step` can add very small floating-point errors (for example, `1.4000000000000001`). 
- This is fine for the required precision. For a stricter method, count how many steps (0 to 9) fit for each digit, then compute `result = integerPart + count * step`.
- Related ideas: binary search on the answer, Newton's method for square root.