---
tags: [dsa, cpp, patterns, striver, index]
---

# Striver 22 Patterns - Index

## All Notes
| No. | Note                                            |
| --- | ----------------------------------------------- |
| 1   | [[Pattern 01- Square of Stars]]                 |
| 2   | [[Pattern 02 - Right-Angled Triangle of Stars]] |
| 3   | [[Pattern 03 - Number Triangle]]                |
| 4   | [[Pattern 04 - Repeated Number Triangle]]       |
| 5   | [[Pattern 05 - Inverted Star Triangle]]         |
| 6   | [[Pattern 06 - Inverted Number Triangle]]       |
| 7   | [[Pattern 07 - Star Pyramid]]                   |
| 8   | [[Pattern 08 - Inverted Star Pyramid]]          |
| 9   | [[Pattern 09 - Star Diamond]]                   |
| 10  | [[Pattern 10 - Half Diamond]]                   |
| 11  | [[Pattern 11 - Binary Number Triangle]]         |
| 12  | [[Pattern 12 - Number Crown]]                   |
| 13  | [[Pattern 13 - Increasing Number Triangle]]     |
| 14  | [[Pattern 14 - Increasing Letter Triangle]]     |
| 15  | [[Pattern 15 - Reverse Letter Triangle]]        |
| 16  | [[Pattern 16 - Alpha Ramp]]                     |
| 17  | [[Pattern 17 - Alpha Hill]]                     |
| 18  | [[Pattern 18 - Alpha Triangle]]                 |
| 19  | [[Pattern 19 - Symmetric Void]]                 |
| 20  | [[Pattern 20 - Symmetric Butterfly]]            |
| 21  | [[Pattern 21 - Hollow Rectangle]]               |
| 22  | [[Pattern 22 - Number Square]]                  |

## Common Idea
- The **outer loop** controls the rows.
- The **inner loops** print spaces, stars, numbers or letters in each row.
- For every pattern, ask two questions:
  1. How many items are printed in row `i`?
  2. What is the value of each item?

## Common Formulas
| Need | Formula |
|------|---------|
| Rows of a diamond or butterfly | `2n - 1` |
| Stars growing then shrinking | `row <= n ? row : 2n - row` |
| Pyramid spaces (row from 0) | `n - row - 1` |
| Pyramid stars (row from 0) | `2 * row + 1` |
| Letter at position i | `'A' + i` |
| Flip between 0 and 1 | `x = 1 - x` |

## Driver Code
Put all 22 functions inside the `Solution` class (they are in each note), then use this `main` to test any pattern.

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

class Solution {
public:
    // ... pattern1 to pattern22 go here ...
};

int main() {
    int patternNumber, n;
    cout << "Enter pattern number (1 to 22): ";
    cin >> patternNumber;
    cout << "Enter n: ";
    cin >> n;

    Solution obj;
    switch (patternNumber) {
        case 1: obj.pattern1(n); break;
        case 2: obj.pattern2(n); break;
        case 3: obj.pattern3(n); break;
        case 4: obj.pattern4(n); break;
        case 5: obj.pattern5(n); break;
        case 6: obj.pattern6(n); break;
        case 7: obj.pattern7(n); break;
        case 8: obj.pattern8(n); break;
        case 9: obj.pattern9(n); break;
        case 10: obj.pattern10(n); break;
        case 11: obj.pattern11(n); break;
        case 12: obj.pattern12(n); break;
        case 13: obj.pattern13(n); break;
        case 14: obj.pattern14(n); break;
        case 15: obj.pattern15(n); break;
        case 16: obj.pattern16(n); break;
        case 17: obj.pattern17(n); break;
        case 18: obj.pattern18(n); break;
        case 19: obj.pattern19(n); break;
        case 20: obj.pattern20(n); break;
        case 21: obj.pattern21(n); break;
        case 22: obj.pattern22(n); break;
        default: cout << "Invalid pattern number" << endl;
    }
    return 0;
}
```
