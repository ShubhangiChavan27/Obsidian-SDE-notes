
In short: **"Binary Search on Length" is a special case of "Binary Search on a Monotonic Function"**, where the variable being searched happens to be a length/size rather than something like a threshold value, capacity, or speed (as seen in problems like "Koko Eating Bananas" or "Minimum Days to Make Bouquets").

---
## Problem Statement

Given an integer `n`, return the nth digit of the infinite integer sequence `[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, ...]`.

**Example 1:** 
Input: n = 3 
Output: 3

**Example 2:** 
Input: n = 11 
Output: 0 
Explanation: The 11th digit of the sequence is 0, which is part of the number 10.

---
## Logic

Numbers of the same digit-length appear in blocks. This is the key idea:

- 1-digit numbers: 1 to 9 -> 9 numbers -> 9 x 1 = 9 digits
- 2-digit numbers: 10 to 99 -> 90 numbers -> 90 x 2 = 180 digits
- 3-digit numbers: 100 to 999 -> 900 numbers -> 900 x 3 = 2700 digits
- d-digit numbers: there are 9 x 10^(d-1) such numbers, contributing 9 x 10^(d-1) x d digits in total

### Steps to solve

1. Start with `digitLength = 1` and figure out how many digits are contributed by all numbers of that length (call this `blockDigitCount`).
2. Keep subtracting `blockDigitCount` from `n` until `n` fits inside the current block of digit-lengths. This tells us the correct `digitLength`.
3. Once we know the digit length, find the exact number that contains our digit:
    - The first number with this digit length is 
    - `startNumber = 10^(digitLength - 1)` (for digitLength 1, startNumber is 1).
    - `targetNumber = startNumber + (n - 1) / digitLength`
4. Find which digit inside `targetNumber` we need:
    - `digitIndex = (n - 1) % digitLength`
    - Convert `targetNumber` to a string and pick the character at `digitIndex`.

---
## Dry Run

### Example: n = 11

- digitLength = 1, blockDigitCount = 9 x 1 = 9. 
  Since n (11) > 9, subtract: n = 11 - 9 = 2
- digitLength = 2, blockDigitCount = 90 x 2 = 180. 
  Since n (2) <= 180, stop here.
- startNumber = 10
- targetNumber = 10 + (2 - 1) / 2 = 10 + 0 = 10
- digitIndex = (2 - 1) % 2 = 1
- The number "10" at index 1 is '0'
- Output: 0 (matches expected output)

### Example: n = 3

- digitLength = 1, blockDigitCount = 9. 
  Since n (3) <= 9, stop immediately.
- startNumber = 1
- targetNumber = 1 + (3 - 1) / 1 = 1 + 2 = 3
- digitIndex = (3 - 1) % 1 = 0
- The number "3" at index 0 is '3'
- Output: 3

---

## C++ Code

```cpp
#include <string>
using namespace std;

class Solution {
public:
    int findNthDigit(int n) {
        // digitLength: how many digits the numbers in the current block have
        long long digitLength = 1;

        // countOfNumbers: how many numbers exist with this digit length
        long long countOfNumbers = 9;

        // startNumber: the first number that has this digit length
        long long startNumber = 1;

        // Step 1: Find the correct digitLength by skipping full blocks
        // A block contributes (countOfNumbers * digitLength) digits in total
        while (n > countOfNumbers * digitLength) {
            n -= countOfNumbers * digitLength;   // remove this whole block's digits from n
            digitLength++;    // move to next digit length (2-digit, 3-digit, ...)
            countOfNumbers *= 10;   // number count grows by factor of 10
            startNumber *= 10;   // first number of new block (10, 100, 1000, ...)
        }

        // Step 2: Find the exact number inside this block that holds our digit
        // (n - 1) / digitLength tells us how many full numbers to skip from startNumber
        long long targetNumber = startNumber + (n - 1) / digitLength;

        // Step 3: Find which digit inside targetNumber we need
        int digitIndex = (n - 1) % digitLength;  

        // Convert the number to a string so we can pick the exact character
        string numberAsString = to_string(targetNumber);

        // Convert character to integer digit and return it
        return numberAsString[digitIndex] - '0';
    }
};
```

---
1. **Which number** contains our digit → that's `targetNumber`
2. **Which character inside that number** → that's `digitIndex`

```
string numberAsString = to_string(targetNumber);
return numberAsString[digitIndex] - '0';
```

- `to_string(targetNumber)` converts the number `10` into the string `"10"`, so we can access individual digits by position (==you can't index into an `int` directly, but you can index into a `string`==).
- `numberAsString[digitIndex]` picks out the specific character we need. Here `digitIndex = (n - 1) % digitLength = 1 % 2 = 1`, so we pick index `1` of `"10"`, which is the character `'0'`.
- `- '0'` converts that character from its ASCII form into an actual integer digit. In ASCII, characters `'0'` to `'9'` are consecutive numbers, so ==subtracting the ASCII value of `'0'` from any digit character gives you its numeric value== (e.g., `'0' - '0' = 0`, `'7' - '0' = 7`).

---
## Complexity

- Time:                                                                                                                                             O(log n) - the while loop runs a number of times equal to the digit length of the answer, which grows logarithmically with n.
- Space:                                                                                                                                       O(log n) - for the string conversion of targetNumber.

## Notes

- `long long` is used for digitLength, countOfNumbers, and startNumber because values like countOfNumbers x digitLength can exceed the range of a regular int for large n.

---
## Alternate Approach: Binary Search on Digit Length

This problem CAN be solved using Binary Search on Answer, where the "answer" we search for is the digit length `d`.

### Why Binary Search works here

- Define `cumulativeDigitCount(d)` = total digits contributed by all numbers from 1-digit up to d-digit numbers.
- This function is monotonically increasing as `d` increases (more digit lengths always means more total digits).
- We want the smallest `d` such that `cumulativeDigitCount(d) >= n`. Since the function is monotonic, binary search applies directly.

### Steps

1. Binary search over `d` in the range `[1, 18]` (18 is enough since `n` fits in a 32-bit integer, and even 18-digit numbers cover far more than that range).
2. For each candidate `mid`, compute `cumulativeDigitCount(mid)`. If it is `>= n`, move `hi` down (this length might work, look for smaller). Otherwise move `lo` up.
3. Once the smallest valid `digitLength` is found, subtract `cumulativeDigitCount(digitLength - 1)` from `n` to get how far into this specific block our digit lies (`remaining`).
4. Use the same final steps as before: find `targetNumber` and `digitIndex` inside that block.

### Dry Run: n = 11

- `cumulativeDigitCount(1)` = 9
- `cumulativeDigitCount(2)` = 9 + 180 = 189
- Binary search: is `cumulativeDigitCount(1) = 9 >= 11`? No. Try larger d.
- Is `cumulativeDigitCount(2) = 189 >= 11`? Yes. Smallest valid d = 2.
- remaining = 11 - cumulativeDigitCount(1) = 11 - 9 = 2
- startNumber = 10
- targetNumber = 10 + (2 - 1) / 2 = 10
- digitIndex = (2 - 1) % 2 = 1
- The number "10" at index 1 is '0'
- Output: 0 (matches expected output)

### C++ Code

```cpp
#include <string>
using namespace std;

class Solution {
public:
    // Returns total digits contributed by all numbers of length 1 up to length d
    long long cumulativeDigitCount(int d) {
        long long total = 0;
        long long count = 9;   // how many numbers exist at the current length
        long long length = 1;  // current digit length being processed

        for (int i = 1; i <= d; i++) {
            total += count * length;  // add digits contributed by this length
            count *= 10;               // next length has 10x more numbers
            length++;                  // move to next digit length
        }
        return total;
    }

    int findNthDigit(int n) {
        int lo = 1, hi = 18; // 18 digit lengths comfortably covers int range

        // Binary search for the smallest digitLength where
        // cumulativeDigitCount(digitLength) >= n
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (cumulativeDigitCount(mid) >= n) {
                hi = mid;       // mid might be the answer, search left half
            } else {
                lo = mid + 1;   // mid too small, search right half
            }
        }

        int digitLength = lo;

        // Digits contributed by all shorter-length numbers
        long long digitsBeforeBlock = cumulativeDigitCount(digitLength - 1);

        // How far into the current block our digit lies
        long long remaining = n - digitsBeforeBlock;

        // First number with this digit length (1, 10, 100, ...)
        long long startNumber = 1;
        for (int i = 1; i < digitLength; i++) {
            startNumber *= 10;
        }

        // Find the exact number and digit position inside it
        long long targetNumber = startNumber + (remaining - 1) / digitLength;
        int digitIndex = (remaining - 1) % digitLength;

        string numberAsString = to_string(targetNumber);
        return numberAsString[digitIndex] - '0';
    }
};
```

### Complexity

- Time: O(log n x log n) - binary search runs about log(18) times, and each check computes cumulativeDigitCount in O(log n) steps.
- Space: O(log n) - for the string conversion.

### Comparison with the Direct Counting Approach

- The direct counting approach (walking through block by block) already runs in O(log n) time, since there are at most about 10-11 possible digit lengths for valid input sizes.
- Binary search here does not give a real performance advantage, because the search range (digit lengths 1 to 18) is already tiny. It is more of a conceptual exercise in recognizing the monotonic structure of the problem.
- Both approaches are correct and efficient. The direct counting method is simpler to write; the binary search version is useful to know if the interviewer specifically asks for a binary search formulation.