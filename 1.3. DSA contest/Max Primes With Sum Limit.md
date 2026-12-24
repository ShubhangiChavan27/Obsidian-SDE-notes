## Problem

Given two integers `n` and `s`, choose primes from the range `2` to `n` such that:

- The sum of the chosen primes is at most `s`.
- The number of chosen primes is as large as possible.
- Each prime is used at most once.

Return the chosen primes in increasing order. If no prime can be chosen, return an empty array. If several answers are valid, any one is accepted.

| n   | s   | Output    | Reason                                                                       |
| --- | --- | --------- | ---------------------------------------------------------------------------- |
| 7   | 20  | [2,3,5,7] | 2 + 3 + 5 + 7 = 17, which is at most 20                                      |
| 15  | 15  | [2,3,5]   | 2 + 3 + 5 + 7 = 17 is too large, so only 3 primes fit. [3,5,7] is also valid |
| 5   | 1   | []        | The smallest prime is 2, which is more than 1                                |

---

## Why the Given Code Is Wrong

1. **Wrong task.** The check `n % i == 0` tests whether `n` itself is prime. The problem asks for all primes from `2` to `n`, not a test on `n`.
2. **Wrong loop range.** The loop `i * i <= n` stops at the square root of `n`. It never reaches primes such as 11 or 13 when `n = 15`.
3. **Wrong list.** The code adds every `i` to `prime` without checking if `i` is prime. For example, 4 would be added.
4. **Early return.** `return {}` runs as soon as any `i` divides `n`. This returns an empty array for most inputs, which is wrong.
5. **Syntax error.** `int sum +prime[j];` is not valid C++. It should be an assignment such as `sum += prime[j];`, and `sum` must be declared once before the loop.
6. **Missing result.** `sum` is never compared with `s`, `output` is never filled, and there is no final `return`.

---
## Logic

The goal is to choose the **largest number of primes** with total at most `s`.

- Any group of `k` primes has a sum that is at least the sum of the `k` smallest primes.
- So if some group of `k` primes fits within `s`, then the `k` smallest primes also fit.
- Therefore the best answer is to take primes **from smallest to largest** and stop when the next prime would make the sum larger than `s`.

Steps:

1. If `n < 2`, return an empty array.
2. Find all primes up to `n` using the Sieve of Eratosthenes.
3. Go through the numbers from `2` to `n` in increasing order.
4. For each prime, check if `currentSum + prime <= s`. If yes, add it to the answer. If not, stop.
5. Return the answer. It is already in increasing order.

---
## Code

```cpp
class Solution {
public:
    vector<int> maxPrimes(int n, int s) {
        vector<int> selectedPrimes;

        // No prime exists below 2
        if (n < 2) return selectedPrimes;

        // Sieve of Eratosthenes: isPrime[x] is true when x is prime
        vector<bool> isPrime(n + 1, true);
        isPrime[0] = false;
        isPrime[1] = false;

        for (int i = 2; (long long)i * i <= n; i++) {
            if (isPrime[i]) {
                // Mark all multiples of i as not prime
                for (int multiple = i * i; multiple <= n; multiple += i) {
                    isPrime[multiple] = false;
                }
            }
        }

        // Use long long so the sum cannot overflow
        long long currentSum = 0;

        // Take the smallest primes first
        for (int number = 2; number <= n; number++) {
            if (!isPrime[number]) continue;

            // Next prime would make the sum larger than s, so stop
            if (currentSum + number > s) break;

            currentSum += number;
            selectedPrimes.push_back(number);
        }

        return selectedPrimes;
    }
};
```

---

## Dry Run

### Input: `n = 15`, `s = 15`

Sieve result: primes are 2, 3, 5, 7, 11, 13.

|number|Prime?|currentSum before|currentSum + number|Compare with 15|Action|
|---|---|---|---|---|---|
|2|yes|0|2|2 <= 15|take 2|
|3|yes|2|5|5 <= 15|take 3|
|4|no|5|-|-|skip|
|5|yes|5|10|10 <= 15|take 5|
|6|no|10|-|-|skip|
|7|yes|10|17|17 > 15|break|

Output: `[2, 3, 5]`. This has 3 primes, which is the maximum, so it is a valid answer.

### Input: `n = 5`, `s = 1`

|number|Prime?|currentSum + number|Compare with 1|Action|
|---|---|---|---|---|
|2|yes|2|2 > 1|break|

Output: `[]`.

---

## Complexity

- **Time:** O(n log log n) for the sieve, plus O(n) for the selection loop.
- **Space:** O(n) for the `isPrime` array.

---

## Lesson

- Read what the problem asks you to **produce**. Here the task was to list all primes up to `n`, not to test whether `n` is prime.
- When the goal is to maximize the count under a sum limit, choose the smallest values first.
- Write `sum += value;` to add to a variable. `int sum +value;` is a syntax error.

---

In this problem, you never need to discard the old sum, because the goal is to **maximize the number of primes**, not to choose a specific group.

For primes `[2, 3, 5, 7]` and `s = 10`:

|Selection|Sum|Count|
|---|---|---|
|2, 3, 5|10|3|
|3, 5|8|2|
|3, 7|10|2|
|2, 3|5|2|

Taking `3 + 5` instead of `2 + 3 + 5` gives a smaller count, so it is never a better answer. The smallest prime, 2, always adds the least to the sum, so dropping it can only reduce the count or keep it the same. This is why the greedy method works: any group of `k` primes has a sum at least as large as the `k` smallest primes.

Your question points to a different kind of problem, where the old sum may need to be removed. Two common cases:

1. **Consecutive group (sliding window).** If the problem asked for the longest consecutive group of primes with sum at most `s`, you would subtract the left value when the sum becomes too large: `currentSum -= leftValue;`. This is the sliding window method.
2. **Any group with an exact sum.** If the problem asked whether some group of primes adds up to exactly `s`, you would need backtracking or dynamic programming (the subset sum problem), because the smallest-first rule no longer works.

For this problem, neither is needed. The simple loop that only adds is correct.