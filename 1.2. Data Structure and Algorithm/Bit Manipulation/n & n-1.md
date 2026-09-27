### The Core Idea

When you do `n & (n-1)`, it removes the **rightmost set bit** (the rightmost `1`) from `n`. [[set, reset bit]]

Example: `n = 12` is `1100` in binary. `n - 1 = 11` is `1011` in binary. `n & (n-1)` = `1100 & 1011` = `1000` = `8`

The rightmost `1` in `1100` got turned off.

This one fact is the base for both problems below.

---

## Problem 1: Power of Two

**Goal:** Check if a number is a power of 2 (like 1, 2, 4, 8, 16...).

**Key observation:** A power of 2 has exactly **one** set bit in binary.

- `1` = `0001`
- `2` = `0010`
- `4` = `0100`
- `8` = `1000`

If a number has only one set bit, then removing that one set bit using `n & (n-1)` gives `0`.

**Code:**

```cpp
class Solution {
public:
    bool isPowerOfTwo(int n) {
        if (n > 0) {        //0-1=-1 hence =0 is not included
            if ((n & (n-1)) == 0) {  //2^0 = 1, hence 1 is power of 2
                return true;
            }
        }
        return false;
    }
};
```

**Why `n > 0` is checked:** Negative numbers and `0` are never powers of 2, so they must be excluded first.

**Walkthrough with n = 8:**

- `8` = `1000`
- `n - 1 = 7` = `0111`
- `8 & 7` = `0000` = `0` → condition is true → return `true`

**Walkthrough with n = 10 (not a power of 2):**

- `10` = `1010`
- `n - 1 = 9` = `1001`
- `10 & 9` = `1000` = `8` → not `0` → return `false`

**Time complexity:** O(1)

---

## Problem 2: Hamming Weight (Count Set Bits)

**Goal:** Count how many `1`s are in the binary form of a number.

**Key observation:** Each time we apply `n & (n-1)`, exactly one set bit disappears. So if we keep applying it in a loop until `n` becomes `0`, the number of times we run the loop equals the number of set bits.

**Code:**

```cpp
class Solution {
public:
    int hammingWeight(int n) {
        int count = 0;
        while (n != 0) {
            n = n & (n-1);
            count++;
        }
        return count;
    }
};
```

**Walkthrough with n = 11 (binary `1011`):**

|Step|n before|n & (n-1)|count|
|---|---|---|---|
|1|`1011`|`1010`|1|
|2|`1010`|`1000`|2|
|3|`1000`|`0000`|3|

Loop ends when `n = 0`. Answer: `3` set bits.

**Time complexity:** O(k), where k is the number of set bits (faster than checking every one of the 32 bits one by one).

---

## Summary Table

| Problem        | What `n & (n-1)` is used for                  | Stopping condition                 |
| -------------- | --------------------------------------------- | ---------------------------------- |
| Power of Two   | Check if only one set bit exists              | Single check, result is `0` or not |
| Hamming Weight | Strip one set bit at a time, count the strips | Loop until `n == 0`                |

## One-line takeaway

`n & (n-1)` always ==removes the rightmost `1` bit== — that single fact solves both problems.

## Pattern 1: The `n & (n-1)` Bit Trick

**Core fact:** `n & (n-1)` always removes the rightmost set bit (`1`) of `n`.

|Problem|How the trick is used|
|---|---|
|[[n-and-n-minus-1-trick\|Power of Two]]|If a number has only one set bit, removing it gives `0`. So `n & (n-1) == 0` means power of two.|
|[[n-and-n-minus-1-trick\|Hamming Weight]]|Apply the trick in a loop, counting each removal, until `n` becomes `0`. The count is the number of set bits.|

**When to reach for this:** Any problem asking about counting set bits, checking single-bit numbers, or otherwise caring about the binary structure of a number.
