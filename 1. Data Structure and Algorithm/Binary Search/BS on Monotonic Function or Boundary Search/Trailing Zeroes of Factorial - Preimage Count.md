## Problem Statement (Clarified)

We are **not** given x. We are given **k**, which is the count of trailing zeroes.

We need to find: **how many values of x exist such that x! (x factorial) ends with exactly k zeroes.**

In other words:

- Let f(x) = number of trailing zeroes in x!
- We are given k (a fixed number)
- We need to count how many non-negative integers x satisfy f(x) = k

### Example

Input: k = 0 Output: 5

This means there are 5 values of x for which x! ends with 0 zeroes:

```text
0! = 1     → 0 zeroes
1! = 1     → 0 zeroes
2! = 2     → 0 zeroes
3! = 6     → 0 zeroes
4! = 24    → 0 zeroes
```

Once we reach 5! = 120, we get 1 trailing zero, so 5 no longer belongs to this group.

Input: k = 5 Output: 0

This means there is ==**no** value of x for which x! ends with exactly 5 zeroes==. (Explained further below.)

## Key Idea

A trailing zero in x! is created by a pair of factors: one 2 and one 5. Since factors of 2 appear far more often than factors of 5 in any factorial, the number of trailing zeroes is limited only by the count of factors of 5.

This count is found using Legendre's Formula:

$f(x) = floor(x/5) + floor(x/25) + floor(x/125) + ...$

This function f(x) is **non-decreasing** as x grows. It never goes down, only stays the same or increases.

## Why Binary Search Works Here

Because f(x) is non-decreasing, all x values that give f(x) = k (if any exist) form one **continuous block** of numbers, like 0,1,2,3,4 or 5,6,7,8,9.

So the approach is:

1. Find the **first** x where f(x) becomes greater than or equal to k. Call this `rangeStart`.
2. Find the **first** x where f(x) becomes strictly greater than k. Call this `rangeEnd`.
3. The answer is `rangeEnd - rangeStart`, which is the size of the block.

If k is a value that f(x) never actually reaches (a "skipped" value), then `rangeStart` and `rangeEnd` will be equal, and the answer will correctly be 0.

## Code

```cpp
class Factorial {
public:
    // Counts trailing zeroes in x! using Legendre's formula
    // (counts how many times 5 divides into 1, 2, 3, ..., x)
    long long countTrailingZeroes(long long x) {
        long long zeroCount = 0;
        while (x > 0) {
            x /= 5;
            zeroCount += x;
        }
        return zeroCount;
    }

    // Finds the smallest x such that countTrailingZeroes(x) >= targetZeros
    long long findLowerBound(long long targetZeros) {
        long long low = 0;
        // Safe upper limit: f(x) grows roughly like x/4,
        // so 5*(targetZeros+1) is always large enough
        long long high = 5LL * (targetZeros + 1);

        while (low < high) {
            long long mid = low + (high - low) / 2;
            if (countTrailingZeroes(mid) >= targetZeros) {
                high = mid;       // mid works, try to find something smaller
            } else {
                low = mid + 1;    // mid too small, move right
            }
        }
        return low;
    }

    // Finds the smallest x such that countTrailingZeroes(x) > targetZeros
    long long findUpperBound(long long targetZeros) {
        long long low = 0;
        long long high = 5LL * (targetZeros + 1);

        while (low < high) {
            long long mid = low + (high - low) / 2;
            if (countTrailingZeroes(mid) > targetZeros) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }
        return low;
    }

    // Total count of x where f(x) == k is the size of the range
    // [findLowerBound(k), findUpperBound(k))
    int solve(int k) {
        long long rangeStart = findLowerBound(k);
        long long rangeEnd = findUpperBound(k);
        return static_cast<int>(rangeEnd - rangeStart);
    }
};
```

## Trace Through k = 0

- `findLowerBound(0)`: smallest x with f(x) >= 0. Since f(0) = 0, this is satisfied right away. Result: x = 0
- `findUpperBound(0)`: smallest x with f(x) > 0. f(4) = 0, f(5) = 1, so this is x = 5
- Answer: 5 - 0 = 5 (matches 0!, 1!, 2!, 3!, 4!)

## Trace Through k = 5 (Why Some k Values Are Skipped)

Look at how the trailing zero count grows as x increases:

|x range|f(x)|
|---|---|
|0 to 4|0|
|5 to 9|1|
|10 to 14|2|
|15 to 19|3|
|20 to 24|4|
|25 to 29|6|
|30 to 34|7|

Notice the count jumps from 4 straight to 6. It skips 5 entirely.

This happens because ==25 = 5 squared==. When x crosses 25, it contributes two factors of 5 at once instead of one, so the count jumps by 2 instead of by 1. The same thing happens at 125 (contributes an extra factor), 625, and so on.

Because of this jump:

- `findLowerBound(5)` finds the smallest x where f(x) >= 5. Since f(25) = 6 is the first value at or above 5, this lands on x = 25.
- `findUpperBound(5)` finds the smallest x where f(x) > 5. This also lands on x = 25, for the same reason.

Since both bounds equal 25, the range size is 25 - 25 = 0.

**Conclusion: k = 5 is a "skipped" value. No factorial ends with exactly 5 zeroes.**

## Complexity

- Each binary search runs in O(log k) steps
- Each step calls `countTrailingZeroes`, which takes O(log x) time
- Total time: O(log^2 k), which is very fast even for large k

## Summary

- Input: k (the trailing zero count we want)
- Output: how many x values give exactly that many trailing zeroes in x!
- Since f(x) only increases or stays the same, matching x values always form one continuous block
- Binary search finds the start and end of that block
- If k is a value that gets skipped (due to powers of 5 like 25, 125), the block size is 0

# 1. What creates a trailing zero?

A trailing zero comes from a factor of:

10=2×5 

Therefore, every trailing zero requires:

```text
one 2 + one 5
```

In a factorial, there are always more factors of `2` than factors of `5`.

Therefore:

> The ==number of trailing zeroes is determined by the number of factors of `5`==.

---

# 2. Counting Factors of 5

To calculate the number of trailing zeroes in `x!`:

$$
f(x)=
\left\lfloor\frac{x}{5}\right\rfloor
+
\left\lfloor\frac{x}{25}\right\rfloor
+
\left\lfloor\frac{x}{125}\right\rfloor
+\cdots
$$

We continue until the power of `5` becomes greater than `x`.

### Why do we divide by 25, 125, etc.?

Because numbers such as:

```text
5   → contributes one factor of 5
10  → contributes one factor of 5
15  → contributes one factor of 5
20  → contributes one factor of 5
25  → contributes TWO factors of 5
```

Since:

25=5×5

So `25` contributes an extra factor of `5`.

---

# 3. Example: f(10)

$f(10) = \left\lfloor\frac{10}{5}\right\rfloor =2$

Therefore:

```text
f(10) = 2
```

Indeed:

```text
10! = 3628800
```

which has two trailing zeroes.

---

# 4. Example: f(25)

$f(25) = \left\lfloor\frac{25}{5}\right\rfloor + \left\lfloor\frac{25}{25}\right\rfloor = 5 + 1 = 6$

Therefore:

```text
f(25) = 6
```

The extra `1` comes from:

```text
25 = 5 × 5
```

---

# 5. Important Observation: f(x) is Monotonic

As `x` increases, `f(x)` can:

- stay the same
    
- increase
    

but it can **never decrease**.

For example:

```text
x:      20  21  22  23  24  25  26  27  28  29  30
f(x):    4   4   4   4   4   6   6   6   6   6   7
```

Notice:

```text
4 → 4 → 4 → 4 → 4 → 6 → 6 → 6 → 6 → 6 → 7
```

It never goes backwards.

Therefore:

> `f(x)` is a monotonic non-decreasing function.

This means we can use **Binary Search**.

---

# 6. Why is k = 5 impossible?

Look at this section:

```text
x:      20  21  22  23  24  25
f(x):    4   4   4   4   4   6
```

There is no `x` where:

```text
f(x) = 5
```

The function jumps directly:

```text
4 → 6
```

Therefore:

```text
k = 5
answer = 0
```

---

# 7. Why can the answer only be 0 or 5?

For this factorial zeroes function, every possible value of `k` has either:

```text
0 solutions
```

or:

```text
5 solutions
```

For example:

### k = 6

```text
f(25) = 6
f(26) = 6
f(27) = 6
f(28) = 6
f(29) = 6
```

Therefore:

```text
answer = 5
```

### k = 5

```text
No x gives f(x) = 5
```

Therefore:

```text
answer = 0
```

---

# 8. Binary Search Idea

Instead of directly searching for:

```text
f(x) == k
```

we can find two boundaries.

### Boundary 1

Find the first `x` such that:

```text
f(x) >= k
```

Call it:

```text
firstGreaterEqual
```

### Boundary 2

Find the first `x` such that:

```text
f(x) > k
```

Call it:

```text
firstGreater
```

Then:

$\boxed{ answer = firstGreater - firstGreaterEqual }$

---

# 9. Example: k = 6

We have:

```text
x:      25  26  27  28  29  30
f(x):    6   6   6   6   6   7
```

First position where:

```text
f(x) >= 6
```

is:

```text
25
```

First position where:

```text
f(x) > 6
```

is:

```text
30
```

Therefore:

answer = 30 - 25      answer=5

---

# 10. Example: k = 5

We have:

```text
x:      20  21  22  23  24  25
f(x):    4   4   4   4   4   6
```

First position where:

```text
f(x) >= 5
```

is:

```text
25
```

First position where:

```text
f(x) > 5
```

is also:

```text
25
```

Therefore:

answer=25−25=0

---

# 11. Function to Calculate f(x)

```cpp
long long countZeroes(long long x) {
    long long count = 0;

    while (x > 0) {
        x /= 5;
        count += x;
    }

    return count;
}
```

### Example

For:

```text
x = 25
```

Iteration:

```text
25 / 5  = 5
5 / 5   = 1
1 / 5   = 0
```

Therefore:

```text
count = 5 + 1
      = 6
```

---
# 12. The Main DSA Pattern

This problem teaches an important **Binary Search on Answer / Monotonic Function** pattern.

Recognize:

```text
f(x) is monotonic
        ↓
Can binary search x
        ↓
Find boundary
        ↓
Find another boundary
        ↓
Subtract boundaries
```

The important chain to remember:

```text
Trailing zeroes
        ↓
Factors of 10
        ↓
Factors of 5
        ↓
countZeroes(x)
        ↓
Monotonic function
        ↓
Binary Search
        ↓
Find first f(x) >= k
        ↓
Find first f(x) > k
        ↓
Difference = number of x
```

---

# 17. Interview Takeaway

If an interviewer asks:

> "Why don't you calculate x!?"

Answer:

> `x!` can become extremely large, so we never calculate the factorial itself. Trailing zeroes depend on the number of factors of 5 because factors of 2 are abundant. We calculate the number of factors of 5 using `x/5 + x/25 + x/125 + ...`.

If they ask:

> "Why binary search?"

Answer:

> The number of trailing zeroes in `x!` is ==monotonic non-decreasing== as `x` increases, so we can binary-search the boundaries where the function becomes `>= k` and `> k`.

---

# 18. Complexity

Let `k` be the input.

Calculating `f(x)` takes:

O(log⁡5x)

Binary search takes:

O(log⁡k)

Therefore overall:

O(log⁡k×log⁡5k)

Space:

O(1)

---

# ⭐ Remember This

```text
f(x) = number of trailing zeroes in x!

Trailing zeroes
      ↓
factors of 10
      ↓
2 × 5
      ↓
5 is the limiting factor
      ↓
count factors of 5
      ↓
x/5 + x/25 + x/125 + ...
      ↓
f(x) is monotonic
      ↓
Binary Search
```

### Most important formula

$\boxed{ f(x)=\left\lfloor\frac{x}{5}\right\rfloor+ \left\lfloor\frac{x}{25}\right\rfloor+ \left\lfloor\frac{x}{125}\right\rfloor+\cdots }$

### Most important binary-search idea

$\boxed{ \text{answer} = \text{first }f(x)>k - \text{first }f(x)\ge k }$