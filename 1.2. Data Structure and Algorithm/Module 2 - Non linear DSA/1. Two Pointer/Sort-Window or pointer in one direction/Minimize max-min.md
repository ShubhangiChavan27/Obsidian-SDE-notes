#### Minimize max(A[i], B[j], C[k]) - min(A[i], B[j], C[k]) in Three Sorted Arrays

## Problem

Given three sorted arrays `A`, `B`, and `C` (sizes can be different), choose one element from each array: `A[i]`, `B[j]`, `C[k]`. Return the smallest possible value of:

```
max(A[i], B[j], C[k]) - min(A[i], B[j], C[k])
```

Example 1: `A = [1, 4, 5, 8, 10]`, `B = [6, 9, 15]`, `C = [2, 3, 6, 6]` 
Output: `1` (choose 5, 6, 6)

Example 2: `A = [5, 8, 10, 15]`, `B = [6, 9, 15, 78, 89]`, `C = [2, 3, 6, 6, 8, 8, 10]` Output: `1` (choose 10, 9, 10)

- Topics: Array, Two Pointers (three pointers), Sorting
- Asked in: Microsoft

## Brute Force (for understanding)

Try every triplet with three nested loops. This takes O(p * q * r) time, where `p`, `q`, `r` are the sizes of the arrays. It is too slow for large inputs.

## Logic Explanation (Three Pointers)

Use one pointer for each array: `i`, `j`, `k`, all starting at `0`.

At each step:

1. Take the three current elements: `a = A[i]`, `b = B[j]`, `c = C[k]`.
2. Find `minValue` and `maxValue` of these three.
3. Update the answer with `maxValue - minValue` if it is smaller.
4. Move the pointer of the array that has the **smallest** element forward by one.
5. Stop when any pointer goes outside its array.

### Why we move the smallest element

- The difference is `maxValue - minValue`. To make it smaller, we need to make `minValue` larger (or `maxValue` smaller).
- If we move a pointer of a larger element, the new element is the same or bigger, so `maxValue` can only stay the same or grow, and `minValue` stays the same. The difference cannot improve.
- So the only move that can help is to move the pointer of the smallest element. That element can never give a better answer with the current other two, so we can safely leave it behind.

### Why we can stop when one array ends

The smallest element must move forward, and if its array has no more elements, no new triplet can have a larger minimum. All remaining triplets would only be worse or equal. (Pointers of other arrays do not need to move, because the current smallest element is the one that limits us.)

### Ties

If two elements are equal and both are the smallest, move any one of them. The code below checks in the order A, then B, then C.

## Code (C++)

```cpp
class Solution {
public:
    int minimizeDifference(vector<int>& A, vector<int>& B, vector<int>& C) {
        // If any array is empty, no triplet can be made
        if (A.empty() || B.empty() || C.empty()) return -1;

        int i = 0, j = 0, k = 0;
        int sizeA = A.size();
        int sizeB = B.size();
        int sizeC = C.size();

        int minDifference = INT_MAX;   // best answer found so far

        while (i < sizeA && j < sizeB && k < sizeC) {
            int valueA = A[i];
            int valueB = B[j];
            int valueC = C[k];

            int smallest = min({valueA, valueB, valueC});
            int largest = max({valueA, valueB, valueC});

            // Update the best answer
            minDifference = min(minDifference, largest - smallest);

            // The difference can be 0 at best, so we can stop early
            if (minDifference == 0) break;

            // Move the pointer that points to the smallest value
            if (valueA == smallest) {
                i++;
            } else if (valueB == smallest) {
                j++;
            } else {
                k++;
            }
        }

        return minDifference;
    }
};
```

## Dry Run

Input: `A = [1, 4, 5, 8, 10]`, `B = [6, 9, 15]`, `C = [2, 3, 6, 6]`

Start: `i = 0`, `j = 0`, `k = 0`, `minDifference = INT_MAX`

|Step|i, j, k|A[i], B[j], C[k]|smallest|largest|largest - smallest|minDifference|Move|
|---|---|---|---|---|---|---|---|
|1|0, 0, 0|1, 6, 2|1|6|5|5|A is smallest, so i++|
|2|1, 0, 0|4, 6, 2|2|6|4|4|C is smallest, so k++|
|3|1, 0, 1|4, 6, 3|3|6|3|3|C is smallest, so k++|
|4|1, 0, 2|4, 6, 6|4|6|2|2|A is smallest, so i++|
|5|2, 0, 2|5, 6, 6|5|6|1|1|A is smallest, so i++|
|6|3, 0, 2|8, 6, 6|6|8|2|1|B and C tie, A is not smallest, check B first, so j++|
|7|3, 1, 2|8, 9, 6|6|9|3|1|C is smallest, so k++|
|8|3, 1, 3|8, 9, 6|6|9|3|1|C is smallest, so k++|

After step 8, `k = 4`, which is not less than `sizeC = 4`. The loop stops.

Result: `1` (from step 5, the triplet 5, 6, 6)

## Complexity

- Time: O(p + q + r), because each step moves one pointer forward, and no pointer moves back.
- Space: O(1).

## Key Takeaways

- Sorted arrays and "minimize a difference" is a sign for pointers that move forward.
- Always move the pointer of the **smallest** element. Moving any other pointer cannot make the difference smaller.
- Calculate the difference **before** moving a pointer.
- Check the bounds of all three pointers in the loop condition: `i < sizeA && j < sizeB && k < sizeC`.
- Use `min({a, b, c})` and `max({a, b, c})` to get the smallest and largest of three values in C++ (needs `#include <algorithm>`).
- Handle ties carefully: moving any one of the equal smallest elements is correct.