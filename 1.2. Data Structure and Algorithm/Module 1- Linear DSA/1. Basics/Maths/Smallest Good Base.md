## Problem

Given `n` as a string, return the smallest base `k >= 2` such that `n` written in base `k` has only the digit 1.

- Example 1: `n = "13"` gives `"3"`, because 13 in base 3 is `111`.
- Example 2: `n = "4681"` gives `"8"`, because 4681 in base 8 is `11111`.

## Understanding the question

In base 10, each position is worth 10 times more than the position to its right:

```
234 = 2 x 100 + 3 x 10 + 4 x 1
```

In base 3, the position values are 1, 3, 9, 27, and so on:

```
111 in base 3 = 1 x 9 + 1 x 3 + 1 x 1 = 13
```

So a number with all digits equal to 1 in base `k` is a sum of powers of `k`:

```
n = 1 + k + k^2 + ... + k^(m-1)      (m = number of digits)
```

The question becomes: what is the smallest `k` for which `n` can be written like this?

### 13 written in different bases

|Base|13 in this base|All digits 1?|
|---|---|---|
|2|1101|No|
|3|111|Yes|
|4|31|No|
|12|11|Yes|

Good bases are 3 and 12. The smallest is 3.

```cpp
  int maxLength=(int)log2((long double)number) + 1;  //why +1?
```
`+1` is there because the number of digits is one more than the highest power.

**log2(13) and how 13 is represented in binary are different?**

- **`log2(13)`** is a decimal number: about 3.70. 
		It answers the question: "==🟡2 to what power gives 13?==" So 2^3.70 is 13.
- **Binary of 13** is `1101`. It is a way of writing 13 using only 0 and 1.

$$
number of binary digits = floor(log2(n)) + 1
$$
## Logic (built in small steps)

### Idea 1: Try each digit count `m`

For `n = 13`:

| Digits (m) | Equation               | Result                |
| ---------- | ---------------------- | --------------------- |
| 2          | 1 + k = 13             | k = 12                |
| 3          | 1 + k + k^2 = 13       | k = 3                 |
| 4          | 1 + k + k^2 + k^3 = 13 | no whole number works |

### Idea 2: More digits means a smaller base

Look at the table: 3 digits gave base 3, and 2 digits gave base 12. So we try the **largest digit count first**. The first match gives the smallest base.

### Idea 3: For each `m`, only one value of `k` can work

The biggest term in the sum is `k^(m-1)`, and the sum is a little bigger than this term. So:

```
k^(m-1) < n < (k+1)^(m-1)
```

This means ==🟡`k = floor(n^(1/(m-1)))`.== We do not need to search. We test only this one value.

Example: `n = 13`, `m = 3`. Then `k^2` is about 13, so `k` is about 3.6. We try `k = 3`. 
Check: 1 + 3 + 9 = 13. It works.

### Idea 4: Where to start and where to stop

- Most digits happen when the base is 2. So the largest `m` is `floor(log2(n)) + 1`. For `n` up to 10^18, this is about 60.
- If no base matches, return `n - 1`. Two digits, `11`, always works in base `n - 1`, because 1 x (n-1) + 1 = n.

### Plan in plain words

```
1. Find the largest possible digit count (use base 2 for this).
2. For each digit count m, from largest down to 3:
   a. Guess k = whole part of the (m-1)th root of n.
   b. If k is less than 2, skip.
   c. Add 1 + k + k^2 + ... + k^(m-1).
   d. If the sum equals n, return k.
3. If nothing matched, return n - 1.
```

## Code (C++)

```cpp
class Solution {
public:
    string smallestGoodBase(string n) {
        unsigned long long numberValue = stoull(n);

        // Largest possible digit count (this happens when base = 2)
        int maxLength = (int)log2((long double)numberValue) + 1;

        // Try the most digits first, because more digits gives a smaller base
        // We stop at length 3, because length 2 is the fallback below
        for (int length = maxLength; length >= 3; length--) {

        // Only possible base for this length: (length-1)th root of n, rounded down
            unsigned long long base =
            (unsigned long long)pow((long double)numberValue, 1.0L / (length - 1));

            if (base < 2) continue;  // A good base must be at least 2

            // Build 1 + base + base^2 + ... + base^(length-1)
            unsigned long long sum = 1;
            unsigned long long power = 1;
            for (int i = 1; i < length; i++) {
                power *= base;
                sum += power;
                if (sum > numberValue) break;  // Too big, stop early
            }

            if (sum == numberValue) {
                return to_string(base);
            }
        }

        // Two digits "11" always works with base n - 1
        return to_string(numberValue - 1);
    }
};
```

## Dry run

### Input: `n = "13"`

- `numberValue = 13`
- `maxLength = floor(log2(13)) + 1 = 3 + 1 = 4`

|length|base = floor(13^(1/(length-1)))|Sum built|Match?|
|---|---|---|---|
|4|floor(13^(1/3)) = floor(2.35) = 2|1 + 2 + 4 + 8 = 15|No, 15 is not 13|
|3|floor(13^(1/2)) = floor(3.60) = 3|1 + 3 + 9 = 13|Yes|

Output: `"3"`

### Input: `n = "4681"`

- `maxLength = floor(log2(4681)) + 1 = 12 + 1 = 13`
- Lengths 13 down to 6 give no match. For example, length 13 gives base 2 and sum 8191, which is too big.
- `length = 5`: base = floor(4681^(1/4)) = floor(8.27) = 8. Sum = 1 + 8 + 64 + 512 + 4096 = 4681. Match.

Output: `"8"`

### Try it yourself: `n = 31`

- `m = 5`, so we need the 4th root of 31, which is about 2.36. So `k = 2`.
- Sum: 1 + 2 + 4 + 8 + 16 = 31. Match.
- Answer: `2`

## Complexity

- Time: `O(log^2 n)`. There are about 60 digit counts, and each check takes at most 60 steps.
- Space: `O(1)`

## Points to remember

- For each digit count, only one base can work. So no binary search is needed.
- Use `unsigned long long`, because `n` can be as large as 10^18.
- Stop the sum early when it becomes bigger than `n`. This avoids overflow.
- The answer always exists, because `n - 1` is always a good base.

---
# Smallest Good Base - How to Memorise the Code

Do not memorise the code line by line. Memorise the **6 steps**, and the code follows from them.
## The 6 steps (say them in this order)

| Step | Short name      | What it does                                                    |
| ---- | --------------- | --------------------------------------------------------------- |
| 1    | Convert         | Change the string `n` to a number                               |
| 2    | Max length      | Largest digit count is when base is 2: `log2(n) + 1`            |
| 3    | Loop down       | Try digit counts from largest to 3 (more digits = smaller base) |
| 4    | Guess base      | Base = (length-1)th root of `n`, rounded down                   |
| 5    | Build and check | Add `1 + base + base^2 + ...`. If it equals `n`, return base    |
| 6    | Fallback        | Return `n - 1`                                                  |

Memory sentence: **"Convert, Max, Loop, Guess, Check, Fallback."**

## Each step in one line of code

Learn these 6 small pieces. Each one is easy alone.

```cpp
// 1. Convert
unsigned long long numberValue = stoull(n);

// 2. Max length
int maxLength = (int)log2((long double)numberValue) + 1;

// 3. Loop down
for (int length = maxLength; length >= 3; length--) {

    // 4. Guess base
    unsigned long long base =
        (unsigned long long)pow((long double)numberValue, 1.0L / (length - 1));
    if (base < 2) continue;

    // 5. Build and check
    unsigned long long sum = 1, power = 1;
    for (int i = 1; i < length; i++) {
        power *= base;
        sum += power;
        if (sum > numberValue) break;
    }
    if (sum == numberValue) return to_string(base);
}

// 6. Fallback
return to_string(numberValue - 1);
```

## Why each line is there (this helps you remember)

- `unsigned long long`: `n` can be up to 10^18, which is too big for `int`.
- `length >= 3`: length 2 is the fallback, so the loop does not need it.
- `1.0L / (length - 1)`: the `1.0` makes it a decimal. Writing `1 / (length - 1)` gives 0 in C++, which is a common mistake.
- `if (base < 2) continue`: a good base must be at least 2.
- `sum = 1, power = 1`: the sum starts with the first term, which is 1.
- `i` starts at 1: because the first term is already in `sum`.
- `if (sum > numberValue) break`: stops early and avoids overflow.

## How to practise (4 rounds)

### Round 1: Read and say

Read the 6 steps. Close the note. Say them aloud from memory.

### Round 2: Fill in the blanks

Write the code on paper. Fill the blanks:

```cpp
unsigned long long numberValue = ______(n);
int maxLength = (int)____((long double)numberValue) + 1;

for (int length = maxLength; length >= __; length--) {
    unsigned long long base = (unsigned long long)pow((long double)numberValue, 1.0L / (______));
    if (base < __) continue;

    unsigned long long sum = _, power = _;
    for (int i = _; i < length; i++) {
        power *= ____;
        sum += _____;
        if (sum > ________) break;
    }
    if (sum == ________) return to_string(____);
}
return to_string(__________ - 1);
```

Answers: `stoull`, `log2`, `3`, `length - 1`, `2`, `1` and `1`, `1`, `base`, `power`, `numberValue`, `numberValue`, `base`, `numberValue`.

### Round 3: Comments only

Write only these comments on a blank page. Then write the code under each one.

```
// convert string to number
// largest digit count (base 2)
// loop from largest digit count down to 3
//     guess base = root of n
//     skip if base < 2
//     build sum = 1 + base + base^2 + ...
//     stop early if sum is too big
//     if sum equals n, return base
// fallback: return n - 1
```

### Round 4: Blank page

Write the full code with no help. Then compare with the note. Fix only the lines you missed.

## When to practise

|Day|Do this|
|---|---|
|Day 1|Rounds 1 to 3|
|Day 2|Round 4 (blank page)|
|Day 4|Round 4 again|
|Day 8|Round 4 again|

If you can write it from a blank page on Day 8, you will remember it for the interview.

## Check yourself

1. Why do we try the largest length first?
2. Why does `1 / (length - 1)` give the wrong answer in C++?
3. What do we return if no base matches?

Answers: 
(1) More digits means a smaller base, so the first match is the smallest. 
(2) Both numbers are integers, so the result is 0. 
(3) `n - 1`.

---
# The `pow` Line in Smallest Good Base

```cpp
unsigned long long base =
    (unsigned long long)pow((long double)numberValue, 1.0L / (length - 1));
```

## What this line does

It makes a **guess for the base**. For the current digit count `length`, it finds the ==(length-1)th root of `n` and cuts off the decimal part.==

Why? The sum is `1 + k + k^2 + ... + k^(length-1)`. The biggest term is `k^(length-1)`, so `k` is close to the (length-1)th root of `n`.

## Piece by piece

|Part|Meaning|
|---|---|
|`pow(a, b)`|a to the power b|
|`(long double)numberValue`|Change `n` to a decimal number with high precision, because `pow` works with decimals|
|`1.0L / (length - 1)`|The power. A root is a power of 1 divided by the root number|
|`(unsigned long long)`|Cut off the decimal part, so the result is a whole number (rounded down)|
|`unsigned long long base`|Store the result in `base`|

## Roots are powers

```
square root of 13   = 13 to the power 1/2 = 13^0.5
cube root of 13     = 13 to the power 1/3
4th root of 13      = 13 to the power 1/4
```

So the (length-1)th root of `n` is `pow(n, 1.0 / (length - 1))`.

## Why `1.0L` and not `1`

In C++, if both numbers are integers, the answer is an integer:

```
1 / 2    gives 0     (wrong, we wanted 0.5)
1.0 / 2  gives 0.5   (correct)
```

The `L` at the end means `long double`, so it matches the type of the first value.

## Example with n = 13 and length = 3

1. `length - 1` is 2.
2. `1.0L / 2` is 0.5.
3. `pow(13, 0.5)` is 3.605 (the square root of 13).
4. Cast to `unsigned long long` cuts the decimal part, so `base = 3`.

## More examples

|n|length|length - 1|pow result|base after cast|
|---|---|---|---|---|
|13|3|2|3.60|3|
|13|4|3|2.35|2|
|4681|5|4|8.27|8|
|31|5|4|2.36|2|

## Small warning

`pow` works with decimals, so it can sometimes give a result that is a tiny bit too small, such as 2.9999999 instead of 3. The cast would then give 2. Using `long double` makes this very rare, and this solution is accepted on LeetCode. If you want extra safety, you can also test `base + 1` for each length.