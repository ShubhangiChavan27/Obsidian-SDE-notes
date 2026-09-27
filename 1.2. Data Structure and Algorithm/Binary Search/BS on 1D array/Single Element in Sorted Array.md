## Problem

You are given a sorted array where every number appears exactly twice, except for one number that appears only once. You must find that number in O(log n) time and O(1) space.

Example: Input: nums = [1,1,2,3,3,4,4,8,8] Output: 2

## Key Idea (Logic Explanation)

Since the array is sorted and every number appears twice, pairs naturally line up like this before the single element appears:

- (index 0, index 1) → same value
- (index 2, index 3) → same value
- (index 4, index 5) → same value
- ...

Notice the pattern: **before** the single element, each pair starts at an **even index** and its partner is the **next (odd) index**.

Once the single element appears, it breaks this pattern. From that point onward, each pair starts at an **odd index**, and its partner is the **previous (even) index**.

This means:

- If you are at an even index and it matches the value at the next index → the single element is **somewhere to the right**.
- If you are at an odd index and it matches the value at the previous index → the single element is **somewhere to the right**.
- Otherwise, the single element is **at or to the left** of your current position.

This gives a clean way to binary search: check the middle element's pairing pattern, and shrink the search space based on whether the pattern is still "normal" or already "broken."

## Edge Cases Handled

1. Array has only one element → that element is the answer.
2. The single element is at index 0 (first two elements don't match).
3. The single element is at the last index (last two elements don't match).

## Code (with comments)

```cpp
class Solution {
public:
    int singleNonDuplicate(vector<int>& nums) {
        int arraySize = nums.size();

        // Edge case: only one element in the array
        if (arraySize == 1) return nums[0];

        // Edge case: single element is at the very start
        if (nums[0] != nums[1]) return nums[0];

        // Edge case: single element is at the very end
        if (nums[arraySize - 1] != nums[arraySize - 2]) return nums[arraySize - 1];

        // Binary search between index 1 and arraySize - 2
        // (the two boundary cases are already handled above)
        int low = 1;
        int high = arraySize - 2;

        while (low <= high) {
            int mid = low + (high - low) / 2;

        // Found the single element: it does not match its left or right neighbor
            if (nums[mid] != nums[mid + 1] && nums[mid - 1] != nums[mid]) {
                return nums[mid];
            }

            // Check if the pairing pattern is still "normal" at mid
            // Normal pattern: (even, odd) pairs before the single element appears
            bool normalPatternOnLeftSide =
                (mid % 2 == 1 && nums[mid - 1] == nums[mid]) ||
                (mid % 2 == 0 && nums[mid] == nums[mid + 1]);

            if (normalPatternOnLeftSide) {
         // Pattern is still normal here, so the single element is further right
                low = mid + 1;
            } else {
        // Pattern is already broken, so the single element is at or before mid
                high = mid - 1;
            }
        }

        return -1; // Should never be reached if input follows the problem's rules
    }
};
```

## Complexity

- Time: O(log n) — binary search cuts the range in half each step.
- Space: O(1) — no extra data structures used.

# Single Element in a Sorted Array — Index Pattern

## Example

```
nums = [1, 1, 2, 3, 3, 4, 4, 8, 8]
index   0  1  2  3  4  5  6  7  8
```

## The pattern

Before the single element `2`:

```
index:   0    1    2    3    4    5    6    7    8
value:   1    1    2    3    3    4    4    8    8
         └─pair─┘      └─pair─┘  └─pair─┘  └─pair─┘
         even → odd  odd → even  odd → even  odd → eve
```

The single element is:

```
index 2 → value 2
```

So the pairs before it follow:

```
(0,1) → (2,3) → (4,5) → ...
```

But because `2` is the single element, the normal pairing is broken at index `2`.

After the single element, the pairing becomes:

```
(3,4) → (5,6) → (7,8)
```

Notice that now the pair starts at an **odd index** and the partner is the **next even index**.

For this array:

```
                 SINGLE
                   ↓
index:    0   1   2   3   4   5   6   7   8
value:    1   1   2   3   3   4   4   8   8
          └───┘       └───┘   └───┘   └───┘
           pair        pair    pair    pair

BEFORE SINGLE:
           0 → 1       2 → 3       4 → 5       6 → 7
                         ↑
                       broken

AFTER SINGLE:
                   3 → 4       5 → 6       7 → 8
```

## Important correction

The cleanest way to think about the binary-search pattern is:

### Before the single element

The first index of every pair is **even**:

```
(0,1)
(2,3)
(4,5)
(6,7)
```

So:

```
nums[mid] == nums[mid ^ 1]
```

when `mid` is even, its partner is `mid + 1`.

### After the single element

The first index of every pair is **odd**:

```
(3,4)
(5,6)
(7,8)
```

So when `mid` is odd, its partner is `mid - 1`.

This is why we can use:

```
mid ^ 1
```

because:

```
0 ^ 1 = 1
1 ^ 1 = 0
2 ^ 1 = 3
3 ^ 1 = 2
4 ^ 1 = 5
5 ^ 1 = 4
```

It simply toggles the last bit, giving the paired index.

## Binary-search intuition

We check whether `mid` and its partner are equal.

If they are equal:

```
mid and mid^1 form a valid pair
```

Therefore, the single element must be **after this pair**.

If they are different:

```
mid and mid^1 do NOT form a pair
```

Therefore, the single element is at `mid` or **before it**.

### One useful mental picture

```
Pairs are aligned like this:

BEFORE SINGLE
0 1 | 2 3 | 4 5 | 6 7 | ...
E O | E O | E O | E O

              SINGLE
                ↓

AFTER SINGLE
    | 3 4 | 5 6 | 7 8
      O E | O E | O E
```

The single element shifts the alignment of every pair to its right.