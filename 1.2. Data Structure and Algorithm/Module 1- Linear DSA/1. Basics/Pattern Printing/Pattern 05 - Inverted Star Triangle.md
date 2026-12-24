---
tags: [dsa, cpp, patterns, striver]
pattern: 5
---

# Pattern 5: Inverted Star Triangle

Part of [[Striver 22 Patterns - Index]]

## Problem

Print the pattern below for the given integer `n`. For `n = 3`, the pattern is:

```
***
**
*
```

## Logic Explanation

- This is Pattern 2 upside down.
- The outer loop goes down from `n` to 1.
- Row count `i` has `i` stars, so the first row has `n` stars and the last row has 1.

Two ways to think about the same pattern:
- Approach 1: Decrease the row count from `n` to `1` and print `row` stars.
- Approach 2: Increase the row count from `1` to `n` and print `n - row + 1` stars.

**Time complexity:** O(n^2), because the loops print about n x n items.
**Space complexity:** O(1), because no extra memory is used.

## Approach1 : Code (C++)

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern5(int n) {
        // Row count goes down: n, n-1, ..., 1
        for (int row = n; row >= 1; row--) {
            for (int col = 1; col <= row; col++) {
                cout << "*";
            }
            cout << endl;
        }
    }
};
```

## Dry Run
Sample input: `n = 3`. In the table, `_` stands for a space.

| row | stars printed (= row) | line printed |
|---|---|---|
| 3 | 3 | `***` |
| 2 | 2 | `**` |
| 1 | 1 | `*` |

**Final output:**
```
***
**
*
```

## Key Points to Remember

- Going down in the outer loop is the easy way to reverse a pattern.
- Do not forget `row--`, not `row++`.

## Approach2 : Code (C++)

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    void pattern5(int n) {
	for (int row = 1; row <= n; row++) {
            for (int col = n - row + 1; col >= 1; col--) {
                cout << "*";
            }
            cout << endl;
    }
};
```

---
Previous: [[Pattern 04 - Repeated Number Triangle]] | Next: [[Pattern 06 - Inverted Number Triangle]]
