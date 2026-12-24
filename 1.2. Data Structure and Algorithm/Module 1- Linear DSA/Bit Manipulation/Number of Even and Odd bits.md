## Problem

You are given a positive integer `n`.

Let `even` be the count of even indices (0-indexed) in the binary representation of `n` where the bit value is 1. 
Let `odd` be the count of odd indices (0-indexed) in the binary representation of `n` where the bit value is 1.

Return an array `[even, odd]`.

**Example 1:** Input: n = 17 Output: [2, 0]

**Example 2:** Input: n = 2 Output: [0, 1]

**Constraints:** 1 <= n <= 1000

## Logic Explanation

Binary indexing here starts from the least significant bit (rightmost bit), which is index 0.

Step 1: Look at 17 in binary: `10001` Reading from the right, the indices are:

- index 0 -> 1
- index 1 -> 0
- index 2 -> 0
- index 3 -> 0
- index 4 -> 1

Bits with value 1 are at index 0 and index 4. Both are even indices, so `even = 2`, `odd = 0`. This matches Example 1.

Step 2: To solve this in code, go through the bits one at a time from the least significant bit upward:

1. Check the current lowest bit using `n & 1`.
2. If it is 1, add it to `even` or `odd` depending on the current index's parity.
3. Shift `n` right by 1 (`n >>= 1`) to move to the next bit.
4. Increase the index counter by 1.
5. Repeat until `n` becomes 0.

### Walkthrough with Input 1 (n = 17)

|Step|n (binary)|Current bit|Index|Action|
|---|---|---|---|---|
|1|10001|1|0|even index, even = 1|
|2|01000|0|1|no change|
|3|00100|0|2|no change|
|4|00010|0|3|no change|
|5|00001|1|4|even index, even = 2|
|6|00000|-|-|loop ends|

Result: [2, 0]

### Walkthrough with Input 2 (n = 2)

|Step|n (binary)|Current bit|Index|Action|
|---|---|---|---|---|
|1|10|0|0|no change|
|2|01|1|1|odd index, odd = 1|
|3|00|-|-|loop ends|

Result: [0, 1]

## Code (C++)

```cpp
#include <vector>
using namespace std;

vector<int> evenOddBitCount(int n) {
    int evenCount = 0;
    int oddCount = 0;
    int currentIndex = 0;

    while (n > 0) {
        int currentBit = n & 1; // extract the lowest bit

        if (currentBit == 1) {
            if (currentIndex % 2 == 0) {
                evenCount++;
            } else {
                oddCount++;
            }
        }

        n >>= 1;        // move to the next bit
        currentIndex++; // track the bit position
    }

    return {evenCount, oddCount};
}
```

## Time and Space Complexity

- Time Complexity: O(log n), since we process one bit at a time until n becomes 0.
- Space Complexity: O(1), aside from the small fixed-size result array.

## Bug: Result Never Added to Output Vector

Original Code  [[Type of Vector]]

```cpp
class EvenOddBit {
public:
    vector<int> solve(int N) {
        int evenCount = 0;
        int oddCount = 0;
        int index = 0;
        vector<int> output;

        while (N > 0) {
            int digit = N & 1; // Extract last digit

            if (digit == 1) {
                if (index % 2 == 0) evenCount++;
                else oddCount++;
            }
            N = N >> 1; // Check the next digit
            index++;
        }

        return output;
    }
};
```

### What Went Wrong

The loop correctly computes `evenCount` and `oddCount`, bit by bit. But `output` is declared as an empty vector and is never given any values before the function returns it.

Counting the bits is only half the task — the computed counts also need to be placed into the vector that gets returned. Since this step is missing, `solve` always returns an empty vector, no matter what `N` is.

### Corrected Code

```cpp
class EvenOddBit {
public:
    vector<int> solve(int N) {
        int evenCount = 0;
        int oddCount = 0;
        int index = 0;
        vector<int> output;

        while (N > 0) {
            int digit = N & 1; // extract the last bit

            if (digit == 1) {
                if (index % 2 == 0) evenCount++;
                else oddCount++;
            }
            N = N >> 1; // move to the next bit
            index++;
        }

        // Place the final counts into the output vector before returning
        output.push_back(evenCount);
        output.push_back(oddCount);

        return output;
    }
};
```

### Rule to Remember

When building a result inside a container (vector, array, map, and so on), double-check that the final values are actually inserted into that container before it is returned. It is easy to compute the right answer in local variables and then forget the last step of transferring them into the object you actually hand back.