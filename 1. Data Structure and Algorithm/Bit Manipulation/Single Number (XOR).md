## Problem

Given an array where every element appears twice except for one, find that single element.

**Input:** nums = [4, 1, 2, 1, 2]                     **Output:** 4

## Logic

This solution uses the XOR operator. Two facts about XOR make it work:

1. `a ^ a = 0` (a number XORed with itself gives 0)
2. `a ^ 0 = a` (a number XORed with 0 stays the same)

XOR is also commutative and associative, so the order of the numbers does not matter. This means if every number in the array is XORed together, every pair cancels out to 0, and only the single element remains at the end.

## Dry Run

Starting value: single = 0

|Step|input[i]|Operation|Binary|single (decimal)|
|---|---|---|---|---|
|1|4|0 ^ 4|000 ^ 100 = 100|4|
|2|1|4 ^ 1|100 ^ 001 = 101|5|
|3|2|5 ^ 2|101 ^ 010 = 111|7|
|4|1|7 ^ 1|111 ^ 001 = 110|6|
|5|2|6 ^ 2|110 ^ 010 = 100|4|

Final value of single is 4, which matches the expected output.

The two 1s cancel each other out, and the two 2s cancel each other out. Only the 4 has no pair, so it remains.

## Code with Comments

```cpp
class SingleElement {
public:
    int find(vector<int> input) {
        int n = input.size();
        int single = 0;  // will hold the result after all XOR operations

        // XOR every element together
        // pairs of equal numbers cancel out to 0
        // the number without a pair remains at the end
        for (int i = 0; i < n; i++) {
            single ^= input[i];
        }

        return single;
    }
};
```

## Complexity

- Time: O(n) — one pass through the array
- Space: O(1) — only one extra variable is used