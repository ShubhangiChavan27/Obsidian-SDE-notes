---
tags: [dsa, cpp, patterns, striver]
pattern: 3
---

# Pattern 3: Number Triangle

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
1
12
123
```

## Logic Explanation

- Row number `i` prints the numbers 1, 2, ..., i.
- The inner loop variable is the number itself, so print it directly.
- There is no space between the numbers.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern3(int n) {
        for (int row = 1; row <= n; row++) {
            // Print the numbers from 1 up to the row number
            for (int col = 1; col <= row; col++) {
                cout << col;
            }
            cout << endl;
        }
    }
};
```

## Dry Run

Sample input: `n = 3`. In the table, `_` stands for a space.

| row | numbers printed | line printed |
|---|---|---|
| 1 | 1 to 1 | `1` |
| 2 | 1 to 2 | `12` |
| 3 | 1 to 3 | `123` |

**Final output:**
```
1
12
123
```

## Key Points to Remember

- Print the number, not a star. Do not add a space unless the problem shows it.

---
Previous: [[Pattern 02 - Right-Angled Triangle of Stars]] | Next: [[Pattern 04 - Repeated Number Triangle]]
