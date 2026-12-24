## Problem

Given a sorted integer array `arr` and two integers `k` and `x`, return the `k` integers in the array that are closest to `x`. The result must be sorted in ascending order.

An integer `a` is closer to `x` than an integer `b` if:

- `|a - x| < |b - x|`, or
- `|a - x| == |b - x|` and `a < b` (on a tie, the smaller number is closer)

Examples:

- `arr = [1, 2, 3, 4, 5]`, `k = 4`, `x = 3` gives `[1, 2, 3, 4]`
- `arr = [1, 2, 3, 4, 5]`, `k = 4`, `x = -1` gives `[1, 2, 3, 4]`
- Topics: Array, Two Pointers, Binary Search, Sliding Window
- Asked in: Microsoft

## Key Observation

The array is sorted, so the `k` closest elements always form **one continuous block** (a window of size `k`) in the array. We do not need to sort by distance. We only need to find where the window starts.

---

## Approach 1: Two Pointers (Shrink the Window)

### Logic Explanation

1. Start with the whole array: `left = 0`, `right = n - 1`.
2. While the window has more than `k` elements, remove the element that is **farther** from `x`, using the two ends:
    - If `|arr[left] - x| > |arr[right] - x|`, the left end is farther, so `left++`.
    - Otherwise, the right end is farther or the distance is equal, so `right--`.
3. On a tie, we remove the **right** end. The right end is the larger number, and the rule says the smaller number is closer, so we keep the smaller one.
4. When the window size is exactly `k`, return `arr[left]` to `arr[right]`.

==🟡**Why only the ends**:== the array is sorted, so the farthest element from `x` inside the window is always at one of the two ends.
`right - left + 1` is the size of window from index `left` to index `right`, including both ends.
Count the elements from `left` to `right`:
- `left = 0`, `right = 4` has the elements at indexes 0, 1, 2, 3, 4, which is 5 elements.
- `right - left = 4` only counts the gaps between them, so we add `1` to count the elements.
So `while (right - left + 1 > k)` means “while the window has more than `k` elements, remove one end”.

The `+ 1` appears again in `input.begin() + right + 1` for the same reason. The ==🟡end iterator in C++ points one position **after** the last element we want,== so we need `right + 1`.

### Code (C++)

```cpp
class Solution {
public:
    vector<int> findClosestElements(vector<int>& arr, int k, int x) {
        int left = 0;
        int right = arr.size() - 1;

        // while the window has more than `k` elements, remove one end”
        while (right - left + 1 > k) { //size of window from index `left`to`right`
            int leftDistance = abs(arr[left] - x);
            int rightDistance = abs(arr[right] - x);

            if (leftDistance > rightDistance) {
                left++;        // left end is farther, remove it
            } else {
                right--;    // right end is farther, or tie: remove the larger one
            }
        }

// The window from left to right is the answer.The `+ 1` appears again in //`input.begin() + right + 1` for the same reason. The end iterator in C++ points //one position **after** the last element we want, so we need `right + 1`.
        return vector<int>(arr.begin() + left, arr.begin() + right + 1);
    }
};
```

### Dry Run

**Sample 1:** `arr = [1, 2, 3, 4, 5]`, `k = 4`, `x = 3`

|Step|left|right|Window size|leftDistance|rightDistance|Action|
|---|---|---|---|---|---|---|
|1|0|4|5|abs(1 - 3) = 2|abs(5 - 3) = 2|2 > 2 is false, so right--|
|2|0|3|4|||Size is 4, which is not more than k. Stop|

Result: `arr[0..3] = [1, 2, 3, 4]`

**Sample 2:** `arr = [1, 2, 3, 4, 5]`, `k = 4`, `x = -1`

| Step | left | right | Window size | leftDistance   | rightDistance  | Action                     |
| ---- | ---- | ----- | ----------- | -------------- | -------------- | -------------------------- |
| 1    | 0    | 4     | 5           | abs(1 + 1) = 2 | abs(5 + 1) = 6 | 2 > 6 is false, so right-- |
| 2    | 0    | 3     | 4           |                |                | Stop                       |

Result: `[1, 2, 3, 4]`

**Sample 3 (left end removed):** `arr = [1, 2, 3, 4, 5]`, `k = 2`, `x = 5`

|Step|left|right|Window size|leftDistance|rightDistance|Action|
|---|---|---|---|---|---|---|
|1|0|4|5|abs(1 - 5) = 4|abs(5 - 5) = 0|4 > 0 is true, so left++|
|2|1|4|4|abs(2 - 5) = 3|0|3 > 0 is true, so left++|
|3|2|4|3|abs(3 - 5) = 2|0|2 > 0 is true, so left++|
|4|3|4|2|||Stop|

Result: `[4, 5]`

### Complexity

- Time: O(n - k) for the loop, plus O(k) to build the answer.
- Space: O(1) extra, apart from the answer.

---

## Approach 2: Binary Search for the Window Start (Faster)

### Logic Explanation

The window starts at some index between `0` and `n - k`. We search for this start index.

For a start index `mid`, compare the window starting at `mid` with the window starting at `mid + 1`. The two windows differ in only two elements: `arr[mid]` (the first element of the left window) and `arr[mid + k]` (the new element in the right window).

- If `x - arr[mid] > arr[mid + k] - x`, then `arr[mid + k]` is closer to `x`, so the better window is to the right: `low = mid + 1`.
- Otherwise `arr[mid]` is closer, or the distance is equal (we prefer the smaller number), so keep the left: `high = mid`.

### Code (C++)

```cpp
class Solution {
public:
    vector<int> findClosestElements(vector<int>& arr, int k, int x) {
        int n = arr.size();
        int low = 0;
        int high = n - k;   // last possible start index of the window

        while (low < high) {
            int mid = low + (high - low) / 2;

            // Compare arr[mid] with arr[mid + k]
            if (x - arr[mid] > arr[mid + k] - x) {
                low = mid + 1;    // right window is better
            } else {
                high = mid;       // left window is better or equal
            }
        }

        // low is the start index of the best window
        return vector<int>(arr.begin() + low, arr.begin() + low + k);
    }
};
```

### Dry Run

**Sample 3:** `arr = [1, 2, 3, 4, 5]`, `k = 2`, `x = 5`, `n = 5`

`low = 0`, `high = n - k = 3`

|Step|low|high|mid|x - arr[mid]|arr[mid + k] - x|Condition true?|Action|
|---|---|---|---|---|---|---|---|
|1|0|3|1|5 - 2 = 3|arr[3] - 5 = -1|3 > -1, yes|low = 2|
|2|2|3|2|5 - 3 = 2|arr[4] - 5 = 0|2 > 0, yes|low = 3|
|3|3|3|||||low == high, stop|

Result: start index `3`, so `arr[3..4] = [4, 5]`

Note: `arr[mid + k] - x` can be negative. This is fine, because it simply means `arr[mid + k]` is on the left side of `x`, and the comparison still works for sorted arrays.

### Complexity

- Time: O(log(n - k) + k).
- Space: O(1) extra, apart from the answer.

---

## Comparison

|Approach|Time|Idea|
|---|---|---|
|Two pointers|O(n - k + k)|Remove the farther end until k remain|
|Binary search|O(log(n - k) + k)|Find the start of the best window|

## Key Takeaways

- In a sorted array, the k closest elements to `x` form one continuous window. Look for the window, not for single elements.
- On a tie in distance, keep the **smaller** number (remove the right end, or use `>` and not `>=` in binary search).
- The farthest element of the window from `x` is always at one of the two ends.
- The result is already sorted, because we return a slice of a sorted array.
- Always check the sample where `x` is outside the array (smaller than all, or larger than all).