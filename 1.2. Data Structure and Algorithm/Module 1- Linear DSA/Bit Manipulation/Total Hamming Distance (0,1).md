## Problem Summary

Given an array of integers, find the sum of Hamming distances between every pair of numbers in the array.

The Hamming distance between two integers is the ==number of bit positions== where their binary representations ==differ==.

**Example** Input: nums = [4, 14, 2]          Output: 6

Explanation: 4 = 0100, 14 = 1110, 2 = 0010 
HammingDistance(4, 14) + HammingDistance(4, 2) + HammingDistance(14, 2) = 2 + 2 + 2 = 6

A brute force approach that checks every pair directly would take too long for large arrays, so we need a faster way to count.

---
## Key Idea (Bit Counting Approach)

Instead of comparing every pair of numbers directly, look at the problem one bit position at a time (bit 0, bit 1, bit 2, and so on, up to bit 31 for a 32-bit integer).

For one fixed bit position, every number in the array has exactly one of two states at that position: either the bit is 1 or the bit is 0.

Suppose out of `n` total numbers:

- `countOnes` numbers have a 1 at that bit position
- the remaining numbers have a 0 at that bit position

Since every number is either a 1 or a 0 at that position, the count of zeros can be found without a second pass through the array:

```
countZeros = n - countOnes
```

Every pair formed by picking one number from the =="has 1" group== and one number from the =="has 0" group== will differ at that bit position. Pairs where both numbers have a 1, or both have a 0, will not differ.

The number of differing pairs at this one bit position is:

```
countOnes * countZeros
```

Doing this for all 32 bit positions and adding up the results gives the total Hamming distance sum across all pairs. This works because a pair's Hamming distance is just the count of bit positions where it differs. Summing bit by bit still accounts for every pair, once for each bit position where that pair differs.

---

## Walkthrough with Example

For `nums = [4, 14, 2]`:

- 4 = 0100
- 14 = 1110
- 2 = 0010

Bit position 0 (value 1): no numbers have it set. countOnes = 0, countZeros = 3. Contribution = 0.

Bit position 1 (value 2): 14 and 2 have it set, 4 does not. countOnes = 2, countZeros = 1. Contribution = 2.

Bit position 2 (value 4): 4 and 14 have it set, 2 does not. countOnes = 2, countZeros = 1. Contribution = 2.

Bit position 3 (value 8): only 14 has it set. countOnes = 1, countZeros = 2. Contribution = 2.

Total = 0 + 2 + 2 + 2 = 6, which matches the expected output.

---

## C++ Code

```cpp
#include <vector>
using namespace std;

class Solution {
public:
    int totalHammingDistance(vector<int>& nums) {
        int n = nums.size();
        long long totalDistance = 0; // use long long to avoid overflow for large inputs

        // Check each of the 32 bit positions one at a time
        for (int bitPosition = 0; bitPosition < 32; bitPosition++) {
            int countOnes = 0;

            // Count how many numbers have a 1 at this bit position
            for (int num : nums) {
                // Shift the number right by bitPosition places,
                // then check the last bit using bitwise AND with 1
                if ((num >> bitPosition) & 1) {
                    countOnes++;
                }
            }

            int countZeros = n - countOnes;

            // Every pair of one "1" number and one "0" number
            // contributes exactly 1 to the Hamming distance at this bit
            totalDistance += (long long)countOnes * countZeros;
        }

        return (int)totalDistance;
    }
};
```

---

## Complexity

- Time complexity: O(n * 32), which simplifies to O(n)
- Space complexity: O(1), no extra data structures needed

---

## Practical Optimization: Limit Bit Positions to What Is Needed

The bit-counting approach above is already the optimal solution in terms of time complexity. There is no known way to solve this problem with a better complexity, since every bit of every number needs to be looked at least once.

However, there is a small practical improvement. Instead of always checking all 32 bit positions, we can check only up to the highest bit position that actually appears in the array. If all the numbers are small, this avoids looping through bit positions that contribute nothing.

```cpp
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    int totalHammingDistance(vector<int>& nums) {
        int n = nums.size();
        long long totalDistance = 0;

        // Find the maximum number in the array
        int maxNum = *max_element(nums.begin(), nums.end());

        // Find how many bit positions we actually need to check
        // (the highest set bit position in maxNum, plus 1)
        int bitsNeeded = 0;
        while (maxNum > 0) {
            bitsNeeded++;
            maxNum >>= 1;
        }

        // Only loop through the bit positions that matter
        for (int bitPosition = 0; bitPosition < bitsNeeded; bitPosition++) {
            int countOnes = 0;

            for (int num : nums) {
                if ((num >> bitPosition) & 1) {
                    countOnes++;
                }
            }

            int countZeros = n - countOnes;
            totalDistance += (long long)countOnes * countZeros;
        }

        return (int)totalDistance;
    }
};
```

**Why this helps:** If every number in the array is small, for example under 100, only about 7 bit positions are ever meaningfully set. Checking all 32 positions would mean looping through 25 extra positions that contribute nothing, since `countOnes` would be 0 there, and `0 * n = 0`. Finding `bitsNeeded` first avoids that wasted work.

This does not change the worst case time complexity, since a large number in the array can still require checking close to 32 bits. But on arrays with smaller numbers, this version does noticeably less work in practice.

---
