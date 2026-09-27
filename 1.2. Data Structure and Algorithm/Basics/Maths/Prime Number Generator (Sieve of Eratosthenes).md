
### Problem

Given an integer n, return all prime numbers less than or equal to n.

Example: Input: n = 10 Output: [2, 3, 5, 7]

### What was wrong in the original attempt

- Called .size() on n, but n is a plain integer, not a container, so this method does not exist for it.
- Returned -1 from a function whose return type is vector<int>. The return type must match, and -1 is not a valid value here.   [[Silly mistakes]]
- The loop and the check j % i == 0 did not actually test whether i is prime. The variable j was never updated, so the logic did not do anything meaningful.
- The Sieve of Eratosthenes was not used, even though it is the efficient, expected approach for this problem.

### Core idea: Sieve of Eratosthenes

1. Create a boolean list, isPrime, of size n + 1. Assume every number is prime at the start (set all values to true).
2. Mark 0 and 1 as not prime, since neither is prime by definition.
3. Starting from 2, for every number still marked prime, mark all of its multiples as not prime. 
==Notice inner for loop (multiple += i)==
4. Only check numbers up to the ==square root of n==. Any non-prime number less than or equal to n must have a factor less than or equal to its square root, so checking further is unnecessary.
5. At the end, every index still marked true is a prime number. Collect these into the result.

This works efficiently because each number gets marked "not prime" only a small number of times overall, giving a time complexity of about ==O(n log(log n)), which is much faster than testing each number individually.==

### Code

```cpp
class PrimeGenerator {
public:
    vector<int> solve(int n) {
        vector<int> primes;

    // 0 and 1 are not prime, so we need at least 2 numbers to have any result
        if (n < 2) return primes;

        // isPrime[i] tells us whether number i is prime
        // Start by assuming every number is prime
        vector<bool> isPrime(n + 1, true);
        isPrime[0] = false;
        isPrime[1] = false;

        // We only need to check up to sqrt(n)
        for (int i = 2; (long long)i * i <= n; i++) {
            if (isPrime[i]) {
                // Mark all multiples of i as not prime
                // Start from i*i because smaller multiples
                // were already marked by earlier numbers
                for (int multiple = i * i; multiple <= n; multiple += i) {
                    isPrime[multiple] = false;
                }
            }
        }

        // Collect all numbers still marked prime
        for (int num = 2; num <= n; num++) {
            if (isPrime[num]) {
                primes.push_back(num);
            }
        }

        return primes;
    }
};
```

### Walkthrough (n = 10)

- Start: all numbers from 2 to 10 are assumed prime.
- i = 2: mark 4, 6, 8, 10 as not prime.
- i = 3: mark 9 as not prime (6 was already marked).
- i = 4: i * i = 16, which is greater than 10, so the loop stops.
- Remaining primes: [2, 3, 5, 7] — matches the expected output.

### Complexity

- Time: O(n log(log n))
- Space: O(n), for the isPrime list

### Alternative: Brute-force (trial division)

This approach checks each number on its own, instead of marking multiples in advance. It is less efficient than the Sieve, but it is a correct and useful baseline to understand before moving to the Sieve.

```cpp
class PrimeGenerator {
public:
    vector<int> solve(int input) {
        vector<int> prime;
        if (input < 2) return {};  // 0 and 1 are not prime

        int j = 2;
        while (j <= input) {
            bool isPrime = true;

            // Check if j has any divisor from 2 up to sqrt(j)
            // Any factor larger than sqrt(j) would have a matching
            // factor smaller than sqrt(j), so this range is enough
            for (int i = 2; i <= sqrt(j); i++) {
                if (j != i && j % i == 0) {
                    isPrime = false;
                    break;
                }
            }

            if (isPrime) prime.push_back(j);
            j++;
        }

        return prime;
    }
};
```

**Logic explanation:**

- For every number `j` from `2` to `input`, assume it is prime (`isPrime = true`).
- Test whether any number `i` between `2` and `sqrt(j)` divides `j` evenly. If one does (and `i` is not `j` itself), then `j` has a factor other than `1` and itself, so it is not prime.
- Only checking up to `sqrt(j)` is enough, because if `j` had a factor larger than `sqrt(j)`, it would also have a matching factor smaller than `sqrt(j)` — so a larger factor could never appear without a smaller one also being found first.
- If no such divisor is found after checking the whole range, `j` is prime, and it is added to the result.

1. Move the line `bool isPrime = true;` inside the outer `while` loop to reset it for each new `j`.
2. Change the inner loop condition to check only up to `sqrt(j)` instead of `j`, which improves efficiency.
3. You should only check divisibility for numbers up to the square root of `j`, as divisors repeat after that point.

**Complexity:**

- Time: ==O(n × sqrt(n))== — for each of the `n` numbers, checking up to `sqrt(n)` divisors
- Space: O(1) extra space (not counting the output list)

This is noticeably slower than the Sieve for large `n`, since the Sieve avoids repeating divisibility checks across numbers, but it is simpler to reason about and a good stepping stone.

### Where to file this note

This problem is less about a specific syntax slip and more about not applying the right algorithm pattern for the task, similar in spirit to your "Wrong Problem Pattern Applied" note. Suggested placement:

**Concepts > Patterns & Techniques > Sieve of Eratosthenes** (cover: generating all primes up to n efficiently, marking multiples starting from i*i, checking only up to sqrt(n))

If you would also like to keep a record of the smaller mistakes (calling .size() on an int, returning -1 from a vector<int> function), those would fit under:

**Errors > Syntax > Type Mismatch** (cover: calling container methods like .size() on non-container types, returning a value of the wrong type from a function)   [[Silly mistakes]]