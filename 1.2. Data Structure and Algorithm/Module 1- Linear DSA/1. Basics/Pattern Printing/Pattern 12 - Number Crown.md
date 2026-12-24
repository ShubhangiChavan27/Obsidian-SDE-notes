---
tags: [dsa, cpp, patterns, striver]
pattern: 12
---

# Pattern 12: Number Crown

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
1    1
12  21
123321
```

## Logic Explanation
- Each row has three parts: left numbers, middle spaces, right numbers.
- Left part: 1 up to `row`. Right part: `row` down to 1.
- Middle spaces: `2 * (n - row)`. The gap shrinks as the row grows.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern12(int n) {
        for (int row = 1; row <= n; row++) {
            // Left part: 1 up to row
            for (int num = 1; num <= row; num++) cout << num;

            // Middle gap: shrinks as the row grows
            for (int s = 0; s < 2 * (n - row); s++) cout << " ";

            // Right part: row down to 1
            for (int num = row; num >= 1; num--) cout << num;
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 3`. In the table, `_` stands for a space.

| row | left part | gap spaces 2*(n-row) | right part | line printed |
|---|---|---|---|---|
| 1 | `1` | 4 | `1` | `1____1` |
| 2 | `12` | 2 | `21` | `12__21` |
| 3 | `123` | 0 | `321` | `123321` |

**Final output:**
```
1    1
12  21
123321
```

## Key Points to Remember
- Left and right parts are mirror images of each other.
- When `row == n`, the gap is 0.

---
Previous: [[Pattern 11 - Binary Number Triangle]] | Next: [[Pattern 13 - Increasing Number Triangle]]
