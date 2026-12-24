---
tags: [dsa, cpp, patterns, striver]
pattern: 16
---

# Pattern 16: Alpha Ramp

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 4`, the pattern is:

```
A
BB
CCC
DDDD
```

## Logic Explanation
- Row `i` (from 0) uses one letter only: `'A' + i`.
- That letter is printed `i + 1` times.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern16(int n) {
        for (int row = 0; row < n; row++) {
            char letter = 'A' + row;   // the letter for this row
            // Print that letter (row + 1) times
            for (int col = 0; col <= row; col++) {
                cout << letter;
            }
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 4`. In the table, `_` stands for a space.

| row | letter | times printed | line printed |
|---|---|---|---|
| 0 | A | 1 | `A` |
| 1 | B | 2 | `BB` |
| 2 | C | 3 | `CCC` |
| 3 | D | 4 | `DDDD` |

**Final output:**
```
A
BB
CCC
DDDD
```

## Key Points to Remember
- Letter is fixed for a row, so create it once before the inner loop.

---
Previous: [[Pattern 15 - Reverse Letter Triangle]] | Next: [[Pattern 17 - Alpha Hill]]
