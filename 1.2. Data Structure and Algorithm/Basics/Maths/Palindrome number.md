## Problem:
Given an integer `x`, return true if `x` is a palindrome, and false otherwise.
## Idea

Instead of converting the number to a string, this solution reverses the number using math, then compares the reversed number to the original.

Key points:

- A ==negative number is never a palindrome, because of the minus sign==. The loop condition `x > 0` handles this: if `x` is negative or zero, the loop body never runs, `reverse` stays 0, and it will not equal a negative `original`, so the function correctly returns false.
- While reversing, the reversed value could become larger than what an `int` can hold. That is why `reverse` is declared as `long long`, and there is a check after every digit to make sure it has not gone past `INT_MAX` or below `INT_MIN`.

## Code

```cpp
class Solution {
public:
    bool isPalindrome(int x) {
        int original = x;
        long long reverse = 0;

        while (x > 0) {   // negative numbers are not palindromes
            int lastDigit = x % 10;
            reverse = (reverse * 10) + lastDigit;

            if (reverse > INT_MAX || reverse < INT_MIN) {
                return false;
            }

            x = x / 10;
        }

        if ((int)reverse == original) {
            return true;
        } else {
            return false;
        }
    }
};
```

## Walkthrough (example: x = 121)

|Step|x|lastDigit|reverse|
|---|---|---|---|
|1|121|1|1|
|2|12|2|12|
|3|1|1|121|

Loop ends when `x` becomes 0. `reverse` (121) equals `original` (121), so the function returns true.

## Complexity

- Time: O(d), where d is the number of digits in `x`
- Space: O(1)

## Notes to self

- `long long` is used for `reverse`, not `int`, because reversing a number close to `INT_MAX` can overflow a normal `int`.
- The overflow check happens inside the loop, right after updating `reverse`, so it catches the overflow as soon as it happens rather than after the whole number is built.
- This approach avoids converting to a string, which is why it counts as a math-based / O(1) space solution.