## Problem

Given `n` pairs of parentheses, generate all combinations of well-formed (valid) parentheses.

**Example 1:** `n = 3` gives `["((()))","(()())","(())()","()(())","()()()"]`

**Example 2:** `n = 1` gives `["()"]`

## Logic Explanation

A string is valid if two rules are always true:

1. We never use more than `n` opening brackets. So we add `(` only if `openCount < n`.
2. We never close a bracket that was not opened. So we add `)` only if `closeCount < openCount`.
If we follow these rules at every step, every string we build is valid. When both counts reach `n`, the string has length `2n` and is complete, so we save it.

**Why there is no `pop_back`:** `currentString` is passed **by value**. The expression `currentString + "("` creates a new string for the next call only. The current call still has its old string for the second choice.

## Code

```cpp
class Solution {
public:
    vector<string> generateParenthesis(int n) {
        vector<string> allCombinations;
        generateCombinations(allCombinations, n, 0, 0, "");
        return allCombinations;
    }

private:
    void generateCombinations(vector<string>& allCombinations,
                              int n,
                              int openCount,
                              int closeCount,
                              string currentString) {
        // Base case: all brackets are used, so the string is complete and valid
        if (openCount == n && closeCount == n) {
            allCombinations.push_back(currentString);
            return;
        }

        // Choice 1: add "(" if we still have opening brackets left
        if (openCount < n) {
            generateCombinations(allCombinations, n,
                                 openCount + 1, closeCount,
                                 currentString + "(");
        }

        // Choice 2: add ")" only if there is an open bracket waiting to be closed
        if (closeCount < openCount) {
            generateCombinations(allCombinations, n,
                                 openCount, closeCount + 1,
                                 currentString + ")");
        }
    }
};
```

### The Error

In both recursive calls, you pass only `"("` or `")"` as the string. You do not pass the old string together with the new character:

```cpp
generateParentheses(allCombinations, "(", openCount + 1, closeCount, n);   // wrong
generateParentheses(allCombinations, ")", openCount, closeCount + 1, n);   // wrong
```

Because of this, `currentString` is **reset** at every call. It forgets all the characters added before. At the end, you save a string with only one character.

```c++
generateParentheses(allCombinations, currentString + "(", openCount + 1, closeCount, n);
generateParentheses(allCombinations, currentString + ")", openCount, closeCount + 1, n);
```
## Naming Review

|Original name|Better name|Reason|
|---|---|---|
|`func`|`generateCombinations`|Says what the function does|
|`s`|`currentString`|Says what it holds|
|`open`|`openCount`|Count of `(` used so far|
|`close`|`closeCount`|Count of `)` used so far|
|`ans`|`allCombinations`|Says what the list contains|

## Dry Run

Input: `n = 2`

|Call|currentString|openCount|closeCount|Action|
|---|---|---|---|---|
|1|`""`|0|0|openCount < 2, add `(`|
|2|`"("`|1|0|openCount < 2, add `(`|
|3|`"(("`|2|0|openCount is 2, so no `(`. closeCount < openCount, add `)`|
|4|`"(()"`|2|1|closeCount < openCount, add `)`|
|5|`"(())"`|2|2|Both equal n, **save `"(())"`**|
|6|`"("`|1|0|Back here (old string is unchanged). closeCount < openCount, add `)`|
|7|`"()"`|1|1|openCount < 2, add `(`. The `)` choice is not allowed, because closeCount equals openCount|
|8|`"()("`|2|1|closeCount < openCount, add `)`|
|9|`"()()"`|2|2|Both equal n, **save `"()()"`**|
|10|`""`|0|0|Back at the start. `)` is not allowed, because closeCount equals openCount. Done|

Output: `["(())", "()()"]`

At call 1, the `)` choice is blocked. A string cannot start with `)`.

## Complexity

- **Time:** O(4^n / √n). The number of valid strings is the n-th Catalan number, and each string has length 2n.
- **Space:** O(n) for the recursion depth, not counting the output.

## Compare With Earlier Problems

|Problem|Undo step needed?|Reason|
|---|---|---|
|Subsets (78)|Yes, `pop_back()`|`currentSubset` is passed by reference|
|Subset Sums|No|`currentSum` is passed by value|
|Generate Parentheses (22)|No|`currentString` is passed by value|