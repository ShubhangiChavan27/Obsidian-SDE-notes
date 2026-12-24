---
tags: [dsa, cpp, patterns, striver]
pattern: 18
---

# Pattern 18: Alpha Triangle

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 4`, the pattern is:

```
D
CD
BCD
ABCD
```

## Logic Explanation
- Every row ends with the same letter: the `n`-th letter of the alphabet.
- Each next row starts one letter earlier, so the row grows by one letter.
- The first row has only the last letter, and the last row starts from 'A'.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern18(int n) {
        char lastLetter = 'A' + n - 1;   // every row ends with this letter
        for (int row = 0; row < n; row++) {
            // Each row starts one letter earlier than the previous row
            for (char letter = lastLetter - row; letter <= lastLetter; letter++) {
                cout << letter;
            }
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 4`. In the table, `_` stands for a space.

| row | starts at | ends at | line printed |
|---|---|---|---|
| 0 | D | D | `D` |
| 1 | C | D | `CD` |
| 2 | B | D | `BCD` |
| 3 | A | D | `ABCD` |

**Final output:**
```
D
CD
BCD
ABCD
```

## Key Points to Remember
- The end letter stays fixed. Only the start letter changes.

---
Previous: [[Pattern 17 - Alpha Hill]] | Next: [[Pattern 19 - Symmetric Void]]
