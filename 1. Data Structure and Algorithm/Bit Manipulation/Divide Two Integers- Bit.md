## Problem

Given two integers `dividend` and `divisor`, divide them **without using multiplication, division, or modulo operators**.

The result should truncate toward zero.
### Example

```text
Input:
dividend = 10
divisor = 3

Output:
3

Explanation:
10 / 3 = 3.333...
Truncating toward zero gives 3.
```

---

# 1. Main Idea

Normally, division can be thought of as repeated subtraction:

```text
10 / 3

10 - 3 = 7
7  - 3 = 4
4  - 3 = 1
```

We subtracted `3` three times.

Therefore:

```text
10 / 3 = 3
```

But repeatedly subtracting one divisor at a time can be slow.

Instead, we subtract **large powers of 2 multiples of the divisor**.

---

# 2. Bit Shifting

Left shift can multiply a number by powers of 2.

```cpp
d << 0   // d
d << 1   // d × 2
d << 2   // d × 4
d << 3   // d × 8
```

For example, if:

```text
d = 3
```

then:

```text
3 << 0 = 3
3 << 1 = 6
3 << 2 = 12
3 << 3 = 24
```

So:

```text
d << count
```

represents:

```text
d × 2^count
```

---

# 3. Core Algorithm

For every iteration:

1. Find the largest `d × 2^count` that can fit inside `n`.
    
2. Subtract it from `n`.
    
3. Add `2^count` to the quotient.
    
4. Repeat until `n < d`.
    

In other words:

```text
Find largest chunk
        ↓
Subtract chunk
        ↓
Add corresponding power of 2
        ↓
Repeat
```

---

# 4. Dry Run — 10 / 3

Initially:

```text
n = 10
d = 3
quotient = 0
```

Find the largest shifted divisor:

```text
3 × 1 = 3     ✓
3 × 2 = 6     ✓
3 × 4 = 12    ✗
```

Therefore:

```text
count = 1
```

Because:

```text
2^1 = 2
```

Add `2` to quotient:

```text
quotient = 2
```

Subtract `6`:

```text
n = 10 - 6
n = 4
```

---

### Second iteration

Now:

```text
n = 4
d = 3
```

Check:

```text
3 × 1 = 3    ✓
3 × 2 = 6    ✗
```

Therefore:

```text
count = 0
```

Add:

```text
2^0 = 1
```

So:

```text
quotient = 2 + 1
         = 3
```

Subtract:

```text
n = 4 - 3
n = 1
```

Now:

```text
n < d
```

Stop.

Final answer:

```text
quotient = 3
```

---

# 5. Why Does This Work?

Suppose:

```text
43 / 5
```

Instead of doing:

```text
43 - 5 - 5 - 5 - 5 - ...
```

we find large chunks:

```text
5 × 8 = 40
```

This means:

```text
43 - 40 = 3
```

And because:

```text
40 = 5 × 8
```

we add `8` to the quotient.

Therefore:

```text
quotient = 8
remainder = 3
```

So:

```text
43 / 5 = 8
```

---

# 6. Handling the Sign

First work only with positive numbers.

Example:

```text
-10 / 3
```

We calculate:

```text
10 / 3 = 3
```

Then make the answer negative:

```text
-3
```

The result is positive when both numbers have the same sign:

```text
+ / + → +
- / - → +
```

The result is negative when their signs differ:

```text
+ / - → -
- / + → -
```

We can check this using XOR:

```cpp
bool negative = (dividend < 0) ^ (divisor < 0);
```

Why?

|dividend|divisor|XOR|Result|
|---|---|---|---|
|positive|positive|false|positive|
|negative|negative|false|positive|
|positive|negative|true|negative|
|negative|positive|true|negative|

---

# 7. Important C++ Overflow Problem

This problem has an important edge case:

```text
INT_MIN = -2147483648
```

The positive equivalent is:

```text
2147483648
```

But an `int` can only store up to:

```text
2147483647
```

Therefore:

```cpp
abs(INT_MIN)
```

is dangerous.

### Don't do:

```cpp
int n = abs(dividend);
```

Instead convert to `long long` first:

```cpp
long long n = llabs((long long)dividend);
```

Similarly:

```cpp
long long d = llabs((long long)divisor);
```

---

# 8. Another Overflow Problem — `1 << 31`

This is dangerous:

```cpp
1 << 31
```

because `1` is an `int`.

Use:

```cpp
1LL << 31
```

Now the calculation happens using `long long`.

Similarly:

```cpp
quotient += (1LL << count);
```

instead of:

```cpp
quotient += (1 << count);
```

---

# 9. Special Overflow Case

There is one result that cannot fit inside an `int`:

```text
dividend = -2147483648
divisor  = -1
```

Mathematically:

```text
-2147483648 / -1
= 2147483648
```

But:

```text
INT_MAX = 2147483647
```

Therefore the required answer is:

```cpp
INT_MAX
```

Handle it first:

```cpp
if (dividend == INT_MIN && divisor == -1)
    return INT_MAX;
```

---

# 10. Corrected Code

```cpp
class Solution {
public:

    int divide(int dividend, int divisor) {

        // Overflow case
        if (dividend == INT_MIN && divisor == -1)
            return INT_MAX;

        // Determine sign
        bool negative = (dividend < 0) ^ (divisor < 0);

        // Convert to positive long long
        long long n = llabs((long long)dividend);
        long long d = llabs((long long)divisor);

        long long quotient = 0;

        while (n >= d) {

            int count = 0;

            // Find the largest power-of-2 multiple
            // of d that fits inside n
            while (n >= (d << (count + 1))) {
                count++;
            }

            // Add 2^count to quotient
            quotient += (1LL << count);

            // Subtract d * 2^count
            n -= (d << count);
        }

        // Apply sign
        if (negative)
            return -quotient;

        return quotient;
    }
};
```

---

# 11. Understanding the Important Lines

### Find the largest chunk

```cpp
while (n >= (d << (count + 1))) {
    count++;
}
```

We keep doubling the divisor until the next doubling would be too large.

---

### Add to quotient

```cpp
quotient += (1LL << count);
```

If:

```text
d × 2^count
```

was subtracted, then we need to add:

```text
2^count
```

to the quotient.

For example:

```text
d × 8
```

means we have removed the divisor `8` times.

So:

```text
quotient += 8
```

---

### Remove the chunk

```cpp
n -= (d << count);
```

This subtracts:

```text
d × 2^count
```

from the remaining dividend.

---

# 12. Your Original Code — What Was Wrong?

Your core logic was correct:

```cpp
while(n >= d){

    int count = 0;

    while(n >= (d << (count + 1))){
        count++;
    }

    quotient += (1 << count);

    n -= d << count;
}
```

The main problem was **integer overflow**, not the algorithm.

### Problem 1

```cpp
long n = abs(a);
```

Better:

```cpp
long long n = llabs((long long)a);
```

### Problem 2

```cpp
1 << count
```

Better:

```cpp
1LL << count
```

### Problem 3

```cpp
1 << 31
```

Better:

```cpp
1LL << 31
```

### Problem 4

Handle:

```text
INT_MIN / -1
```

before doing the calculation.

---

# 13. Complexity

Let:

```text
n = absolute value of dividend
```

Each time we find a large power-of-2 chunk.

The number of possible powers of 2 is approximately:

```text
log₂(n)
```

And we repeat the process at most logarithmically many times.

Therefore the overall complexity is approximately:

```text
Time:  O(log n)
Space: O(1)
```

---

# 14. Pattern to Remember

This problem is an example of using **binary decomposition** to speed up repeated subtraction.

Instead of:

```text
subtract d
subtract d
subtract d
subtract d
...
```

we use:

```text
subtract d × 1
subtract d × 2
subtract d × 4
subtract d × 8
subtract d × 16
...
```

The key idea is:

> **Find the largest power-of-two multiple of the divisor that fits into the remaining dividend.**

Then:

```text
subtract that chunk
+
add its corresponding power of 2 to quotient
```

---

# 15. Quick Revision

```text
1. Check INT_MIN / -1 overflow.
2. Determine sign.
3. Convert dividend and divisor to positive long long.
4. While n >= d:
      Find largest d × 2^count <= n.
      quotient += 2^count.
      n -= d × 2^count.
5. Apply sign.
6. Return quotient.
```

### Most important concepts

> <<          → multiply by power of 2
> 1LL << k    → 2^k safely using long long
> INT_MIN     → special because its positive value doesn't fit in int
> XOR         → useful for determining whether signs differ

## Statement
Given two integers `dividend` and `divisor`, find the quotient after dividing `dividend` by `divisor`, without using multiplication, division, or the mod operator. The result must be truncated toward zero.

## Key Constraints
- No `*`, `/`, or `%` operators allowed.
- Truncate toward zero, not round.
- Assume a 32-bit signed integer environment: valid range is `[-2^31, 2^31 - 1]`.
- Special case: `dividend = -2^31` and `divisor = -1` would give `2^31`, which overflows. In that case, return `2^31 - 1`.

## Logic Explanation

### Step 1: Handle the sign separately

- Work with absolute values of both numbers.
- The result is negative only when exactly one of `dividend` or `divisor` is negative.

### Step 2: Avoid overflow when taking absolute value

- The smallest 32-bit integer, `-2147483648`, has no positive counterpart that fits in a 32-bit signed integer.
- To avoid this, convert both numbers to a wider type (`long long`) before taking the absolute value.

### Step 3: Repeated doubling instead of repeated subtraction

- Plain repeated subtraction is too slow for large dividends.
- Instead, double the divisor and a matching count together, as long as the doubled value still fits inside what remains of the dividend.
- When doubling would overshoot, subtract the largest doubled chunk found, add its count to the answer, and repeat on what remains. This is similar in spirit to binary search, cutting the remaining amount down quickly.

### Step 4: Apply the sign and check the overflow edge case

- Apply the negative sign to the final answer, if needed.
- Clamp the answer to `2147483647` if it would otherwise exceed the 32-bit signed integer range.

## Code (C++)

```cpp
class Solution {
public:
    int divide(int dividend, int divisor) {
        // Special case: overflow situation
        // -2^31 divided by -1 would give 2^31, which does not fit in a 32-bit int
        if (dividend == INT_MIN && divisor == -1) {
            return INT_MAX;
        }

        // Determine the sign of the final result
        // Result is negative when dividend and divisor have different signs
        bool isNegativeResult = (dividend < 0) != (divisor < 0);

        // Convert to long long and take absolute values
        // Using long long avoids overflow when dividend is INT_MIN
        long long absoluteDividend = llabs((long long) dividend);
        long long absoluteDivisor = llabs((long long) divisor);

        long long quotient = 0;

        // Keep subtracting the largest possible doubled chunk of the divisor
        while (absoluteDividend >= absoluteDivisor) {
            long long currentDivisorChunk = absoluteDivisor; // current doubled divisor value
            long long currentCount = 1;                       // how many divisors this chunk represents

        // Double the chunk as long as it still fits within the remaining dividend
            while (absoluteDividend >= (currentDivisorChunk << 1)) {
                currentDivisorChunk <<= 1;
                currentCount <<= 1;
            }

        // Remove this chunk from the dividend and add its count to the quotient
            absoluteDividend -= currentDivisorChunk;
            quotient += currentCount;
        }

        // Apply the sign to the final quotient
        long long finalResult = isNegativeResult ? -quotient : quotient;

        // Clamp result to fit within 32-bit signed integer range, just in case
        if (finalResult > INT_MAX) {
            return INT_MAX;
        }
        if (finalResult < INT_MIN) {
            return INT_MIN;
        }

        return (int) finalResult;
    }
};
```

## Walkthrough with Example 2

`dividend = 7`, `divisor = -3`

- Signs differ (one positive, one negative), so the result will be negative.
- `absoluteDividend = 7`, `absoluteDivisor = 3`.
- Round 1: chunk starts at 3, count at 1. Doubling to 6 (count 2) still fits in 7. Doubling again to 12 does not fit. Subtract 6 from 7, leaving 1, and add 2 to the quotient. Quotient is now 2.
- `absoluteDividend = 1`, which is smaller than `absoluteDivisor = 3`, so the loop stops.
- Apply the negative sign: final answer is -2. This matches the expected output.

## Complexity

- **Time Complexity:** O(log^2 n), since the outer loop roughly halves the remaining dividend each time, and the inner loop doubles the divisor up to log n times.
- **Space Complexity:** O(1), only a fixed number of variables are used.