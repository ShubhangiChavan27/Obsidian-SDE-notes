---
tags: [dsa, cpp, patterns, striver]
pattern: 14
---

# Pattern 14: Increasing Letter Triangle

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 4`, the pattern is:

```
A
AB
ABC
ABCD
```

## Logic Explanation
- Row `i` (from 0) prints the letters from 'A' up to the letter at position `i`.
- A `char` can be used as a loop variable. `'A' + row` gives the letter at that position.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern14(int n) {
        for (int row = 0; row < n; row++) {
            // Print letters from 'A' up to the letter at position "row"
            for (char letter = 'A'; letter <= 'A' + row; letter++) {
                cout << letter;
            }
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 4`. In the table, `_` stands for a space.

| row | letters printed | line printed |
|---|---|---|
| 0 | A to A | `A` |
| 1 | A to B | `AB` |
| 2 | A to C | `ABC` |
| 3 | A to D | `ABCD` |

**Final output:**
```
A
AB
ABC
ABCD
```

## Key Points to Remember
- Be careful with the comparison `letter <= 'A' + row` (use `<=`, not `<`).

---
Previous: [[Pattern 13 - Increasing Number Triangle]] | Next: [[Pattern 15 - Reverse Letter Triangle]]
