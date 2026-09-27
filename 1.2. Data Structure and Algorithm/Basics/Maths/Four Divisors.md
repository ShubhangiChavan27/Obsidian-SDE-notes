Given an integer array `nums`, return _the sum of divisors of the integers in that array that have exactly four divisors_. If there is no such integer in the array, return `0`.

**Example 1:**

**Input:** nums = [21,4,7]
**Output:** 32
**Explanation:** 
21 has 4 divisors: 1, 3, 7, 21
4 has 3 divisors: 1, 2, 4
7 has 2 divisors: 1, 7
The answer is the sum of divisors of 21 only.

**Example 2:**

**Input:** nums = [21,21]
**Output:** 64

**Example 3:**

**Input:** nums = [1,2,3,4,5]
**Output:** 0

**Three Versions Compared**

This note tracks three stages of solving the same problem: find numbers that have exactly 4 divisors, and sum up those divisors.

---
## Version 1: Broken (count checked inside the counting loop)

**Category:** Errors > Logic > Count Check Inside Loop

```cpp
class FourDivisors {
public:
     int solve(vector<int> input) {
        int sum=0;
        int n=input.size();
        for(int i=0;i<n;i++){
             int count=0;
             for(int j=1;j<=input[i];j++){
                  if(input[i]%j==0){
                       count++;
                  }
                  if(count==4){
                       sum +=j;
                  }
             }
        }
        return sum;
     }
};
```

### What's wrong

Two mistakes, both from checking `count==4` while still inside the counting loop:

1. **Only the 4th divisor found gets added, not the sum of all divisors.** For 6 (divisors 1, 2, 3, 6), the code adds only 6 instead of 1+2+3+6=12.
2. **Numbers with more than 4 divisors get wrongly included.** For 12 (divisors 1, 2, 3, 4, 6, 12 — six divisors), the code adds 4 to the sum the moment `count` hits 4, even though 12 should be skipped entirely.

### Lesson

A condition that depends on a final total (like "does this number have exactly 4 divisors") must be ==checked only after the counting loop has fully finished== — not while the count is still changing.

---
## Version 2: Correct, but not optimized (loop up to n/2)

**Category:** Correct but unoptimized

```cpp
int divisor_sum = input[i];
int count = 1;  // account for input[i] itself as a divisor
for (int j = 1; j <= input[i] / 2; j++) {
    if (input[i] % j == 0) {
        count++;
        divisor_sum += j;
    }
}
if (count == 4) {
    sum += divisor_sum;
}
```

### What was fixed from a related attempt

An earlier attempt at this approach pre-added `input[i]` itself to `divisor_sum` but forgot to also count it in `count`, causing `count` to always be one less than the true divisor count. The fix: start `count` at 1 (not 0), since `input[i]` is already credited as a divisor in `divisor_sum`.

### Why this is not truly optimized

Looping up to `input[i]/2` is valid — ==no divisor of a number (other than the number itself) can exceed half the number== — but it only cuts the iteration count roughly in half. In Big-O terms, O(x/2) is the same growth rate as O(x). It's a constant-factor improvement, not a change in complexity class.

### Time Complexity

O(n × x), where x is the size of the numbers in the input.

---

## Version 3: Optimized (square root method)

**Category:** Optimization > Sqrt Divisors

```cpp
class FourDivisors {
public:
    int solve(vector<int> input) {
        int sum = 0;
        int n = input.size();

        for (int i = 0; i < n; i++) {
            int x = input[i];
            int count = 0;
            int divisorSum = 0;

            for (int j = 1; (long long)j * j <= x; j++) {
                if (x % j == 0) {
                    int partner = x / j;

                    if (partner == j) {
                        // perfect square case: count once
                        count++;
                        divisorSum += j;
                    } else {
                        // count both j and its partner
                        count += 2;
                        divisorSum += j + partner;   //first iteration (1,itself)
                    }
                }
            }

            if (count == 4) {
                sum += divisorSum;
            }
        }

        return sum;
    }
};
```

## The Idea Behind the Speed-Up

Divisors of a number always come in pairs. If `j` divides `x` evenly, then `x / j` also divides `x` evenly.  [[Factor Pairs]]

Example: for x = 36

- 1 pairs with 36 (1 × 36 = 36)   (Number divides itself comes with pair of 1)
- 2 pairs with 18 (2 × 18 = 36)
- 3 pairs with 12 (3 × 12 = 36)
- 4 pairs with 9 (4 × 9 = 36)
- 6 pairs with 6 (6 × 6 = 36, both the same — this is the square root case)

Notice that once `j` passes the square root of `x`, the pairs start repeating in reverse order (the "18" from the pair "2, 18" would eventually reappear as "j" if we kept going, just later). So we never need to check past the square root — every divisor above the square root has already been found as the "partner" of some divisor below or equal to the square root.

This cuts the work from checking `x` values down to checking only about `sqrt(x)` values.

### Special case: perfect squares

If `x` is a perfect square (e.g., 36 = 6×6), the square root divisor pairs with itself and must be counted only once, not twice.

### Why `(long long)j * j <= x` instead of `j <= sqrt(x)`

Using `long long` for the multiplication avoids overflow for large `j`, and avoids floating-point rounding issues that `sqrt()` can introduce near perfect squares [[Factor Pairs]]

### Time Complexity

O(n × √x) — a real jump in complexity class, not just a constant-factor speedup.

---

## Summary Table

|Version|Correctness|Time Complexity|Notes|
|---|---|---|---|
|1: Broken|Incorrect|—|count checked mid-loop; wrong sum and wrong inclusion|
|2: n/2 loop|Correct|O(n × x)|Simple fix; same complexity class as checking all the way to x|
|3: Sqrt method|Correct|O(n × √x)|True optimization; large speed-up for big numbers|

## Overall Lesson

Getting a correct answer and getting an optimized answer are two different milestones. Fixing a logic bug (Version 1 → 2) makes the code correct. Reducing the complexity class (Version 2 → 3) is what makes it fast. Both matter, but they solve different problems.