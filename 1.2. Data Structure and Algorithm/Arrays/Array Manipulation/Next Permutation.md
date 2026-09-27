A **permutation** of an array of integers is an arrangement of its members into a sequence or linear order.

- For example, for `arr = [1,2,3]`, the following are all the permutations of `arr`: `[1,2,3], [1,3,2], [2, 1, 3], [2, 3, 1], [3,1,2], [3,2,1]`.

The **next permutation** of an array of integers is the ==next lexicographically greater permutation== of its integer. More formally, if all the permutations of the array are sorted in one container according to their lexicographical order, then the **next permutation** of that array is the permutation that follows it in the sorted container. If such arrangement is not possible, the array must be rearranged as the lowest possible order (i.e., sorted in ascending order).

- For example, the next permutation of `arr = [1,2,3]` is `[1,3,2]`.
- Similarly, the next permutation of `arr = [2,3,1]` is `[3,1,2]`.
- While the next permutation of `arr = [3,2,1]` is `[1,2,3]` because `[3,2,1]` does not have a lexicographical larger rearrangement.

Given an array of integers `nums`, _find the next permutation of_ `nums`.

The replacement must be **[in place](http://en.wikipedia.org/wiki/In-place_algorithm)** and use only constant extra memory.

**Example 1:**

**Input:** nums = [1,2,3]
**Output:** [1,3,2]

**Example 2:**

**Input:** nums = [3,2,1]
**Output:** [1,2,3]


1. Find the pivot (index) where A[i]<A[i+1] by back tracing
2. Start a loop with pivot and backtrace it to find RME(Right Most Element) A[i]<A[j]
3. Swap A[pivot] with A[RME]
4.  reverse pivot+1 to n-1
---
# Idea

Rearrange an array into the next lexicographically greater permutation. If none exists (array is fully descending), wrap around to the smallest permutation (fully ascending).

## Steps

1. **Find the pivot**: scan from the ==right==, find the first index `i` (from the end) where ==`A[i] < A[i+1]`.== (Rightmost PEAK)
    - If no such index exists, the array is fully descending → it's the last permutation. Reversing the whole array gives the first permutation.
2. **Find the Right Most Element (RME)**: scan from the end toward the pivot, find the first (rightmost) index `j` where `A[j] > A[pivot]`.
    - Correct because everything right of the pivot is in descending order - the first element greater than `A[pivot]` found from the right is the ==smallest value that is still bigger than `A[pivot]`==.
3. **Swap** `A[pivot]` and `A[j]`.
4. **Reverse** the suffix from `pivot+1` to `n-1` (it was descending, reversing makes it ascending - the smallest arrangement for that suffix).

## Code (C++)

```cpp
class Permutation {
public:
    vector<int> build(vector<int> input) {
        int pivot = -1;
        int n = input.size();

        // Step 1: find pivot
        for (int i = n - 2; i >= 0; i--) {   //input[i+1] out of bound otherwise
            if (input[i] < input[i + 1]) {
                pivot = i;
                break;
            }
        }

            // Step 2 & 3: find RME(smallest value greater than pivot) and swap                                                       (only if pivot exists)
        if (pivot != -1) {
            for (int i = n - 1; i > pivot; i--) {
                if (input[pivot] < input[i]) {
                    swap(input[pivot], input[i]);
                    break;
                }
            }
        }

        // Step 4: reverse suffix
        reverse(input.begin() + pivot + 1, input.end());
        return input;
    }
};
```

## Bugs found while debugging my draft

### 1. Out-of-bounds read in the pivot loop

```cpp
for (int i = n - 1; i >= 0; i--) {
    if (input[i] < input[i + 1]) {   // input[n] when i = n-1 — out of bounds
```

Fix: start the loop at `n - 2`.

### 2. Missing `break` → wrong pivot / wrong swap

Without `break`, the pivot loop keeps overwriting `pivot` on every match while scanning right-to-left, and the swap loop keeps swapping past the correct RME. Both loops need `break` right after the first (correct) match.

### 3. `input[-1]` when array is fully descending

When no pivot is found, `pivot` stays `-1`. If the swap loop isn't guarded, `i > pivot` becomes `i > -1`, so the loop runs anyway and accesses `input[pivot]` = `input[-1]` → undefined behavior (crashed with "double free or corruption" when tested). Fix: wrap the swap loop in `if (pivot != -1) { ... }`. The final `reverse` still works correctly on its own when `pivot == -1`, since ==`reverse(input.begin() + 0, input.end())` reverses the whole array== — no extra special case needed there.

## `std::reverse` syntax note

`std::reverse` takes exactly two iterators (begin, end) — not an iterator, an int, and an iterator.

```cpp
// wrong
reverse(input.begin(), pivot + 1, input.end());

// correct — add pivot+1 to the begin iterator to shift it
reverse(input.begin() + pivot + 1, input.end());
```

## Test cases

| Input     | Output                        |
| --------- | ----------------------------- |
| 1 2 3     | 1 3 2                         |
| 3 2 1     | 1 2 3 (wraps to smallest)     |
| 1 1 5     | 1 5 1                         |
| 2 3 1     | 3 1 2                         |
| 1 3 2     | 2 1 3                         |
| 5 4 3 2 1 | 1 2 3 4 5 (wraps to smallest) |
**Permutation of [1,2,3,4]**  24 possible permutations

For your case:
- n = 4 (4 distinct elements)    
- r = 4 (arranging all of them)
[[Math Formulas]]  (n/n-r)!=n!  (as 4-4= 0!=1)

    4!=4×3×2×1=24       
### Interview intuition

Each position has fewer choices than the previous one:

- 1st position → 4 choices
    
- 2nd position → 3 choices
    
- 3rd position → 2 choices
    
- 4th position → 1 choice

So total = 4 × 3 × 2 × 1 = 24

| #   | Starts with 1 | Starts with 2 | Starts with 3 | Starts with 4 |
| --- | ------------- | ------------- | ------------- | ------------- |
| 1   | [1,2,3,4]     | [2,1,3,4]     | [3,1,2,4]     | [4,1,2,3]     |
| 2   | [1,2,4,3]     | [2,1,4,3]     | [3,1,4,2]     | [4,1,3,2]     |
| 3   | [1,3,2,4]     | [2,3,1,4]     | [3,2,1,4]     | [4,2,1,3]     |
| 4   | [1,3,4,2]     | [2,3,4,1]     | [3,2,4,1]     | [4,2,3,1]     |
| 5   | [1,4,2,3]     | [2,4,1,3]     | [3,4,1,2]     | [4,3,1,2]     |
| 6   | [1,4,3,2]     | [2,4,3,1]     | [3,4,2,1]     | [4,3,2,1]     |

pivot(index before rightmost 1st peak) -> smallest RME(Rightmost Minimum Element) which is greater than pivot -> swap(pivot, RME) -> reverse (pivot+1) 

# Next Permutation — Algorithm Notes

## Steps

```
┌─────────────────────────────────────────────────┐
│ 1. Pivot = index before the rightmost 1st peak   │
│ 2. RME  = smallest rightmost element > Pivot     │
│ 3. Swap(Pivot, RME)                              │
│ 4. Reverse(Pivot + 1 → end)                      │
└─────────────────────────────────────────────────┘
```

## Logic Explanation

- Scan the array from the right side.
- A "peak" here means a point where the value stops decreasing (reading from the right) — in other words, the first place, from the right, where the previous element is smaller than the current element.
- **Pivot** is the index just before this rightmost first peak. This is the position that needs to change to produce the next larger permutation.
- **RME** (Rightmost Minimum Element greater than Pivot) is the smallest value on the right side of the Pivot that is still bigger than the Pivot's value. Swapping with this exact value keeps the increase as small as possible.
- After swapping, the part of the array to the right of the Pivot is still in descending order, so reversing it puts it in ascending order — the smallest possible arrangement for that portion.

## Worked Example

```
┌─────────────────────────────────────────────────┐
│ Array = [4, 3, 1, 2]                             │
│                                                   │
│ 1. Find rightmost first peak                     │
│    1 < 2 → rightmost ascent                      │
│    Pivot = index 2 → value 1                     │
│                                                   │
│ 2. Find RME                                      │
│    Right side = [2]                              │
│    Smallest element > 1 = 2                      │
│    RME = 2                                       │
│                                                   │
│ 3. Swap(Pivot, RME)                              │
│    [4, 3, 2, 1]                                  │
│                                                   │
│ 4. Reverse(Pivot + 1 → end)                      │
│    [1] → [1]                                     │
│                                                   │
│ Result = [4, 3, 2, 1]                            │
└─────────────────────────────────────────────────┘
```


## Complexity

- Time: O(n) — each step is a single linear scan.
- Space: O(1) — done in place.