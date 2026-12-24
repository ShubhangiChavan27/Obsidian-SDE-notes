## Question : (Why arr.begin() + d Is Not Reversed Twice)

In left rotation, we write:

```cpp
reverse(arr.begin(), arr.begin() + d);
reverse(arr.begin() + d, arr.end());
```

Is the element at `arr.begin() + d` reversed in both calls?

## Answer

No. It is reversed only in the second call.

## Logic

C++ algorithms such as `reverse(first, last)` use a **half-open range**: `[first, last)`.

- `first` is **included**.
- `last` is **excluded**. It is the position just after the last element to process.

So:

|Call|Range|Indices processed|
|---|---|---|
|`reverse(arr.begin(), arr.begin() + d)`|`[0, d)`|0, 1, ..., d - 1|
|`reverse(arr.begin() + d, arr.end())`|`[d, n)`|d, d + 1, ..., n - 1|

The index `d` is the **excluded end** of the first range and the **included start** of the second range. The two ranges touch, but they do not overlap. Together they cover all `n` elements exactly once.

The same rule explains `arr.end()`: it points one place after the last element, and it is never read.

## Code

```cpp
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    void rotateArr(vector<int>& arr, int d) {
        int n = arr.size();
        if (n == 0) return;

        d = d % n;

        // Range [0, d): indices 0 to d - 1
        reverse(arr.begin(), arr.begin() + d);

        // Range [d, n): indices d to n - 1
        reverse(arr.begin() + d, arr.end());

        // Whole array: indices 0 to n - 1
        reverse(arr.begin(), arr.end());
    }
};
```

## Dry run

Input: `arr = [1, 2, 3, 4, 5]`, `d = 2`, so `n = 5`.

Positions: index 0 = 1, index 1 = 2, index 2 = 3, index 3 = 4, index 4 = 5. `arr.begin() + 2` points to index 2 (value 3).

|Step|Call|Range|Elements processed|Array after the step|
|---|---|---|---|---|
|Start|none|none|none|[1, 2, 3, 4, 5]|
|1|`reverse(begin, begin + 2)`|`[0, 2)`|1, 2 (index 0 and 1)|[2, 1, 3, 4, 5]|
|2|`reverse(begin + 2, end)`|`[2, 5)`|3, 4, 5 (index 2, 3 and 4)|[2, 1, 5, 4, 3]|
|3|`reverse(begin, end)`|`[0, 5)`|all 5 elements|[3, 4, 5, 1, 2]|

The value 3 (index 2) was not touched in step 1. It moved only in step 2.

If the element at index `d` were reversed in both calls, it would be swapped twice and return to its place, and the result would be wrong. With the half-open range, this does not happen.

## Same rule in other places

- `sort(arr.begin(), arr.begin() + k)` sorts only the first `k` elements.
- A loop `for (int i = 0; i < n; i++)` is also half-open: `0` is included, `n` is excluded.

## Key lesson

In C++ iterator ranges, remember `[first, last)`: the first position is included and the last position is excluded. Two neighbouring ranges that share a boundary value, such as `[0, d)` and `[d, n)`, never process the same element twice.