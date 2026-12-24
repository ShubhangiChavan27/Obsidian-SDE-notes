---
tags: [dsa, cpp, patterns, striver]
pattern: 10
---

# Pattern 10: Half Diamond

Part of [[Striver 22 Patterns - Index]]

## Problem

Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
*
**
***
**
*
```

## Logic Explanation

- The total number of rows is `2n - 1`.
- For row `r` (from 1): stars = `r` when `r <= n`, otherwise `2n - r`.
- The stars grow to `n` in the middle row, then shrink.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern10(int n) {
        // Total rows = 2n - 1
        for (int row = 1; row <= 2 * n - 1; row++) {
            // Stars grow up to n, then shrink
            int stars = (row <= n) ? row : 2 * n - row;
            for (int col = 0; col < stars; col++) {
                cout << "*";
            }
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 3`. In the table, `_` stands for a space.

| row | row <= n ? | stars | line printed |
|---|---|---|---|
| 1 | yes | 1 | `*` |
| 2 | yes | 2 | `**` |
| 3 | yes | 3 | `***` |
| 4 | no | 2 | `**` |
| 5 | no | 1 | `*` |

**Final output:**
```
*
**
***
**
*
```

## Key Points to Remember
- The same row count `2n - 1` is used in Patterns 10 and 20.
- The formula `row <= n ? row : 2n - row` is useful in many problems.

---
Previous: [[Pattern 09 - Star Diamond]] | Next: [[Pattern 11 - Binary Number Triangle]]
