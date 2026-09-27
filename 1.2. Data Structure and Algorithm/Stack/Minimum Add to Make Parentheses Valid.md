## Problem

A parentheses string is valid if:

- it is empty, or
- it is `AB` where `A` and `B` are both valid, or
- it is `(A)` where `A` is valid.

You are given a string `s` made only of `(` and `)`. In one move, you can insert a single parenthesis anywhere in the string. Return the minimum number of insertions needed to make `s` valid.

**Example 1:**

```
Input: s = "())"
Output: 1
```

**Example 2:**

```
Input: s = "((("
Output: 3
```

## Logic

Unlike the earlier problems, we do not need to know _where_ to insert anything, only _how many_ insertions are needed. Because of this, a ==full stack is not required.== We can track just a count of unmatched opening brackets.

Keep two counters as we scan the string from left to right:

- `unmatchedOpen`: how many `(` characters are currently waiting for a matching `)`.
- `moves`: how many insertions we have already decided are necessary.

For each character:

- If it is `(`, increase `unmatchedOpen` by 1. This bracket is now waiting to be closed.
- If it is `)`:
    - If `unmatchedOpen` is greater than 0, this `)` closes one of the waiting `(` characters, so decrease `unmatchedOpen` by 1.
    - If `unmatchedOpen` is 0, there is no `(` for this `)` to close. This `)` is unmatched, so we would need to insert a `(` before it. Increase `moves` by 1.

After scanning the whole string, any `(` characters still left in `unmatchedOpen` have no matching `)`. Each of these needs a `)` inserted after it, so we add `unmatchedOpen` to `moves` at the end.

The final value of `moves` is the answer.

## Dry Run

Let's trace through `s = "()))(("`, where the expected output is 4.

|i|s[i]|Action|unmatchedOpen|moves|
|---|---|---|---|---|
|-|-|start|0|0|
|0|`(`|unmatchedOpen++|1|0|
|1|`)`|unmatchedOpen > 0, so unmatchedOpen--|0|0|
|2|`)`|unmatchedOpen == 0, so moves++|0|1|
|3|`)`|unmatchedOpen == 0, so moves++|0|2|
|4|`(`|unmatchedOpen++|1|2|
|5|`(`|unmatchedOpen++|2|2|
|-|-|end of string: add remaining unmatchedOpen to moves|2|2 + 2 = 4|

Final `moves = 4`, which matches the expected output.

## Code (C++)

```cpp
#include <string>
using namespace std;

int minAddToMakeValid(string s) {
    int unmatchedOpen = 0;   // count of '(' still waiting for a matching ')'
    int moves = 0;           // count of insertions needed so far

    for (int i = 0; i < (int)s.size(); i++) {
        if (s[i] == '(') {
            // this '(' is now waiting to be matched
            unmatchedOpen++;
        } else {
            // s[i] == ')'
            if (unmatchedOpen > 0) {
                // this ')' matches one of the waiting '(' characters
                unmatchedOpen--;
            } else {
                // no '(' available to match; we would need to insert one
                moves++;
            }
        }
    }

    // any '(' left unmatched at the end needs a ')' inserted for it
    moves += unmatchedOpen;

    return moves;
}
```

## Complexity

- **Time:** O(n), where n is the length of the string. Each character is examined once.
- **Space:** O(1), only two counters are used, no stack is needed.