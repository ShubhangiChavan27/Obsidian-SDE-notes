## Problem

Given an array, split it into the maximum number of contiguous chunks such that if each chunk is sorted individually and then all chunks are joined back together, the result is the same as sorting the whole array.

## Wrong Approach (fails on duplicates)

A tempting first idea: sort a copy of the array, then walk through both arrays together, tracking the running maximum of the original array. If the running maximum equals the value at the same position in the sorted array, count it as a valid chunk boundary.

```cpp
int maxSoFar = INT_MIN;
int chunk = 0;
for (int i = 0; i < n; i++) {
    maxSoFar = max(maxSoFar, input[i]);
    if (maxSoFar == sorted[i]) {
        chunk++;
    }
}
```

### Why this fails

This only checks that the largest value is in the right place. It does not check whether a smaller value has leaked into a later chunk.

Counter example: `input = [2, 2, 0, 1]`, sorted version is `[0, 1, 2, 2]`.

Walking through:

- i=0: maxSoFar=2, sorted[0]=0, no match
- i=1: maxSoFar=2, sorted[1]=1, no match
- i=2: maxSoFar=2, sorted[2]=2, match, chunk=1
- i=3: maxSoFar=2, sorted[3]=2, match, chunk=2

This returns 2, but the correct answer is 1. Splitting at index 2 gives `[2,2,0]` and `[1]`. Sorting each piece gives `[0,2,2]` and `[1]`, joined together as `[0,2,2,1]`, which is not `[0,1,2,2]`. The split is invalid even though the maximum value matched by coincidence, because of the repeated 2.

## Correct Approach

Track two arrays instead of comparing against a sorted copy:

- `maxLeft[i]`: the largest value seen from the start up to index i
- `minRight[i]`: the smallest value from index i to the end

A ==chunk boundary== right after index i is valid only when ==`maxLeft[i] <= minRight[i+1]`==. This means everything up to and including index i is guaranteed to be less than or equal to everything from index i+1 onward, so the two sides can be sorted independently without any value needing to cross the boundary.

```cpp
class MaxChunksSorted {
public:
    int solve(vector<int> input) {
        int n = input.size();
        vector<int> maxLeft(n), minRight(n);

        // Largest element on the left, up to and including index i
        maxLeft[0] = input[0];
        for (int i = 1; i < n; i++) {
            maxLeft[i] = max(maxLeft[i - 1], input[i]);
        }

        // Smallest element on the right, from index j to the end
        minRight[n - 1] = input[n - 1];
        for (int j = n - 2; j >= 0; j--) {
            minRight[j] = min(minRight[j + 1], input[j]);
        }

// leftMax should be less than or equal to rightMin to form a valid chunk boundary
        int chunks = 1; // the final segment is always its own chunk
        for (int i = 0; i < n - 1; i++) {
            if (maxLeft[i] <= minRight[i + 1]) {
                chunks++;
            }
        }
        return chunks;
    }
};
```

### Why start with chunks = 1

The ==whole array, taken as one piece,== is always a valid chunk on its own. That last segment is accounted for upfront by starting the count at 1. The loop then only looks for additional internal cut points, between index i and i+1, for i from 0 to n-2. There is no `minRight[n]` to compare against, so the loop cannot check a boundary after the last index; that final piece is already covered by the starting count.

## Trace: input = [2, 2, 0, 1]

- maxLeft = [2, 2, 2, 2]
- minRight = [0, 0, 1, 1]
- chunks starts at 1
- i=0: is 2 <= 0? No
- i=1: is 2 <= 1? No
- i=2: is 2 <= 1? No
- Final answer: 1 (correct)

## Trace: input = [1, 2, 3, 4]

- maxLeft = [1, 2, 3, 4]
- minRight = [1, 2, 3, 4]
- chunks starts at 1
- i=0: is 1 <= 2? Yes, chunks=2
- i=1: is 2 <= 3? Yes, chunks=3
- i=2: is 3 <= 4? Yes, chunks=4
- Final answer: 4 (correct, a fully sorted array breaks into one chunk per element)

```
maxLeft[i] <= minRight[i+1]
       ↓             ↓
everything left ≤ everything right
       ↓
    VALID CUT
```
## Trace: input = [1, 2, 2, 4]

- maxLeft = [1, 2, 2, 4]
- minRight = [1, 2, 2, 4]
- chunks starts at 1
- i=0: is 1 <= 2? Yes, chunks=2
- i=1: is 2 <= 2? Yes, chunks=3
- i=2: is 2 <= 4? Yes, chunks=4
- Final answer: 4 (correct, a fully sorted array breaks into one chunk per element)
- **Important:** The duplicate `2`s do **not** prevent a cut because the condition is `prefixMax <= suffixMin`, not strictly `<`.
## Complexity

- Time: O(n), single pass to build each of the two arrays, plus one pass to count chunks
- Space: O(n), for the maxLeft and minRight arrays
- This improves on the sorting-based approach, which needs O(n log n) time for the sort

## Edge Case to Watch

If the array can be empty, add a guard before accessing `input[0]`:

```cpp
if (n == 0) return 0;
```

Without this, `maxLeft[0] = input[0];` reads from an empty vector, which is undefined behavior.

## Key Takeaway

Comparing only the maximum value at each position is not enough to confirm a valid chunk boundary, because duplicate values can make the maximum line up by coincidence while a smaller value still sits in the wrong chunk. The maxLeft / minRight comparison checks the full relationship between everything before and after the cut point, which is what actually guarantees correctness.
