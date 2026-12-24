## Problem

You are given a 1-indexed array of integers `numbers` that is already sorted in non-decreasing order. Find two numbers that add up to a specific `target`.

Let these two numbers be `numbers[index1]` and `numbers[index2]`, where `1 <= index1 < index2 <= numbers.length`. Return `[index1, index2]`.

- The tests are made so that there is exactly one solution.
- You may not use the same element twice.
- Your solution must use only constant extra space.

**Example 1**

- Input: `numbers = [2,7,11,15]`, `target = 9`
- Output: `[1,2]`
- Explanation: The sum of 2 and 7 is 9, so `index1 = 1` and `index2 = 2`.
## Logic Explanation

The problem asks for constant extra space, so we cannot use a hash map like in [[1.2. Data Structure and Algorithm/Module 2 - Non linear DSA/2. Hashing/HashMap/Two Sum]]. Instead, we use the fact that the array is sorted, with the **two pointers** method.

1. Put one pointer at the start of the array (`leftIndex`) and one pointer at the end (`rightIndex`).
2. Calculate `currentSum = numbers[leftIndex] + numbers[rightIndex]`.
3. Compare `currentSum` with `target`:
    - If they are equal, we found the answer. Return the two indices, each plus 1 because the problem is 1-indexed.
    - If `currentSum` is smaller than `target`, we need a bigger sum. Move `leftIndex` one step right to get a bigger number.
    - If `currentSum` is bigger than `target`, we need a smaller sum. Move `rightIndex` one step left to get a smaller number.
4. Repeat while `leftIndex < rightIndex`.

> [!tip] Why we never miss the answer Suppose `currentSum` is smaller than `target`. The number at `leftIndex` paired with any number at or before `rightIndex` gives a sum that is not bigger than `currentSum`. So it is also smaller than `target`. This means `numbers[leftIndex]` cannot be part of the answer, and it is safe to skip it. The same reasoning works for `rightIndex` when the sum is too big.

## Code

```cpp
#include <vector>
using namespace std;

class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        // One pointer at the start and one pointer at the end
        int leftIndex = 0;
        int rightIndex = numbers.size() - 1;

        while (leftIndex < rightIndex) {
            int currentSum = numbers[leftIndex] + numbers[rightIndex];

            if (currentSum == target) {
                // The problem is 1-indexed, so add 1 to both indices
                return {leftIndex + 1, rightIndex + 1};
            } else if (currentSum < target) {
                // Sum is too small, so we need a bigger number on the left
                leftIndex++;
            } else {
                // Sum is too big, so we need a smaller number on the right
                rightIndex--;
            }
        }

        // The problem guarantees one solution, so we should not reach here
        return {};
    }
};
```

## Dry Run

**Input:** `numbers = [2,7,11,15]`, `target = 9`

|Step|leftIndex|rightIndex|currentSum|Action|
|---|---|---|---|---|
|1|0|3|2 + 15 = 17|17 is bigger than 9, so move `rightIndex` left|
|2|0|2|2 + 11 = 13|13 is bigger than 9, so move `rightIndex` left|
|3|0|1|2 + 7 = 9|Equal to the target, so return `[1, 2]`|

**Input:** `numbers = [1,2,4,7]`, `target = 6`

|Step|leftIndex|rightIndex|currentSum|Action|
|---|---|---|---|---|
|1|0|3|1 + 7 = 8|Too big, so move `rightIndex` left|
|2|0|2|1 + 4 = 5|Too small, so move `leftIndex` right|
|3|1|2|2 + 4 = 6|Equal to the target, so return `[2, 3]`|

## Complexity

|Type|Value|Reason|
|---|---|---|
|Time|O(n)|Each step moves one pointer, and the two pointers meet after at most n steps|
|Space|O(1)|We only use two integer variables and one sum variable|

## Notes

- This solution works because the array is sorted. For an unsorted array, use the hash map method from [[1.2. Data Structure and Algorithm/Module 2 - Non linear DSA/2. Hashing/HashMap/Two Sum]].
- ==Negative numbers and repeated numbers== work correctly with this method.
- Do not forget to add 1 to both indices before you return them.
- Another option is binary search: for each number, search for `target - number`. It takes O(n log n) time, so two pointers is better.