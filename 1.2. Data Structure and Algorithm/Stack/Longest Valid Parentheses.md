## Problem

Given a string containing only the characters `(` and `)`, return the length of the longest valid (well-formed) parentheses substring.

**Example 1:**

```
Input: s = "(()"
Output: 2
Explanation: The longest valid parentheses substring is "()".
```

**Example 2:**

```
Input: s = ")()())"
Output: 4
Explanation: The longest valid parentheses substring is "()()".
```

## Logic

This problem is trickier than checking simple validity, because we need the _length of the longest valid piece_, not just a true/false answer. A stack still works, but this time it ==stores **indices**, not characters.==

Key idea: keep a stack of indices that mark the position right before the start of a potential valid substring.

- Push `-1` onto the stack before starting. This acts as a base marker, so that if the very first characters form a valid substring, we still have something to subtract from.
- For each character in the string:
    - If it is `(`, push its index onto the stack. This index might later be matched by a `)`.
    - If it is `)`:
        - First, pop the stack. This removes the index of the `(` that this `)` is closing (or removes the last base marker).
        - If the stack is now empty, it means this `)` had nothing valid to match (an "unmatched" closing bracket). In that case, push the current index as a new base marker, since any valid substring after this point must start after this position.
        - If the stack is not empty, the top of the stack now holds the index right before the current valid substring. The length of the current valid substring is `currentIndex - stackTop`. Compare this to the best length seen so far and keep the larger one.

Walking through `"(()"`:

- Start: stack = [-1]
- i=0, `(` → push 0 → stack = [-1, 0]
- i=1, `(` → push 1 → stack = [-1, 0, 1]
- i=2, `)` → pop (removes 1) → stack = [-1, 0], not empty → length = 2 - 0 = 2 → best length = 2

Final answer: 2, which matches the expected output.

## Dry Run

Let's trace through a slightly longer example: `s = ")()())"`, where the expected output is 4.

|i|s[i]|Action|Stack after this step|maxLength|
|---|---|---|---|---|
|-|-|start|[-1]|0|
|0|`)`|pop (removes -1) → stack empty → push 0 as new base|[0]|0|
|1|`(`|push 1|[0, 1]|0|
|2|`)`|pop (removes 1) → stack not empty → length = 2 - 0 = 2 → update maxLength|[0]|2|
|3|`(`|push 3|[0, 3]|2|
|4|`)`|pop (removes 3) → stack not empty → length = 4 - 0 = 4 → update maxLength|[0]|4|
|5|`)`|pop (removes 0) → stack empty → push 5 as new base|[5]|4|

Final `maxLength = 4`, which matches the expected output. The longest valid substring is `"()()"`, found between index 1 and index 4.

## Code (C++)

```cpp
#include <stack>
#include <string>
#include <algorithm>
using namespace std;

int longestValidParentheses(string s) {
    stack<int> indices;   // stores indices; top marks the position just before a potential valid substring
    indices.push(-1);     // base marker, so the length formula works even from the very start
    int maxLength = 0;

    for (int i = 0; i < (int)s.size(); i++) {
        if (s[i] == '(') {
            // remember this index, it might be matched later
            indices.push(i);
        } else {
        // s[i] == ')' : try to match it with the most recent '(' or base marker
            indices.pop();

            if (indices.empty()) {
                // nothing to match this ')' with
                // it becomes the new base marker for future substrings
                indices.push(i);
            } else {
                // valid substring found, ending at i
                // its length is i minus the index just before it started
                int currentLength = i - indices.top();
                maxLength = max(maxLength, currentLength);
            }
        }
    }

    return maxLength;
}
```

## Complexity

- **Time:** O(n), where n is the length of the string. Each character is pushed and popped at most once.
- **Space:** O(n) in the worst case, if the string is made up entirely of `(` characters.