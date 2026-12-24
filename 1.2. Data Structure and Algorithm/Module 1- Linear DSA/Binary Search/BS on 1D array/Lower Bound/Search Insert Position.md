## Problem

Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be inserted to keep the array sorted.

Must run in O(log n) time.

**Example 1**          Input: nums = [1, 3, 5, 6],              target = 5                Output: 2

**Example 2**         Input: nums = [1, 3, 5, 6],              target = 2                 Output: 1

## Logic   

[[1.2. Data Structure and Algorithm/Module 1- Linear DSA/Binary Search/BS on 1D array/Lower Bound/Lower Bound]]

This problem is the same as the lower bound problem. The index where the target would be inserted to keep the array sorted is exactly the first index where `nums[i] >= target`. If the target is present, this same index is also where it is found.

Steps:

1. Take two pointers, `low` and `high`, covering the whole array.
2. Take a variable `answer` and set it to the size of the array (default answer, used when the target is larger than every element).
3. Find the `mid` index.
4. If `nums[mid] >= target`, this index could be our answer, so we save it in `answer` and move `high` to the left (`mid - 1`) to check if there is a smaller valid index.
5. If `nums[mid] < target`, this index is too small, so we move `low` to the right (`mid + 1`).
6. Repeat until `low` crosses `high`.
7. Return `answer`.

## Code

```cpp
class Solution {
public:
    int searchInsert(vector<int>& nums, int target) {
        int n = nums.size();

        int low = 0;
        int high = n - 1;
        int answer = n;   // default answer if target is larger than every element

        while (low <= high) {
            // overflow-safe mid calculation
            int mid = low + (high - low) / 2;

            if (nums[mid] >= target) {
                // mid could be the answer, but check left side for a smaller index
                high = mid - 1;
                answer = mid;
            } else {
                // nums[mid] is too small, search right side
                low = mid + 1;
            }
        }

        return answer;
    }
};
```

## Dry Run (Example 2)

nums = [1, 3, 5, 6], target = 2

|low|high|mid|nums[mid]|Action|answer|
|---|---|---|---|---|---|
|0|3|1|3|3 >= 2, save answer, move high left|1|
|0|0|0|1|1 < 2, move low right|1|
|1|0|-|-|loop ends (low > high)|1|

Final answer: 1

## Complexity

- Time: O(log n)
- Space: O(1)