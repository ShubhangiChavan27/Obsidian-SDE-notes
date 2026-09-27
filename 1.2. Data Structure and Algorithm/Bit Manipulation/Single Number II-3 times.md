## Problem

Given an integer array `nums` where every element appears three times except for one element that appears exactly once, find that single element.

Requirements:

- Time complexity: O(n)
- Space complexity: O(1) — no hash maps or extra arrays

**Example** Input: `nums = [2,2,3,2]` Output: `3`

## Logic Explanation

We cannot use extra space to count occurrences, so we use bit manipulation instead.

The idea is to track, for each bit position, how many times a 1 has appeared at that position, but only keep the ==count modulo 3.== A number that appears three times will always contribute a count that is a multiple of 3 at every bit position. So whatever count remains after removing all multiples of 3 must come from the number that appears only once.

We use two variables, `ones` and `twos`, that act as a small counter for each bit position:

- `ones` holds the bits that have appeared 1 time (mod 3)
- `twos` holds the bits that have appeared 2 times (mod 3)

For each number in the array, we update `ones` and `twos` using these rules:

1. `ones = (ones XOR currentNumber) AND (NOT twos)`
2. `twos = (twos XOR currentNumber) AND (NOT ones)`

The order matters, since the second line uses the already-updated value of `ones`.

Think of `ones` and `twos` together as a ==2-bit counter== for each bit position. As a bit is seen 0, 1, 2, then 3 times, the counter cycles through the states 00, 01, 10, and back to 00. The AND with the complement (`NOT`) is what resets the counter back to 00 once a bit has been seen three times, which keeps the space constant instead of letting any count grow without bound.

After processing every number in the array, `ones` holds exactly the bits of the number that appeared only once.

## Code (C++)

```cpp
#include <vector>
using namespace std;

int singleNumber(vector<int>& nums) {
    // ones tracks bits that have appeared 1 time (mod 3)
    // twos tracks bits that have appeared 2 times (mod 3)
    int ones = 0, twos = 0;

    for (int currentNumber : nums) {
        // Add currentNumber's bits into ones, but remove any bit
        // that is already in twos, since that bit has now appeared 3 times
        ones = (ones ^ currentNumber) & (~twos);

        // Add currentNumber's bits into twos, but remove any bit
        // that is already in the updated ones, since that bit has now appeared 3 times
        twos = (twos ^ currentNumber) & (~ones);
    }

    // ones now holds the bits of the number that appeared exactly once
    return ones;
}
```

`ones = (ones ^ currentNumber) & (~twos);`
`twos = (twos ^ currentNumber) & !ones;`
### Why?

`!` and `~` are completely different operators in C++:

|Operator|Meaning|Example|
|---|---|---|
|`!`|Logical NOT|`!5` → `0`|
|`~`|Bitwise NOT|`~010` → `...101`|

Here we're manipulating **individual bits**, so we need **bitwise NOT `~`**
## Trace Through Example

Input: `nums = [2, 2, 3, 2]`

|Step|currentNumber|ones (binary)|twos (binary)|
|---|---|---|---|
|Start|—|000|000|
|1|2 (010)|010|000|
|2|2 (010)|000|010|
|3|3 (011)|001|000|
|4|2 (010)|011|000|

Final `ones = 011` in binary, which equals `3` — the expected output.
## Complexity

- **Time:** O(n) — the array is scanned once
- **Space:** O(1) — only two integer variables are used, regardless of input size

