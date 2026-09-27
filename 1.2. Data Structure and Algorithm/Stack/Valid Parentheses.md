## Problem

Given a string `s` containing only the characters `(`, `)`, `{`, `}`, `[`, `]`, determine whether the string is valid.

A string is valid if:

1. Every opening bracket is closed by a bracket of the same type.
2. Brackets close in the correct order.
3. Every closing bracket has a matching opening bracket.

**Example:** Input `"()"` gives Output `true`.

## Logic

The main idea is to use a stack.

- Read the string one character at a time.
- When the character is an opening bracket (`(`, `{`, `[`), push it onto the stack. This means "this bracket is waiting to be closed."
- When the character is a closing bracket (`)`, `}`, `]`), check the top of the stack:
    - If the stack is empty, there is nothing to match this closing bracket with, so the string is invalid.
    - If the top of the stack is the matching opening bracket, remove it from the stack (it has now been closed correctly).
    - If the top of the stack is a different bracket, the order is wrong, so the string is invalid.
- After reading the whole string, if the stack is empty, every opening bracket was matched and closed, so the string is valid. If the stack still has items left, some opening bracket was never closed, so the string is invalid.

Two points from the handwritten draft needed a fix:

- The draft never checks whether the stack is empty after the loop finishes. Without this check, a string like `"("` would wrongly be marked valid, because the loop simply ends without noticing the unclosed bracket.
- The draft has no `return true` statement for the valid case.

## Code (C++)

```cpp
#include <stack>
#include <string>
using namespace std;

bool isValid(string s) {
    stack<char> openBrackets;   // holds opening brackets that are waiting to be closed

    for (int i = 0; i < s.size(); i++) {
        char currentChar = s[i];

        if (currentChar == '(' || currentChar == '{' || currentChar == '[') {
            // opening bracket: remember it for later
            openBrackets.push(currentChar);
        } else {
            // closing bracket: it must match the most recent opening bracket

            if (openBrackets.empty()) {
                // closing bracket with nothing to match
                return false;
            }

            char lastOpened = openBrackets.top();

            if (currentChar == ')' && lastOpened != '(') {
                return false;
            }
            if (currentChar == ']' && lastOpened != '[') {
                return false;
            }
            if (currentChar == '}' && lastOpened != '{') {
                return false;
            }

            // match found, remove it from the stack
            openBrackets.pop();
        }
    }

    // valid only if every opening bracket was matched and closed
    return openBrackets.empty();
}
```

## Complexity

- **Time:** O(n), where n is the length of the string. Each character is processed once.
- **Space:** O(n) in the worst case, if the string is made up entirely of opening brackets.