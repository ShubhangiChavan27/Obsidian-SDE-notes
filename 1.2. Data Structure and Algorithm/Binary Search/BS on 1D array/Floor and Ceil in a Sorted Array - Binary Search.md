## Problem

Given a sorted array `nums` and an integer `x`, find the floor and ceil of `x` in `nums`.

- Floor: the largest element in the array that is smaller than or equal to `x`. 
- Ceil: the smallest element in the array that is greater than or equal to `x`.  [[Lower Bound - Binary Search]]

If no floor or ceil exists, output -1 for that value.

In short:

- Floor: largest number in array `<= x`
- Ceil: smallest number in array `>= x`

**Example 1** 
Input: nums = [3, 4, 4, 7, 8, 10], x = 5 
Output: 4 7 
Explanation: The floor of 5 is 4, and the ceiling of 5 is 7.

## Logic

Both floor and ceil can be found using binary search, run separately.

**Ceil** is the smallest element `>= x`. To find it:

1. Take two pointers, `low` and `high`, covering the whole array.
2. Take a variable `ceil` and set it to -1 (default, used when no element is `>= x`).
3. Find the `mid` index.
4. If `nums[mid] >= x`, this value could be our answer, so we save it in `ceil` and move `high` to the left (`mid - 1`) to check for a smaller valid value.
5. If `nums[mid] < x`, this value is too small, so we move `low` to the right (`mid + 1`).
6. Repeat until `low` crosses `high`.

**Floor** is the largest element `<= x`. To find it:

1. Take two pointers, `low` and `high`, covering the whole array.
2. Take a variable `floor` and set it to -1 (default, used when no element is `<= x`).
3. Find the `mid` index.
4. If `nums[mid] <= x`, this value could be our answer, so we save it in `floor` and move `low` to the right (`mid + 1`) to check for a larger valid value.
5. If `nums[mid] > x`, this value is too big, so we move `high` to the left (`mid - 1`).
6. Repeat until `low` crosses `high`.

## Code

```cpp
class Solution {
public:
    pair<int, int> getFloorAndCeil(vector<int> &nums, int x) {
        int floor = findFloor(nums, x);
        int ceil = findCeil(nums, x);
        return {floor, ceil};
    }

private:
    int findFloor(vector<int> &nums, int x) {
        int n = nums.size();
        int low = 0;
        int high = n - 1;
        int floor = -1;   // default if no element is <= x

        while (low <= high) {
            // overflow-safe mid calculation
            int mid = low + (high - low) / 2;

            if (nums[mid] <= x) {
        // nums[mid] could be the floor, check right side for a bigger valid value
                floor = nums[mid];
                low = mid + 1;   //find largest on right
            } else {
                // nums[mid] is too big, search left side
                high = mid - 1;
            }
        }
        return floor;
    }

    int findCeil(vector<int> &nums, int x) {
        int n = nums.size();
        int low = 0;
        int high = n - 1;
        int ceil = -1;    // default if no element is >= x

        while (low <= high) {
            // overflow-safe mid calculation
            int mid = low + (high - low) / 2;

            if (nums[mid] >= x) {
    // nums[mid] could be the ceil, check left side for a smaller valid value
                ceil = nums[mid];
                high = mid - 1;
            } else {
                // nums[mid] is too small, search right side
                low = mid + 1;
            }
        }
        return ceil;
    }
};
```

## Dry Run (Example 1) — finding ceil

nums = [3, 4, 4, 7, 8, 10], x = 5

|low|high|mid|nums[mid]|Action|ceil|
|---|---|---|---|---|---|
|0|5|2|4|4 < 5, move low right|-1|
|3|5|4|8|8 >= 5, save ceil, move high left|8|
|3|3|3|7|7 >= 5, save ceil, move high left|7|
|3|2|-|-|loop ends (low > high)|7|

Final ceil: 7

## Dry Run (Example 1) — finding floor

nums = [3, 4, 4, 7, 8, 10], x = 5

|low|high|mid|nums[mid]|Action|floor|
|---|---|---|---|---|---|
|0|5|2|4|4 <= 5, save floor, move low right|4|
|3|5|4|8|8 > 5, move high left|4|
|3|3|3|7|7 > 5, move high left|4|
|3|2|-|-|loop ends (low > high)|4|

Final floor: 4

Final output: 4 7

## Complexity

- Time: O(log n) for floor + O(log n) for ceil = O(log n) overall
- Space: O(1)

## Example 2

Input: nums = [10, 20, 30, 40, 50], x = 25 Output: floor = 20, ceil = 30