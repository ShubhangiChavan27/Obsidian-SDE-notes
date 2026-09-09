## Problem

Given a string that contains an unsigned integer written in decimal form, return the number of `1` bits in its binary representation (its Hamming weight).

**Example** Input: `s = "11"` (decimal, meaning the unsigned integer 11) Output: `3` (since 11 in binary is 1011, which has three `1` bits)

## Why stoul, not stoi

- `stoi(s)` parses the string as a **signed** `int`. If the decimal value is larger than `INT_MAX` (2147483647), it throws an `out_of_range` exception.
- `stoul(s)` parses the string as an **unsigned long**, matching the "unsigned integer" requirement of the problem and supporting a much larger range of values safely.
- Using an unsigned type also keeps the bit operations clean, since there is no sign bit to worry about.

So the correct parsing line is:

```cpp
unsigned long number = stoul(s);
```

## Logic Explanation

Once `number` holds the correct unsigned value, we count its set bits using **Brian Kernighan's algorithm**. #algorithm

The key fact is: `number & (number - 1)` always clears the lowest set bit of `number` (the rightmost `1`), leaving all other bits unchanged.

Example: if `number = 1011` in binary, `number - 1 = 1010` `number & (number - 1) = 1011 & 1010 = 1010`

The lowest `1` bit is removed. Repeating this operation removes one set bit each time, so the number of repetitions needed before `number` becomes 0 equals the count of `1` bits.

## Code (C++)

```cpp
#include <string>
using namespace std;

class HammingWeight {
public:
    int solve(string s) {
        // Parse the string as an unsigned decimal integer
        unsigned long number = stoul(s);
        int weight = 0;

        // Each iteration clears the lowest set bit of number
        while (number != 0) {
            number = number & (number - 1);
            weight++;
        }

        return weight;
    }
};
```

## Trace Through Example

Input: `s = "11"` (unsigned integer 11, binary 1011)

|Step|number (binary)|number - 1 (binary)|number & (number-1)|weight|
|---|---|---|---|---|
|Start|1011|—|—|0|
|1|1011|1010|1010|1|
|2|1010|1001|1000|2|
|3|1000|0111|0000|3|
|4|0000|— loop ends —|—|3|

Final `weight = 3`, matching the expected output.

## Complexity

- **Time:** O(k), where k is the number of set bits (bounded by the number of bits in the integer type)
- **Space:** O(1), only two variables used

## Related Note

This is a companion case to the earlier Hamming Weight problem where the input string was a **binary** representation (e.g. `"1011"` directly meaning the bits). In that case, the fix was `stoi(s, nullptr, 2)`. Here the string is a **decimal** representation of an unsigned integer, so the fix is `stoul(s)`. The two situations look similar but need different parsing.