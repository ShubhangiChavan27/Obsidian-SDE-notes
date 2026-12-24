---
tags: [dsa, cpp, patterns, striver]
pattern: 4
---

# Pattern 4: Repeated Number Triangle

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
1
22
333
```

## Logic Explanation

- Row number `i` prints the value `i`, repeated `i` times.
- The value printed does not change inside a row, so print the row variable.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern4(int n) {
        for (int row = 1; row <= n; row++) {
            // Print the row number itself, "row" times
            for (int col = 1; col <= row; col++) {
                cout << row;
            }
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 3`. In the table, `_` stands for a space.

| row | number printed | times | line printed |
|---|---|---|---|
| 1 | 1 | 1 | `1` |
| 2 | 2 | 2 | `22` |
| 3 | 3 | 3 | `333` |

**Final output:**
```
1
22
333
```

## Key Points to Remember
- The same value is printed in a whole row, so no extra variable is needed.

---
Previous: [[Pattern 03 - Number Triangle]] | Next: [[Pattern 05 - Inverted Star Triangle]]
