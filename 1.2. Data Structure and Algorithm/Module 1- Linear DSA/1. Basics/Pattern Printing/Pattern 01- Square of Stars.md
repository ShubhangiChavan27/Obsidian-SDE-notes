## Problem

Given an integer `n`, print an `n x n` square made of `*` characters.

For `n = 5`:

```
*****
*****
*****
*****
*****
```
Part of [[Striver 22 Patterns - Index]]
## Logic Explanation

- The pattern has `n` rows, and each row has `n` stars.
- The outer loop controls the **rows**. It runs `n` times.
- The inner loop controls the **columns**. For every row, it prints `n` stars.
- After the inner loop finishes, print a new line to move to the next row.
- Do not print a space between the stars. The expected output has none.

**Time complexity:** O(n²), because we print n × n characters.  
**Space complexity:** O(1), because we use no extra memory.

## Code (C++)

```cpp
#include <iostream>

class Solution {
public:
    void pattern1(int n) {
        // Outer loop: one iteration for each row
        for (int row = 0; row < n; row++) {

            // Inner loop: print n stars in the current row
            for (int col = 0; col < n; col++) {
                std::cout << "*";   // no space after the star
            }

            // Move to the next line after each row
            std::cout << std::endl;
        }
    }
};
```

## Dry Run

Sample input: `n = 3`

|Step|row|col|Action|Output so far|
|---|---|---|---|---|
|1|0|0|print `*`|`*`|
|2|0|1|print `*`|`**`|
|3|0|2|print `*`|`***`|
|4|0|(loop ends)|print new line|`***` and a new line|
|5|1|0|print `*`|`*`|
|6|1|1|print `*`|`**`|
|7|1|2|print `*`|`***`|
|8|1|(loop ends)|print new line|`***` and a new line|
|9|2|0|print `*`|`*`|
|10|2|1|print `*`|`**`|
|11|2|2|print `*`|`***`|
|12|2|(loop ends)|print new line|`***` and a new line|
|13|3|-|`row < n` is false, so the outer loop stops|done|

**Final output:**

```
***
***
***
```

## Key Points to Remember

- Rows are handled by the outer loop, and columns by the inner loop.
- Check the expected output carefully for spaces. `"* "` and `"*"` give different results.
- The `main` function in your code is only for testing. On most platforms you only write the function inside the `Solution` class.

