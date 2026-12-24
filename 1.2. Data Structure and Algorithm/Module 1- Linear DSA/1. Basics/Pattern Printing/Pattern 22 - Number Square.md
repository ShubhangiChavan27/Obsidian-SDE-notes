---
tags: [dsa, cpp, patterns, striver]
pattern: 22
---

# Pattern 22: Number Square

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
33333
32223
32123
32223
33333
```

## Logic Explanation
- The size of the square is `2n - 1`.
- For each cell, find its distance from the four borders: top, bottom, left, right.
- The smallest distance tells how deep the cell is. The number printed is `n - smallest distance`.
- The outer ring prints `n`, and the centre prints 1.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern22(int n) {
        int size = 2 * n - 1;   // the square is size x size
        for (int row = 0; row < size; row++) {
            for (int col = 0; col < size; col++) {
                // Distance from each of the four borders
                int top = row;
                int left = col;
                int bottom = size - 1 - row;
                int right = size - 1 - col;

                // The nearest border decides the number
                int distance = min(min(top, bottom), min(left, right));
                cout << n - distance;
            }
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 3`. In the table, `_` stands for a space.

| row | distance to nearest border, for each column | line printed (n - distance) |
|---|---|---|
| 0 | `0 0 0 0 0` | `33333` |
| 1 | `0 1 1 1 0` | `32223` |
| 2 | `0 1 2 1 0` | `32123` |
| 3 | `0 1 1 1 0` | `32223` |
| 4 | `0 0 0 0 0` | `33333` |

**Final output:**
```
33333
32223
32123
32223
33333
```

## Key Points to Remember
- This one uses the 'distance from the border' idea. It works for many grid problems.
- Numbers are printed without spaces, so it looks correct only when `n <= 9`.

---
Previous: [[Pattern 21 - Hollow Rectangle]] | Next: -
