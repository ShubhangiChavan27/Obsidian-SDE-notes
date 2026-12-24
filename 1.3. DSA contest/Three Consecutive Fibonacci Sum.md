dsa,cpp,fibonacci,math,logic-error
## Problem

Given an integer `n`, return `true` if `n` equals the sum of three consecutive terms of the Fibonacci sequence (`0, 1, 1, 2, 3, 5, 8, 13, ...`). Otherwise return `false`.

|Input|Output|Reason|
|---|---|---|
|16|true|3 + 5 + 8 = 16|
|8|false|1 + 2 + 5 = 8, but these terms are not consecutive|
|2|true|0 + 1 + 1 = 2|

---

## Why the Given Code Is Wrong

1. **`n` was misread.** The code treats `n` as the number of Fibonacci terms to build. In the problem, `n` is the target sum.
2. **Out-of-range access.** For `n = 1`, `fib[1]` is outside the vector. In the second loop, `fib[j+1]` and `fib[j+2]` go outside the vector when `j` is near `n`.
3. **Wrong check.** The hash map only detects when the same sum appears twice. It never compares any sum with `n`.

---

## Logic

- Take three consecutive terms: `F(k)`, `F(k+1)`, `F(k+2)`.
- Start with the first group `0, 1, 1` (sum = 2).
- Move the window one term to the right each time.
- Stop when the sum becomes larger than `n`. The sums only increase, so no later group can match.
- If a sum equals `n`, return `true`. If the loop ends without a match, return `false`.

Fibonacci numbers grow very fast, so the loop runs only about `log(n)` times.

---

## Code

```cpp
class Solution {
public:
    bool threeFibonacciSum(int n) {
        // Three consecutive Fibonacci terms, starting with 0, 1, 1
        long long first = 0, second = 1, third = 1;

        // Keep going while the current sum can still reach n
        while (first + second + third <= n) {
            long long currentSum = first + second + third;

            // Found three consecutive terms that add up to n
            if (currentSum == n) return true;

            // Move the window one step to the right
            long long nextTerm = second + third;
            first = second;
            second = third;
            third = nextTerm;
        }

        // Sum became larger than n without a match
        return false;
    }
};
```

---

## Dry Run

### Input: `n = 16`

|Step|first|second|third|currentSum|Compare with 16|
|---|---|---|---|---|---|
|1|0|1|1|2|2 < 16, move on|
|2|1|1|2|4|4 < 16, move on|
|3|1|2|3|6|6 < 16, move on|
|4|2|3|5|10|10 < 16, move on|
|5|3|5|8|16|equal, return `true`|

### Input: `n = 8`

|Step|first|second|third|currentSum|Compare with 8|
|---|---|---|---|---|---|
|1|0|1|1|2|2 < 8, move on|
|2|1|1|2|4|4 < 8, move on|
|3|1|2|3|6|6 < 8, move on|
|4|2|3|5|10|10 > 8, loop stops, return `false`|

---

## Complexity

- **Time:** O(log n), because Fibonacci numbers grow exponentially.
- **Space:** O(1), because only three variables are stored.

---

## Extra Observation

The sum of three consecutive terms is always `2 * F(k+2)`.

- F(k) + F(k+1) + F(k+2) = F(k+2) + F(k+2) = 2 * F(k+2)

So `n` is valid only when `n` is twice a Fibonacci number.

- `16 = 2 * 8`, and 8 is a Fibonacci number, so the answer is `true`.
- `2 = 2 * 1`, and 1 is a Fibonacci number, so the answer is `true`.
- `8 = 2 * 4`, and 4 is not a Fibonacci number, so the answer is `false`.

---

## Lesson

Before writing code, state clearly what `n` means in the problem: a count, an index, or a target value. Here `n` was a target value, and the first code used it as a count.