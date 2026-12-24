## Problem

Given two integers `n` and `m`, find all prime numbers between them. Return the primes as a `vector<string>`. Do not include any prime that contains the digit `3`.

Assumptions (check these against your quiz question):

- The range is inclusive, so `n` and `m` themselves are checked.
- If `n > m`, we swap them so the range is always from small to large.

## Logic

For every number `x` from `n` to `m`, do three checks:

1. **Is `x` prime?** A number is prime if it is greater than 1 and no number from 2 up to its square root divides it. We ==only go up to the square root==, because if `x` has a divisor larger than its square root, it also has a smaller one.
2. **Does `x` contain digit 3?** Convert `x` to a string with `to_string(x)` and search for the character `'3'`.
3. **Keep it only if** it is prime and has no digit 3. Store it as a string.

## Code

```cpp
#include <vector>
#include <string>
#include <algorithm>
using namespace std;

class Solution {
public:
    // Returns true if num is a prime number
    bool isPrime(int num) {
        if (num < 2) return false;

        // Check divisors only up to the square root of num
        for (long long divisor = 2; divisor * divisor <= num; divisor++) {
            if (num % divisor == 0) return false;
        }
        return true;
    }

    // Returns true if the decimal form of num contains the digit 3
    bool containsThree(int num) {
        string text = to_string(num);
        return text.find('3') != string::npos;
    }

    vector<string> primesWithoutThree(int n, int m) {
        // Make sure the range goes from small to large
        if (n > m) swap(n, m);

        vector<string> result;

        for (int current = n; current <= m; current++) {
            // Keep only primes that do not contain the digit 3
            if (isPrime(current) && !containsThree(current)) {
                result.push_back(to_string(current));
            }
        }

        return result;
    }
};
```

## Dry run

Input: `n = 10`, `m = 30`

|current|Prime?|Contains 3?|Action|
|---|---|---|---|
|10|No (10 % 2 == 0)|-|skip|
|11|Yes|No|add "11"|
|12|No|-|skip|
|13|Yes|Yes|skip|
|14|No|-|skip|
|15|No|-|skip|
|16|No|-|skip|
|17|Yes|No|add "17"|
|18|No|-|skip|
|19|Yes|No|add "19"|
|20|No|-|skip|
|21|No (21 % 3 == 0)|-|skip|
|22|No|-|skip|
|23|Yes|Yes|skip|
|24|No|-|skip|
|25|No|-|skip|
|26|No|-|skip|
|27|No|-|skip|
|28|No|-|skip|
|29|Yes|No|add "29"|
|30|No|-|skip|

Result: `["11", "17", "19", "29"]`

Note that 13 and 23 are prime, but they are removed because they contain the digit 3. The number 30 contains 3 as well, but it is not prime, so it is already skipped.

## How isPrime works (trace for 29)

`divisor` goes 2, 3, 4, 5. The loop stops when `divisor * divisor > 29`, which happens at 6 (36 > 29). None of 2, 3, 4, 5 divides 29, so it returns true.

## Complexity

- Time: O((m - n + 1) * sqrt(m)), because each number is checked up to its square root.
- Space: O(k), where k is the number of primes stored in the result.

If `m` is large but the range is small, this method is fine. If the range starts from 1 and `m` is up to a few million, a Sieve of Eratosthenes is faster (about O(m log log m)).

## Common mistakes

- Treating 1 as prime. The check `num < 2` prevents this.
- Checking the digit 3 only in the last digit. For example, 31 and 37 have 3 as the first digit, so the whole number must be checked.
- Returning integers when the problem asks for strings.
- Forgetting the case `n > m`.

## Key lesson

Split a problem into small helper functions (`isPrime`, `containsThree`). Each one is easy to test alone, and the main loop becomes simple to read.