## Definitions

- **Floor of x**: the greatest value in the array that is **less than or equal to** x
- **Ceil of x**: the smallest value in the array that is **greater than or equal to** x
- If x is in the array, then floor = ceil = x
- If no answer exists, return -1
## Core Idea

When `arr[mid]` is a possible answer:

1. **Save it**
2. Keep searching on the side where a **better** answer can exist

| Problem                                  | Condition       | Save             | Move                                 |
| ---------------------------------------- | --------------- | ---------------- | ------------------------------------ |
| Floor                                    | `arr[mid] <= x` | value `arr[mid]` | `low = mid + 1` (bigger is better)   |
| Ceil                                     | `arr[mid] >= x` | value `arr[mid]` | `high = mid - 1` (smaller is better) |
| First position                           | `arr[mid] == x` | index `mid`      | `high = mid - 1`                     |
| Last position                            | `arr[mid] == x` | index `mid`      | `low = mid + 1`                      |
| First index greater than x (Upper bound) | `arr[mid] > x`  | index `mid`      | `high = mid - 1`                     |

- For floor and ceil, save the **value**. For first and last position, save the **index**.
- For first position, you can also run the ceil search with the index saved, then check `arr[ans] == x` at the end.

## Count Occurrence

- Method 1: 
`count = last - first + 1`. First check `first == -1`, then return 0.

- Method 2: 
`count = (first index greater than x) - (first index >= x)`.
    - Example: `[1, 4, 4, 7]`, x = 4. First index >= 4 is 1. First index > 4 is 3. Count = 3 - 1 = 2.
    - If x is missing, both indices are equal, so the count is 0 automatically.

- Time: O(log n), because it uses two binary searches.

## Code

```cpp
// Floor: greatest value <= x, or -1 if none
int floorValue(vector<int>& arr, int x) {
    int ans = -1;                      // -1 means no floor exists
    int low = 0, high = arr.size() - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;   // avoids integer overflow

        if (arr[mid] <= x) {
            ans = arr[mid];            // possible answer, so save it
            low = mid + 1;             // a bigger floor may be on the right
        } else {
            high = mid - 1;            // arr[mid] is too big, go left
        }
    }
    return ans;
}

// Ceil: smallest value >= x, or -1 if none
int ceilValue(vector<int>& arr, int x) {
    int ans = -1;
    int low = 0, high = arr.size() - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (arr[mid] >= x) {
            ans = arr[mid];            // possible answer, so save it
            high = mid - 1;            // a smaller ceil may be on the left
        } else {
            low = mid + 1;             // arr[mid] is too small, go right
        }
    }
    return ans;
}

// First position of x, or -1
int firstPosition(vector<int>& arr, int x) {
    int ans = -1;
    int low = 0, high = arr.size() - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (arr[mid] == x) {
            ans = mid;                 // save the index
            high = mid - 1;            // look for an earlier x
        } else if (arr[mid] > x) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return ans;
}

// Last position of x, or -1
int lastPosition(vector<int>& arr, int x) {
    int ans = -1;
    int low = 0, high = arr.size() - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (arr[mid] == x) {
            ans = mid;                 // save the index
            low = mid + 1;             // look for a later x
        } else if (arr[mid] > x) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return ans;
}

// Count of x
int countOccurrence(vector<int>& arr, int x) {
    int first = firstPosition(arr, x);
    if (first == -1) return 0;         // x is missing
    int last = lastPosition(arr, x);
    return last - first + 1;
}
```

## Dry Run

### Floor, `arr = [3, 5, 8]`, x = 4

|Step|low|high|mid|arr[mid]|Action|ans|
|---|---|---|---|---|---|---|
|1|0|2|1|5|5 > 4, go left: high = 0|-1|
|2|0|0|0|3|3 <= 4, save, go right: low = 1|3|
|end|1|0|||low > high, stop|**3**|

### Ceil, `arr = [3, 5, 8]`, x = 4

|Step|low|high|mid|arr[mid]|Action|ans|
|---|---|---|---|---|---|---|
|1|0|2|1|5|5 >= 4, save, go left: high = 0|5|
|2|0|0|0|3|3 < 4, go right: low = 1|5|
|end|1|0|||low > high, stop|**5**|

### First and last position, `arr = [1, 4, 4, 7]`, x = 4

First position:

|Step|low|high|mid|arr[mid]|Action|ans|
|---|---|---|---|---|---|---|
|1|0|3|1|4|equal, save index 1, high = 0|1|
|2|0|0|0|1|1 < 4, low = 1|1|

First = 1.

Last position:

|Step|low|high|mid|arr[mid]|Action|ans|
|---|---|---|---|---|---|---|
|1|0|3|1|4|equal, save index 1, low = 2|1|
|2|2|3|2|4|equal, save index 2, low = 3|2|
|3|3|3|3|7|7 > 4, high = 2|2|

Last = 2. Count = 2 - 1 + 1 = **2**.

## Why These Details Matter

- `mid = low + (high - low) / 2` prevents integer overflow. `(low + high) / 2` can exceed the int limit.
- The loop uses `low <= high`. ==With one element,== `low = high`, and `low < high` would skip that element.
- If floor `ans` stays -1, then x is smaller than `arr[0]`.
- If first is -1, then last is also -1. They always come as a matching pair.
- Time complexity is O(log n) because the search space halves each step.

## My Mistakes To Remember

- Forgetting the "or equal to": when x is in the array, floor = ceil = x, not the neighbours.
- Ceil is the **nearest** larger value, not just any larger value (ceil of 5 in `[2, 4, 6, 8, 10]` is 6, not 8).
- Missing `{ }` when an `if` has two statements, so the `else` has no matching `if`.
- Using different names for the parameter (`x`) and in the loop (`target`).
- Missing `return ans;` at the end of the function.
- ==Saving the value instead of the index for first and last position.==
- Do not name a function `floor`, because it conflicts with the C++ math library.