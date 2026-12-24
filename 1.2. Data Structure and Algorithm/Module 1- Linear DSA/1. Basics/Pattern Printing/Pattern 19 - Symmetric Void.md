---
tags: [dsa, cpp, patterns, striver]
pattern: 19
---

# Pattern 19: Symmetric Void

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
******
**  **
*    *
*    *
**  **
******
```

## Logic Explanation
- The pattern has two halves, each with `n` rows.
- Top half: stars on each side = `n - row`, middle gap = `2 * row`.
- Bottom half: stars on each side = `row + 1`, middle gap = `2 * (n - row - 1)`.
- The bottom half is the top half in reverse order.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern19(int n) {
        // Top half: stars shrink, middle gap grows
        for (int row = 0; row < n; row++) {
            int stars = n - row;     // stars on each side
            int gap = 2 * row;       // spaces in the middle
            for (int s = 0; s < stars; s++) cout << "*";
            for (int s = 0; s < gap; s++) cout << " ";
            for (int s = 0; s < stars; s++) cout << "*";
            cout << endl;
        }
        // Bottom half: stars grow, middle gap shrinks
        for (int row = 0; row < n; row++) {
            int stars = row + 1;
            int gap = 2 * (n - row - 1);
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

| half | row | stars each side | middle gap | line printed |
|---|---|---|---|---|
| top | 0 | 3 | 0 | `******` |
| top | 1 | 2 | 2 | `**__**` |
| top | 2 | 1 | 4 | `*____*` |
| bottom | 0 | 1 | 4 | `*____*` |
| bottom | 1 | 2 | 2 | `**__**` |
| bottom | 2 | 3 | 0 | `******` |

**Final output:**
```
******
**  **
*    *
*    *
**  **
******
```

## Key Points to Remember
- Write the top half first, then the bottom half. Do not try to do both in one loop at the beginning.
- The two halves are mirror images of each other.

---
Previous: [[Pattern 18 - Alpha Triangle]] | Next: [[Pattern 20 - Symmetric Butterfly]]
