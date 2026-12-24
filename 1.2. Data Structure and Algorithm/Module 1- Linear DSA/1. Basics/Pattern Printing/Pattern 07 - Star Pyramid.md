---
tags: [dsa, cpp, patterns, striver]
pattern: 7
---

# Pattern 7: Star Pyramid

Part of [[Striver 22 Patterns - Index]]

## Problem

Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
  *  
 *** 
*****
```

## Logic Explanation

- Use row numbers from 0 to `n - 1`.
- In row `i`: spaces on each side = `n - i - 1`, stars = `2i + 1`.
- Print left spaces, then stars, then right spaces.
- The right spaces are needed when a judge compares the full line.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern7(int n) {
        for (int row = 0; row < n; row++) {
            int spaces = n - row - 1;   // spaces on each side
            int stars = 2 * row + 1;    // stars grow by 2 each row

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

| row | spaces each side (n-row-1) | stars (2*row+1) | line printed |
|---|---|---|---|
| 0 | 2 | 1 | `__*__` |
| 1 | 1 | 3 | `_***_` |
| 2 | 0 | 5 | `*****` |

**Final output:**
```
  *  
 *** 
*****
```

## Key Points to Remember
- Count spaces carefully: they are `n - row - 1`, not `n - row`.
- The star count is always odd.

---
Previous: [[Pattern 06 - Inverted Number Triangle]] | Next: [[Pattern 08 - Inverted Star Pyramid]]
