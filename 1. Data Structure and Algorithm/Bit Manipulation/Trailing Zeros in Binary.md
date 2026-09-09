Trailing zeros = number of times N is divisible by 2 (i.e.EVEN)

---
## Problem

Given an integer N, find how many zeros appear at the end (right side) of its binary form.

**Example 1**

- Input: N = 12
- Binary of 12: `1100`
- Output: 2 (two trailing zeros)

**Example 2**

- Input: N = -56
- Output: 3

**Constraints**

- -10^6 <= N <= 10^6

## Logic Explanation

A trailing zero in binary means the number is exactly divisible by 2 at that step. So the approach is:

1. Keep dividing the number by 2 as long as it is exactly divisible by 2 (remainder is 0).
2. Each time this happens, increase a counter by 1.
3. Stop when the number is no longer divisible by 2, or when the number becomes 0.
4. The counter now holds the number of trailing zeros.

This also works for negative numbers, because in C++, when a negative number is exactly divisible by 2, the remainder is still 0.

Example walkthrough for N = -56:

- -56 % 2 == 0 → count = 1, number becomes -28
- -28 % 2 == 0 → count = 2, number becomes -14
- -14 % 2 == 0 → count = 3, number becomes -7
- -7 % 2 != 0 → loop stops

Final answer: 3, matching the expected output.

## Code

```cpp
class TrailingZero {
public:
    int solve(int number) {
        int trailingZeroCount = 0;

        // Keep dividing by 2 as long as the number is exactly divisible by 2
        while (number != 0 && number % 2 == 0) {
            trailingZeroCount += 1;   // found one more trailing zero
            number /= 2;              // remove that zero by dividing
        }

        return trailingZeroCount;
    }
};
```

## Time and Space Complexity

- Time Complexity: O(log N), since the loop runs once for each factor of 2 in the number.
- Space Complexity: O(1), no extra space used.

