---
tags: [dsa, cpp, patterns, striver]
pattern: 15
---

# Pattern 15: Reverse Letter Triangle

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 4`, the pattern is:

```
ABCD
ABC
AB
A
```

## Logic Explanation
- This is the letter version of Pattern 6.
- Row count goes down from `n` to 1.
- A row with count `r` prints `r` letters, starting from 'A'.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern15(int n) {
        // Row count goes down: n, n-1, ..., 1
        for (int row = n; row >= 1; row--) {
            // Print "row" letters, starting from 'A'
            for (char letter = 'A'; letter < 'A' + row; letter++) {
                cout << letter;
            }
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 4`. In the table, `_` stands for a space.

| row | letters printed | line printed |
|---|---|---|
| 4 | A to D | `ABCD` |
| 3 | A to C | `ABC` |
| 2 | A to B | `AB` |
| 1 | A to A | `A` |

**Final output:**
```
ABCD
ABC
AB
A
```

## Key Points to Remember
- Use `<` in this pattern: `letter < 'A' + row` prints exactly `row` letters.

---
Previous: [[Pattern 14 - Increasing Letter Triangle]] | Next: [[Pattern 16 - Alpha Ramp]]
