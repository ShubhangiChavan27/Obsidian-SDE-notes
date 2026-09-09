## Problem

Given an array of positive and negative numbers, arrange them so that every positive number is followed by a negative number and vice versa, while keeping the original order of appearance among numbers of the same sign.

The counts of positive and negative numbers do not need to be equal. Whichever group has extra numbers left over should appear at the end of the array, in their original order.

## Original Code (had a bug)

```cpp
class Alternate {
public:
    vector<int> sort(vector<int> input) {
        int n = input.size();
        vector<int> output;
        for (int i = 0; i < n; i++) {
            if (input[i] < 0) output.push_back(input[i]);
            else output.push_back(input[i + 1]);
        }
        return output;
    }
};
```

**Issues with this code:**

- When `i` is the last index and `input[i]` is positive, `input[i + 1]` reads past the end of the array. This is undefined behavior and can crash the program.
- The logic does not actually rearrange the array into alternating order.

## Solution 1: Using Extra Space

Separate the positive and negative numbers into two lists, keeping their original order, then merge them one at a time.

```cpp
#include <vector>
using namespace std;

class Alternate {
public:
    vector<int> sort(vector<int> input) {
        vector<int> positives;
        vector<int> negatives;

        for (int i = 0; i < input.size(); i++) {
            if (input[i] >= 0) {
                positives.push_back(input[i]);
            } else {
                negatives.push_back(input[i]);
            }
        }

        vector<int> output;
        int i = 0, j = 0;

        while (i < positives.size() && j < negatives.size()) {
            output.push_back(positives[i]);
            output.push_back(negatives[j]);
            i++;
            j++;
        }

        while (i < positives.size()) {
            output.push_back(positives[i]);
            i++;
        }

        while (j < negatives.size()) {
            output.push_back(negatives[j]);
            j++;
        }

        return output;
    }
};
```

**Why it works:**    [[Loop variable retain value]]

- Positive numbers keep their relative order because they are only appended to `positives` while scanning left to right.
- The same applies to negative numbers.
- The main loop alternates one number from each list, producing the alternating pattern.
- Leftover numbers from the longer list are appended at the end.

**Time and space:** Runs in time proportional to the size of the array. Uses extra space for the two temporary lists.

## Solution 2: In-Place (No Extra Lists)

This version rearranges the array using a small amount of extra space, by rotating a block of elements whenever a number is found in the wrong position.

**Idea:**

- Walk through the array once.
- At each position, check if the sign of the current number matches the expected sign at that position (positive numbers should sit at even index 0, 2, 4, and negative numbers should sit at odd index 1, 3, 5).
- If a number is out of place, remember its index.
- Keep scanning until a number of the opposite sign is found.
- When found, shift the block of elements between the two positions using a right rotation, placing the numbers next to each other correctly.

```cpp
#include <vector>
using namespace std;

class Alternate {
public:
    // Shifts elements between positions m and n one step to the right,
    // and moves the element that was at position n into position m.
    void rightRotate(vector<int>& arr, int m, int n) {
        int value = arr[n];
        for (int i = n; i > m; i--) {
            arr[i] = arr[i - 1];
        }
        arr[m] = value;
    }

    vector<int> sort(vector<int> input) {
        int n = input.size();
        int outOfPlace = -1;

        for (int index = 0; index < n; index++) {
            // If a misplaced element is waiting, check if the current
            // element has the opposite sign, so the two can be paired.
            if (outOfPlace >= 0) {
                bool currentIsNegative = input[index] < 0;
                bool waitingIsNegative = input[outOfPlace] < 0;

                if (currentIsNegative != waitingIsNegative) {
                    rightRotate(input, outOfPlace, index);

                    if (index - outOfPlace >= 2) {
                        outOfPlace += 2;
                    } else {
                        outOfPlace = -1;
                    }
                }
            }

            // If there is no pending misplaced element, check if the
            // element at the current index is in the correct position.
            if (outOfPlace == -1) {
                bool shouldBePositive = (index % 2 == 0);
                bool isPositive = input[index] >= 0;

                if (isPositive != shouldBePositive) {
                    outOfPlace = index;
                }
            }
        }

        return input;
    }
};
```

**Trade-off:** Uses much less extra memory than Solution 1, but the right rotation step can shift many elements when a misplaced number is far from its pairing partner. In the worst case, this makes the running time worse than Solution 1, which always runs in time proportional to the array size.

## Example

Input: `1, 2, -3, -4, 5, 6, -7, 8, 9`

- Positives: `1, 2, 5, 6, 8, 9`
- Negatives: `-3, -4, -7`

Both solutions produce:

`1, -3, 2, -4, 5, -7, 6, 8, 9`

The extra positive numbers (`6, 8, 9`) appear at the end, in their original order, since there were more positive numbers than negative ones.

## Suggested Vault Location

Errors > Logic > ==Array Rearrangement== (or alongside existing Vector Initialization notes, since this also touches vector usage and index bounds)