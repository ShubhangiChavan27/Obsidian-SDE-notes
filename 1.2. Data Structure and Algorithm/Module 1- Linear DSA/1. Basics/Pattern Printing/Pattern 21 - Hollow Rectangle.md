---
tags: [dsa, cpp, patterns, striver]
pattern: 21
---

# Pattern 21: Hollow Rectangle

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 4`, the pattern is:

```
****
*  *
*  *
****
```

## Logic Explanation
- Think of the pattern as an `n x n` grid, and decide for each cell.
- If the cell is on the border (first row, last row, first column, last column), print a star.
- Otherwise print a space.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern21(int n) {
        for (int row = 0; row < n; row++) {
            for (int col = 0; col < n; col++) {
                // Border cells: first row, last row, first column, last column
                if (row == 0 || row == n - 1 || col == 0 || col == n - 1) {
                    cout << "*";
                } else {
                    cout << " ";
                }
            }
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 4`. In the table, `_` stands for a space.

| row | type | line printed |
|---|---|---|
| 0 | border row | `****` |
| 1 | middle row (only first and last column) | `*__*` |
| 2 | middle row (only first and last column) | `*__*` |
| 3 | border row | `****` |

**Final output:**
```
****
*  *
*  *
****
```

## Key Points to Remember
- This is a good example of an if/else inside the inner loop.
- For `n = 1` the pattern is a single star.

---
Previous: [[Pattern 20 - Symmetric Butterfly]] | Next: [[Pattern 22 - Number Square]]
