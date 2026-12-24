---
tags: [dsa, cpp, patterns, striver]
pattern: 6
---
# Pattern 6: Inverted Number Triangle

Part of [[Striver 22 Patterns - Index]]

## Problem

Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
123
12
1
```

## Logic Explanation

- This is Pattern 3 upside down.
- The outer loop goes down from `n` to 1.
- Each row prints the numbers from 1 up to the row count.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern6(int n) {
        // Row count goes down: n, n-1, ..., 1
        for (int row = n; row >= 1; row--) {
            // Each row prints the numbers from 1 up to the row count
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
| 3 | 1 to 3 | `123` |
| 2 | 1 to 2 | `12` |
| 1 | 1 to 1 | `1` |

**Final output:**
```
123
12
1
```

## Key Points to Remember

- Same as Pattern 3, only the outer loop runs in the reverse direction.

---
Previous: [[Pattern 05 - Inverted Star Triangle]] | Next: [[Pattern 07 - Star Pyramid]]
