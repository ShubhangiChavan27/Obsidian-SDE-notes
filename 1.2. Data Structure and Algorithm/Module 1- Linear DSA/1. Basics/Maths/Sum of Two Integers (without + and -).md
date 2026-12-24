## Problem

Given two integers `a` and `b`, return their sum without using the operators `+` and `-`.

## Logic Explanation

We can add two numbers using bit operations, in the same way we add by hand in binary.

When we add two bits:

- The **sum bit** (without carry) is the XOR of the two bits: `a ^ b`
- The **carry bit** is the AND of the two bits, moved one position to the left: `(a & b) << 1`

Example: `1 + 1 = 10` in binary. The sum bit is `0` and the carry is `1`, moved one place left.

Steps:

1. Calculate the sum without carry: `a ^ b`
2. Calculate the carry: `(a & b) << 1`
3. Now we must add the carry to the partial sum. So we repeat steps 1 and 2, using the partial sum as the new `a` and the carry as the new `b`.
4. Stop when the carry is 0. The partial sum is the final answer.

Note for C++: shifting a negative signed number to the left is not safe. So we use `unsigned int` for the calculation and convert back to `int` at the end. This also handles negative numbers correctly, because of two's complement.

## Code (C++)

```cpp
class Solution {
public:
    int getSum(int a, int b) {
        // Use unsigned types so that left shift is always safe
        unsigned int partialSum = a;
        unsigned int carry = b;

        // Repeat until there is no carry left
        while (carry != 0) {
            // Bits that produce a carry, moved one position left
            unsigned int newCarry = (partialSum & carry) << 1;

            // Add the bits without considering the carry
            partialSum = partialSum ^ carry;

            // The new carry must be added in the next round
            carry = newCarry;
        }

        // Convert back to signed integer
        return (int)partialSum;
    }
};
```

## Dry Run

Input: `a = 2`, `b = 3`

In binary: `a = 010`, `b = 011`

|Step|partialSum|carry|newCarry = (partialSum & carry) << 1|New partialSum = partialSum ^ carry|
|---|---|---|---|---|
|Start|010|011|||
|Round 1|010|011|(010 & 011) = 010, shifted left = 100|010 ^ 011 = 001|
|After round 1|001|100|||
|Round 2|001|100|(001 & 100) = 000, shifted left = 000|001 ^ 100 = 101|
|After round 2|101|000|||

Now `carry = 0`, so the loop stops.

Result: `partialSum = 101` in binary = **5**

This matches the expected output.

## Complexity

- **Time:** O(1). The loop runs at most 32 times, because an `int` has 32 bits.
- **Space:** O(1). We use only a few variables.

## Key Points to Remember

- XOR gives the sum without carry.
- AND followed by a left shift gives the carry.
- Repeat until the carry becomes 0.
- In C++, use `unsigned int` to avoid problems with negative numbers.