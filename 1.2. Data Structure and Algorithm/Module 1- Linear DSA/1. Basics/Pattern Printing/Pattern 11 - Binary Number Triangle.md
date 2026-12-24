---
tags: [dsa, cpp, patterns, striver]
pattern: 11
---

# Pattern 11: Binary Number Triangle

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 4`, the pattern is:

```
1
01
101
0101
```

## Logic Explanation
- Row `i` (from 0) has `i + 1` digits, and the digits alternate between 1 and 0.
- Even rows start with 1, odd rows start with 0.
- Use one variable `digit` and flip it after each print: `digit = 1 - digit`.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern11(int n) {
        for (int row = 0; row < n; row++) {
            // Even rows start with 1, odd rows start with 0
            int digit = (row % 2 == 0) ? 1 : 0;
            for (int col = 0; col <= row; col++) {
                cout << digit;
                digit = 1 - digit;   // flip 1 -> 0 and 0 -> 1
            }
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 4`. In the table, `_` stands for a space.

| row | first digit | line printed |
|---|---|---|
| 0 | 1 | `1` |
| 1 | 0 | `01` |
| 2 | 1 | `101` |
| 3 | 0 | `0101` |

**Final output:**
```
1
01
101
0101
```

## Key Points to Remember
- The flip `digit = 1 - digit` avoids an if/else.
- The first digit of the row depends on whether the row is even or odd.

---
Previous: [[Pattern 10 - Half Diamond]] | Next: [[Pattern 12 - Number Crown]]
