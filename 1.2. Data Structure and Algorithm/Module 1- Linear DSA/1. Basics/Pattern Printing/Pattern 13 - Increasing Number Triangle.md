---
tags: [dsa, cpp, patterns, striver]
pattern: 13
---

# Pattern 13: Increasing Number Triangle

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 4`, the pattern is:

```
1
2 3
4 5 6
7 8 9 10
```

## Logic Explanation
- Use one counter that keeps increasing and is never reset.
- Row `i` prints `i` numbers, taken from the counter.
- Print a space only between numbers, so there is no extra space at the end of the line.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern13(int n) {
        int counter = 1;   // one counter, shared by all rows
        for (int row = 1; row <= n; row++) {
            for (int col = 1; col <= row; col++) {
                if (col > 1) cout << " ";   // space only between numbers
                cout << counter;
                counter++;
            }
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 4`. In the table, `_` stands for a space.

| row | line printed | counter after the row |
|---|---|---|
| 1 | `1` | 2 |
| 2 | `2 3` | 4 |
| 3 | `4 5 6` | 7 |
| 4 | `7 8 9 10` | 11 |

**Final output:**
```
1
2 3
4 5 6
7 8 9 10
```

## Key Points to Remember
- The counter is declared outside both loops.
- Row `i` ends at the triangular number `i(i+1)/2`.

---
Previous: [[Pattern 12 - Number Crown]] | Next: [[Pattern 14 - Increasing Letter Triangle]]
