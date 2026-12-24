---
tags: [dsa, cpp, patterns, striver]
pattern: 17
---

# Pattern 17: Alpha Hill

Part of [[Striver 22 Patterns - Index]]

## Problem
Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
  A  
 ABA 
ABCBA
```

## Logic Explanation
- Each row has `2i + 1` letters, with spaces on both sides like a pyramid.
- The letters go up to the middle (the peak) and then come down.
- Peak position (from 0) = `length / 2`. Before the peak, move the letter forward. After it, move the letter back.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Code (C++)
```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern17(int n) {
        for (int row = 0; row < n; row++) {
            int spaces = n - row - 1;
            int length = 2 * row + 1;   // letters in this row
            int middle = length / 2;    // position of the peak letter (from 0)

            for (int s = 0; s < spaces; s++) cout << " ";   // left spaces

            char letter = 'A';
            for (int col = 0; col < length; col++) {
                cout << letter;
                if (col < middle) letter++;   // going up to the peak
                else letter--;                // coming down from the peak
            }

            for (int s = 0; s < spaces; s++) cout << " ";   // right spaces
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 3`. In the table, `_` stands for a space.

| row | spaces each side | letters (2*row+1) | line printed |
|---|---|---|---|
| 0 | 2 | 1 | `__A__` |
| 1 | 1 | 3 | `_ABA_` |
| 2 | 0 | 5 | `ABCBA` |

**Final output:**
```
  A  
 ABA 
ABCBA
```

## Key Points to Remember
- This is a pyramid where the numbers are replaced by letters that go up and down.
- Peak position is `length / 2`, using integer division.

---
Previous: [[Pattern 16 - Alpha Ramp]] | Next: [[Pattern 18 - Alpha Triangle]]
