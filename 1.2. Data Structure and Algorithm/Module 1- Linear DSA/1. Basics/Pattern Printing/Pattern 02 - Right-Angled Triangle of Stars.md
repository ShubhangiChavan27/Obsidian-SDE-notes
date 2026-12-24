---
tags: [dsa, cpp, patterns, striver]
pattern: 2
---
Part of [[Striver 22 Patterns - Index]]

## Problem

Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
*
**
***
```

## Logic Explanation

- Row number `i` (starting from 1) has `i` stars.
- The outer loop runs from 1 to `n`.
- The inner loop runs from 1 to the current row number.
- The number of stars in each row equals the row number.
==🟢Row `i` → print `i` stars.==

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern2(int n) {
        // Row number starts at 1, so row 1 has 1 star, row 2 has 2 stars, ...
        for (int row = 1; row <= n; row++) {
            // Print as many stars as the row number
            for (int col = 1; col <= row; col++) {
                cout << "*";
            }
            cout << endl;
        }
    }
};

int main()
{
    int n = 0;
    cin >> n;

    Solution obj;
    obj.pattern2(n);

    return 0;
}

```

## Dry Run

Sample input: `n = 3`. In the table, `_` stands for a space.

| row | stars printed (= row) | line printed |
|---|---|---|
| 1 | 1 | `*` |
| 2 | 2 | `**` |
| 3 | 3 | `***` |

**Final output:**
```
*
**
***
```

## Key Points to Remember
- Starting the row at 1 makes the inner loop simple: `col <= row`.
- If you start the row at 0, use `col <= row` with stars `row + 1` carefully.

---
Previous: [[Pattern 01- Square of Stars]] | Next: [[Pattern 03 - Number Triangle]]
