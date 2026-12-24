## Problem

Rotate an array to the left by `d` steps, in place. The array is circular, so `d` can be larger than `n` (the array size).
## Logic

- The array is circular. After `n` left rotations, every element is back in its first place.
- So a rotation by `n` steps changes nothing.
- Only the remainder matters: rotating by `d` is the same as rotating by `d % n`.
- After this step, `d` is always between `0` and `n - 1`.

|Rotate by d (n = 5)|Same as|Result|
|---|---|---|
|5|5 % 5 = 0|[1, 2, 3, 4, 5]|
|6|6 % 5 = 1|[2, 3, 4, 5, 1]|
|7|7 % 5 = 2|[3, 4, 5, 1, 2]|

## Why the code needs it

1. **Speed:** a very large `d` (for example 1000000 with `n = 5`) would repeat useless full circles.
2. **Safety:** `reverse(arr.begin(), arr.begin() + d)` moves the iterator `d` places from the start. If `d > n`, the iterator goes past the end of the array. This is undefined behavior and can crash the program.  [[Half-Open Range in reverse()]]
3. **Order of lines:** the `n == 0` check must come first, because `d % 0` is a division by zero.


## Code

```cpp
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    void rotateArr(vector<int>& arr, int d) {
        int n = arr.size();

        // Empty array: nothing to rotate. This also avoids d % 0.
        if (n == 0) return;

        // A full circle (n steps) changes nothing, so keep only the remainder
        d = d % n;

        // Reverse the first d elements
        reverse(arr.begin(), arr.begin() + d);

        // Reverse the remaining n - d elements
        reverse(arr.begin() + d, arr.end());

        // Reverse the whole array
        reverse(arr.begin(), arr.end());
    }
};
```

## Dry run 1: d is larger than n

Input: `arr = [1, 2, 3, 4, 5]`, `d = 7`

`n = 5`, so `d = 7 % 5 = 2`.

|Step|Action|Array after the step|
|---|---|---|
|Start|none|[1, 2, 3, 4, 5]|
|1|reverse first 2 elements|[2, 1, 3, 4, 5]|
|2|reverse last 3 elements|[2, 1, 5, 4, 3]|
|3|reverse the whole array|[3, 4, 5, 1, 2]|

Result: `[3, 4, 5, 1, 2]`, which is correct.

## Dry run 2: d is a multiple of n

Input: `arr = [1, 2, 3, 4, 5]`, `d = 5`

`n = 5`, so `d = 5 % 5 = 0`.

| Step  | Action                                     | Array after the step |
| ----- | ------------------------------------------ | -------------------- |
| Start | none                                       | [1, 2, 3, 4, 5]      |
| 1     | reverse first 0 elements (nothing happens) | [1, 2, 3, 4, 5]      |
| 2     | reverse last 5 elements                    | [5, 4, 3, 2, 1]      |
| 3     | reverse the whole array                    | [1, 2, 3, 4, 5]      |

Result: the same array, which is correct.

## What goes wrong without d % n

Input: `arr = [1, 2, 3, 4, 5]`, `d = 7`

The first line `reverse(arr.begin(), arr.begin() + 7)` points 2 places beyond the end of the array. The program may crash or give a wrong answer.

## Complexity

- Time: O(n)
- Space: O(1)

## Key lesson

When a movement repeats after `n` steps (circular array, clock, circular queue), use the remainder `d % n`. Always check for an empty array before using `%`.