## Problem

Given a sorted array of integers `arr` and an integer `target`, determine how many times `target` appears in `arr`.

**Example 1** 
Input:      arr = [0, 0, 1, 1, 1, 2, 3],  target = 1 
Output:   3 
Explanation:   The number 1 appears 3 times in the array.

## Logic

The count of occurrences of `target` can be found using lower bound and upper bound.

- `first` = lower bound of `target` = the first index where `arr[i] >= target`.
- If `target` is not present in the array (either `first == n`, or the value at `first` is not equal to `target`), the count is 0.
- `last` = (upper bound of `target`) - 1 = the last index where `arr[i] == target`. Upper bound gives the first index where `arr[i] > target`, so subtracting 1 gives the last index of `target`.
- Count = `last - first + 1`.

### Lower Bound (`findFirst`)

Finds the first index where `arr[i] >= target`.

1. Take `low`, `high` covering the array, and default `lb = n`.
2. If `arr[mid] >= target`, save `mid` in `lb` and move `high` left (`mid - 1`) to look for a smaller valid index.
3. Otherwise, move `low` right (`mid + 1`).

### Upper Bound (`findLast`)

Finds the first index where `arr[i] > target`.

1. Take `low`, `high` covering the array, and default `ub = n`.
2. If `arr[mid] > target`, save `mid` in `ub` and move `high` left (`mid - 1`) to look for a smaller valid index.
3. If `arr[mid] <= target` (this includes `arr[mid] == target`), `mid` can never be the answer, since the answer must be strictly greater than `target`. So we simply move `low` right (`mid + 1`) - there is nothing to save here, unlike lower bound.

Important: `low` must always move to `mid + 1` when the condition fails, never just `mid`. Since `mid` is calculated as `low + (high - low) / 2` (rounds down), setting `low = mid` can leave `low` unchanged when `high = low + 1`, causing an infinite loop.

## Code

```cpp
class Solution {
public:
    int countOccurrences(vector<int>& arr, int target) {
        int n = arr.size();

        int first = findFirst(arr, target, n);
        if (first == n || arr[first] != target) {
            // target not present in array
            return 0;
        }

        int last = findLast(arr, target, n) - 1;
        int occurrence = last - first + 1;
        return occurrence;
    }

private:
    // returns the first index where arr[i] >= target (lower bound)
    int findFirst(vector<int>& arr, int target, int n) {
        int low = 0, high = n - 1;
        int lb = n;   // default if no element is >= target

        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] >= target) {
                // mid could be the answer, check left side for a smaller index
                lb = mid;
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }
        return lb;
    }

    // returns the first index where arr[i] > target (upper bound)
    int findLast(vector<int>& arr, int target, int n) {
        int low = 0, high = n - 1;
        int ub = n;   // default if no element is > target

        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (arr[mid] > target) {
                // mid could be the answer, check left side for a smaller index
                ub = mid;
                high = mid - 1;
            } else {
                // arr[mid] <= target, mid can never be the answer, move low forward
                low = mid + 1;
            }
        }
        return ub;
    }
};
```

## Common Bugs to Avoid

1. Placing `return lb;` inside the while loop by mistake (due to indentation) — this exits after the first iteration instead of completing the binary search.
2. Writing `low = mid;` instead of `low = mid + 1;` in `findLast` — this can cause an infinite loop since `mid` rounds down and may equal `low`.
3. Defaulting `ub` to `-1` instead of `n` in `findLast` — if `target` is the largest value in the array, `ub` never updates, and the final calculation becomes incorrect. It should default to `n`, matching the upper bound pattern.

## Dry Run (Example 1)

arr = [0, 0, 1, 1, 1, 2, 3], target = 1

**findFirst (lower bound, arr[i] >= 1):**

|low|high|mid|arr[mid]|Action|lb|
|---|---|---|---|---|---|
|0|6|3|1|1 >= 1, save lb, move high left|3|
|0|2|1|0|0 < 1, move low right|3|
|2|2|2|1|1 >= 1, save lb, move high left|2|
|2|1|-|-|loop ends|2|

first = 2

**findLast (upper bound, arr[i] > 1):**

|low|high|mid|arr[mid]|Action|ub|
|---|---|---|---|---|---|
|0|6|3|1|1 <= 1, move low right|7|
|4|6|5|2|2 > 1, save ub, move high left|5|
|4|4|4|1|1 <= 1, move low right|5|
|5|4|-|-|loop ends|5|

last = 5 - 1 = 4

Count = last - first + 1 = 4 - 2 + 1 = 3

## Complexity

- Time: O(log n) for lower bound + O(log n) for upper bound = O(log n) overall
- Space: O(1)