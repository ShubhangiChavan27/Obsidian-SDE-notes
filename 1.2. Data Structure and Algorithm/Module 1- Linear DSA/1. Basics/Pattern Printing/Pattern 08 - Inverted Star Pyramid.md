---
tags: [dsa, cpp, patterns, striver]
pattern: 8
---

# Pattern 8: Inverted Star Pyramid

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
*****
 *** 
  *  
```

## Logic Explanation

- This is Pattern 7 upside down.
- In row `i` (from 0): spaces on each side = `i`, stars = `2(n - i) - 1`.
- The first row is the widest, with `2n - 1` stars.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern8(int n) {
        for (int row = 0; row < n; row++) {
            int spaces = row;                 // spaces on each side grow
            int stars = 2 * (n - row) - 1;    // stars shrink by 2 each row

            for (int s = 0; s < spaces; s++) cout << " ";   // left spaces
            for (int s = 0; s < stars; s++) cout << "*";    // stars
            for (int s = 0; s < spaces; s++) cout << " ";   // right spaces
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 3`. In the table, `_` stands for a space.

| row | spaces each side (row) | stars (2*(n-row)-1) | line printed |
|---|---|---|---|
| 0 | 0 | 5 | `*****` |
| 1 | 1 | 3 | `_***_` |
| 2 | 2 | 1 | `__*__` |

**Final output:**
```
*****
 *** 
  *  
```

## Key Points to Remember
- Spaces grow by 1 and stars shrink by 2 in every row.

---
Previous: [[Pattern 07 - Star Pyramid]] | Next: [[Pattern 09 - Star Diamond]]
