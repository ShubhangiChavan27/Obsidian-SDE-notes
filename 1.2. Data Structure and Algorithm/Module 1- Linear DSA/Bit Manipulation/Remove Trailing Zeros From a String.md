## Problem

Given a positive integer `num` as a string, return it without trailing zeros, as a string.

**Example 1**

- Input: `num = "51230100"`
- Output: `"512301"`

**Example 2**

- Input: `num = "123"`
- Output: `"123"`

## What was wrong in the first attempt

- `num` is a `string`, so `num != 0`, `num % 2` and `num /= 2` do not compile. ==Arithmetic does not work on a string.==
- `% 2` checks if a number is even. Trailing zeros need a check for the character `'0'`, not for divisibility by 2.

## Logic Explanation

1. The number is a string, so we work with characters, not arithmetic.
2. Trailing zeros are the `'0'` characters at the end of the string.
3. Start a pointer `lastIndex` at the last character.
4. While the character at `lastIndex` is `'0'`, move the pointer one step left.
5. When we reach a character that is not `'0'`, stop. Everything from index 0 to `lastIndex` is the answer.
6. The input is a positive integer, so it always has a non-zero digit. The check `lastIndex > 0` is only a safety guard.

## Code (C++)

```cpp
class Solution {
public:
    string removeTrailingZeros(string num) {
        // Start from the last character of the string
        int lastIndex = num.size() - 1;

        // Move left while the current character is '0'
        while (lastIndex > 0 && num[lastIndex] == '0') {
            lastIndex--;
        }

        // Keep characters from index 0 up to lastIndex (inclusive)
        return num.substr(0, lastIndex + 1);
    }
};
```

## Dry Run

### Input: `num = "51230100"`

Indexes: `5(0) 1(1) 2(2) 3(3) 0(4) 1(5) 0(6) 0(7)`

|Step|lastIndex|num[lastIndex]|Action|
|---|---|---|---|
|Start|7|'0'|It is '0', move left|
|1|6|'0'|It is '0', move left|
|2|5|'1'|Not '0', stop|

- Final `lastIndex = 5`
- `num.substr(0, 6)` gives `"512301"`
- Output: `"512301"`

### Input: `num = "123"`

|Step|lastIndex|num[lastIndex]|Action|
|---|---|---|---|
|Start|2|'3'|Not '0', stop|

- `num.substr(0, 3)` gives `"123"`
- Output: `"123"`

## Complexity

- Time: O(n), where n is the length of the string. In the worst case we check each character once.
- Space: O(n) for the returned string. The extra variables use O(1) space.

## Alternative (using pop_back)

```cpp
class Solution {
public:
    string removeTrailingZeros(string num) {
        // Remove the last character while it is '0'
        while (num.back() == '0') {
            num.pop_back();
        }
        return num;
    }
};
```

This is shorter. It is safe here because the number is positive, so a non-zero digit always exists.

## Key Learning

- A number given as a string must be handled as characters.
- To remove trailing characters, move a pointer from the end, or use `pop_back()`.

**How it works:**

1. `lastIndex` starts at the last character of the string.
2. If that character is `'0'`, we move `lastIndex` one step to the left.
3. We repeat until the character is not `'0'`.
4. Now `lastIndex` points to the last useful digit. We keep everything from index 0 up to `lastIndex`.

**Example:** `num = "51230100"`

- The last useful digit is `'1'` at index 5.
- So `lastIndex = 5`.
- `num.substr(0, lastIndex + 1)` takes 6 characters, which gives `"512301"`.

**Why `lastIndex + 1`?** 
The second value in `substr(start, length)` is a ==length, not an index==. Index 5 means we need 6 characters (indexes 0 to 5).