---
tags: [dsa, cpp, patterns, striver]
pattern: 20
---

# Pattern 20: Symmetric Butterfly

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
*    *
**  **
******
**  **
*    *
```

## Logic Explanation
- The total number of rows is `2n - 1`.
- Stars on each side: `r` for `r <= n`, otherwise `2n - r`.
- Middle gap = `2 * (n - stars)`. The widest row (the middle one) has no gap.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern20(int n) {
        // Total rows = 2n - 1
        for (int row = 1; row <= 2 * n - 1; row++) {
            int stars = (row <= n) ? row : 2 * n - row;   // stars on each side
            int gap = 2 * (n - stars);                    // spaces in the middle

            for (int s = 0; s < stars; s++) cout << "*";
            for (int s = 0; s < gap; s++) cout << " ";
            for (int s = 0; s < stars; s++) cout << "*";
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 3`. In the table, `_` stands for a space.

| row | stars each side | middle gap | line printed |
|---|---|---|---|
| 1 | 1 | 4 | `*____*` |
| 2 | 2 | 2 | `**__**` |
| 3 | 3 | 0 | `******` |
| 4 | 2 | 2 | `**__**` |
| 5 | 1 | 4 | `*____*` |

**Final output:**
```
*    *
**  **
******
**  **
*    *
```

## Key Points to Remember
- Patterns 10 and 20 have the same star counts. Pattern 20 adds the gap and the mirrored right side.

---
Previous: [[Pattern 19 - Symmetric Void]] | Next: [[Pattern 21 - Hollow Rectangle]]
