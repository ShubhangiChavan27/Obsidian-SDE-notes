---
tags: [dsa, cpp, patterns, striver]
pattern: 9
---

# Pattern 9: Star Diamond

Part of [[Striver 22 Patterns - Index]]

## Problem

Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
  *  
 *** 
*****
*****
 *** 
  *  
```

## Logic Explanation

- The diamond is a pyramid (Pattern 7) on top and an inverted pyramid (Pattern 8) below it.
- Run the two loops one after the other.
- The total number of rows is `2n`.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern9(int n) {
        // Top half: star pyramid
        for (int row = 0; row < n; row++) {
            int spaces = n - row - 1;
            int stars = 2 * row + 1;
            for (int s = 0; s < spaces; s++) cout << " ";
            for (int s = 0; s < stars; s++) cout << "*";
            for (int s = 0; s < spaces; s++) cout << " ";
            cout << endl;
        }
        // Bottom half: inverted star pyramid
        for (int row = 0; row < n; row++) {
            int spaces = row;
            int stars = 2 * (n - row) - 1;
            for (int s = 0; s < spaces; s++) cout << " ";
            for (int s = 0; s < stars; s++) cout << "*";
            for (int s = 0; s < spaces; s++) cout << " ";
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 3`. In the table, `_` stands for a space.

| half | row | spaces each side | stars | line printed |
|---|---|---|---|---|
| top | 0 | 2 | 1 | `__*__` |
| top | 1 | 1 | 3 | `_***_` |
| top | 2 | 0 | 5 | `*****` |
| bottom | 0 | 0 | 5 | `*****` |
| bottom | 1 | 1 | 3 | `_***_` |
| bottom | 2 | 2 | 1 | `__*__` |

**Final output:**
```
  *  
 *** 
*****
*****
 *** 
  *  
```

## Key Points to Remember
- You can also call Pattern 7 and Pattern 8 functions one after the other, if both are written in the class.
- The middle line of the pyramid appears twice (the last line of the top and the first line of the bottom).

---
Previous: [[Pattern 08 - Inverted Star Pyramid]] | Next: [[Pattern 10 - Half Diamond]]
