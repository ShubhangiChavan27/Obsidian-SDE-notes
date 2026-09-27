## Problem

Check if a number has bits in an alternate pattern (bits keep switching between 0 and 1).

**Input 1:** 10 **Output 1:** true **Explanation:** 10 in binary is 1010, which alternates between 1 and 0.

**Input 2:** 12 **Output 2:** false **Explanation:** 12 in binary is 1100, which does not alternate.

**Constraints:** 1 <= N <= 10^9

## Logic Explanation

The idea is to compare the number with a right-shifted version of itself.

Step 1: Shift the number right by 1 position. This moves every bit one place to the right.

Step 2: Take XOR of the original number and the shifted number.

- XOR gives 1 when two bits are different, and 0 when they are the same.
- If the original number has alternating bits, then every bit is different from its neighbour. So XOR with the shifted version will produce a number made entirely of 1s (something like 1111...1).

Step 3: Check if the XOR result is made entirely of 1s.

- A number made entirely of 1s, when you add 1 to it, becomes a power of 2 (for example, 1111 + 1 = 10000).
- A well-known trick is: a number `x` is made entirely of 1s if `x & (x + 1) == 0`.

If this final check passes, the original number had an alternating bit pattern.

### If bits alternate:

```
101010
010101
------
111111
```

All `1`s → passes the final test.

### Walkthrough with Input 1 (N = 10)

- 10 in binary: 1010
- 10 shifted right by 1: 0101
- XOR of 1010 and 0101: 1111
- Check: 1111 & (1111 + 1) = 1111 & 10000 = 0
- Result: true

### Walkthrough with Input 2 (N = 12)

- 12 in binary: 1100
- 12 shifted right by 1: 0110
- XOR of 1100 and 0110: 1010
- Check: 1010 & (1010 + 1) = 1010 & 1011 = 1010 (not zero)
- Result: false

## Code (C++)

```cpp
#include <iostream>
using namespace std;

bool hasAlternateBits(int number) {
    // Step 1: shift the number right by 1 bit
    int shiftedNumber = number >> 1;

    // Step 2: XOR the original number with the shifted number
    // If bits alternate, every bit position will differ, giving all 1s
    int xorResult = number ^ shiftedNumber;

    // Step 3: check if xorResult is made entirely of 1s
    // A number made entirely of 1s satisfies: value & (value + 1) == 0
    return (xorResult & (xorResult + 1)) == 0;
}

int main() {
    int number;
    cin >> number;

    if (hasAlternateBits(number)) {
        cout << "true" << endl;
    } else {
        cout << "false" << endl;
    }

    return 0;
}
```


The fix is to force the `&` operation to run first, using explicit parentheses:

```cpp
return ((xorResult & (xorResult + 1)) == 0);
```

Whenever mixing bitwise operators (`&`, `|`, `^`) with comparison operators (`==`, `!=`, `<`, `>`), always wrap the bitwise part in its own parentheses. C++ evaluates comparisons before bitwise operators, which is the opposite of what most people expect from reading the expression left to right. [[Operator Precedence]]


## Time and Space Complexity

- Time Complexity: O(1), since the number of bits in a 32-bit integer is fixed.
- Space Complexity: O(1), no extra data structures used.