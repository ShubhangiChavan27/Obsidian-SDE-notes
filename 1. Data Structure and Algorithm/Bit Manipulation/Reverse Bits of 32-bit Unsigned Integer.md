## Problem Statement

Given a 32-bit unsigned integer, reverse its bits and return the resulting unsigned integer.

**Example 1**

- Input: 00000010100101000001111010011100 (which is 43261596)
- Output: 964176192 (binary: 00111001011110000010100101000000)

**Example 2**

- Input: 11111111111111111111111111111101
- Output: 3221225471

**Constraint:** The input is always a binary string of length 32.

## Logic Explanation

The idea is to build the answer one bit at a time, taking bits from the end of the input and placing them at the front of the result.

Steps:

1. Start with `result = 0`.
2. Repeat 32 times (once for each bit in the number):
    - Shift ==`result`== one position to the ==left==. This opens up space for the next bit.
    - Look at the last bit of `n` using `n & 1`, and add it into `result`.
    - Shift ==`n`== one position to the ==right==, so the next bit becomes the last bit.
3. After 32 rounds, `result` holds all the bits of `n` in reverse order.

A simple way to picture this: imagine reading 32 people one by one from the back of a line, and placing each person at the front of a new line. Once everyone has moved, the new line is the exact reverse of the old one.

## Code (C++)

```cpp
#include <cstdint>

uint32_t reverseBits(uint32_t n) {
    uint32_t result = 0; // holds the reversed bits, built one bit at a time

    for (int i = 0; i < 32; i++) {
        result <<= 1;          // shift left to make space for the new bit
        result |= (n & 1);     // copy the last bit of n into result
        n >>= 1;                // drop the last bit of n, move to the next one
    }

    return result;
}
```

## Dry Run (using 8 bits for a simpler example)

Suppose `n = 00000101` (which is 5 in decimal).

|Step|n before shift|last bit taken|result after step|
|---|---|---|---|
|1|00000101|1|00000001|
|2|00000010|0|00000010|
|3|00000001|1|00000101|
|4-8|00000000|0|10100000|

Final result: `10100000`, which is the reverse of `00000101`. The same process, repeated 32 times, works for the full 32-bit number.

## Verifying the Given Examples

- Input `00000010100101000001111010011100` is decimal `43261596`. Reversing the bit pattern gives `00111001011110000010100101000000`, which equals `964176192`. This matches Output 1.
- Input `11111111111111111111111111111101` reverses to a number equal to `3221225471`. This matches Output 2.

## Complexity

- **Time:** O(32) which is O(1), since the number of bits is always fixed at 32.
- **Space:** O(1), only a few variables are used.

## Common Mistake: Reading the Input Wrong

A natural first attempt looks like this:

```cpp
class ReverseBits {
public:
    uint32_t solve(string n) {
        uint32_t number = stoi(n);   // BUG: wrong conversion
        uint32_t reversenum = 0;

        for (int i = 0; i < 32; i++) {
            reversenum <<= 1;
            reversenum |= (number & 1);
            number >>= 1;
        }
        return reversenum;
    }
};
```

**Why this is wrong:**

- ==`stoi(n)` reads the string as a normal **decimal** number, not as binar==y digits. For `"00000010100101000001111010011100"`, it treats this as the decimal value `10100101000001111010011100`, which is not what we want at all.
- For Input 2 (`"1111...101"`), that decimal value is far too large to fit in an `int`. This causes `stoi` to throw an `out_of_range` error and crash the program.

**The fix:** Use ==`stoul==(n, nullptr, 2)` instead of `stoi(n)`.

- The third argument, `2`, tells the function to read the string in ==**base 2** (binary),== so each character is treated as a bit, not a decimal digit.
- `stoul` returns an `unsigned long`, which is large enough to safely hold any 32-bit value, avoiding the overflow crash.

```cpp
class ReverseBits {
public:
    uint32_t solve(string n) {
        uint32_t number = stoul(n, nullptr, 2); // correctly parses n as binary
        uint32_t reversenum = 0;

        //Left shift reversenum & right shift number to get last digit
        for (int i = 0; i < 32; i++) {
            reversenum <<= 1;           // left shift by 1
            reversenum |= (number & 1); // set bit
            number >>= 1;               // right shift by 1
        }
        return reversenum;
    }
};
```

## Common Mistake: Wrong Function Signature

If the test harness (`main.cpp`) calls `solve` with a `string`, but the header defines it to take a `uint32_t`, the compiler will fail with an error like:

```
error: no matching function for call to 'ReverseBits::solve(std::string&)'
note: candidate: 'uint32_t ReverseBits::solve(uint32_t)'
```

This means the function signature does not match what the caller expects. The fix is to declare `solve` to accept a `string`, and do the conversion to `uint32_t` **inside** the function body using `stoul(n, nullptr, 2)`:

```cpp
class ReverseBits {
public:
    uint32_t solve(string n) {                    // accepts a string, matching main.cpp's call
        uint32_t number = stoul(n, nullptr, 2);   // parses the binary string into a number
        uint32_t reversenum = 0;                  // holds the reversed bits, built one bit at a time

        for (int i = 0; i < 32; i++) {
            reversenum <<= 1;            // left shift by 1, makes space for new bit
            reversenum |= (number & 1);  // set bit, copies last bit of number
            number >>= 1;                // right shift by 1, moves to next bit
        }
        return reversenum;
    }
};
```

## Optional Faster Approach (for repeated calls)

If this function is called many times, a faster method splits the 32-bit number into four 8-bit chunks, reverses each chunk using a precomputed lookup table, then rearranges the chunks. This turns each call into a few table lookups instead of a 32-step loop.

## Related

- [[Bit Manipulation Patterns]]
- [[Number of 1 Bits]]