## Problem

Given an array of n positive integers and a number k, find the minimum number of swaps required to bring all the numbers less than or equal to k together.

## The Buggy Attempt

```cpp
class MinimumSwaps {
public:
    int solve(vector<int> input, int k) {
        int n = input.size();
        int output = 0;

        for (int i = 0; i < n; i++) {
            if (input[i] < k) {
                count += 1;   // "count" was never declared
            }
        }
        for (int i = 0; i <= count; i++) {
            // empty — sliding window logic missing
        }
        return output;
    }
};
```

**Problems:**

1. `count` is used but never declared — this won't compile.
2. The condition should be `input[i] <= k`, not `< k` — the problem asks for elements _less than or equal to_ k.
3. The second loop is empty. The sliding window logic that actually computes the answer was never written.

## The Idea (Sliding Window)

1. Count how many elements in the array satisfy `<= k`. Call this `cnt` - this is the ==size of the window you need,== since all `cnt` such elements must end up next to each other.
2. Slide a window of size `cnt` across the array and count how many elements inside each window already satisfy `<= k` ("good" elements).
3. The window with the **maximum** number of good elements needs the **fewest** swaps to fill in the rest — specifically, `cnt - maxGood` swaps (the "bad" elements inside that window need to be swapped out for the "good" elements currently sitting outside it).

## Corrected Code

```cpp
class MinimumSwaps {
public:
    int solve(vector<int> input, int k) {
        int n = input.size();
        int cnt = 0;

        // Step 1: count how many elements satisfy <= k
        for (int i = 0; i < n; i++) {
            if (input[i] <= k) {
                cnt++;
            }
        }

        if (cnt == 0) return 0;

        // Step 2: count "good" elements in the first window of size cnt
        int good = 0;
        for (int i = 0; i < cnt; i++) {
            if (input[i] <= k) {
                good++;
            }
        }

        int maxGood = good;

        // Step 3: slide the window across the rest of the array
        for (int i = cnt; i < n; i++) {
            if (input[i] <= k) good++;              // element entering window
            if (input[i - cnt] <= k) good--;          // element leaving window
            maxGood = max(maxGood, good);
        }

        int output = cnt - maxGood;
        return output;
    }
};
```

## Example

```
input = [2, 1, 5, 6, 3], k = 3
```

Elements `<= 3`: `2, 1, 3` → `cnt = 3` Best window of size 3 already containing the most good elements needs the fewest swaps to bring them all together.

## Takeaway

- Always declare variables before using them - an undeclared `count` is a compile error, not a runtime bug.
- Read the problem statement's condition carefully (`<=` vs `<`) - a single wrong comparison operator silently changes what "good" means.
- This is a classic ==**fixed-size sliding window** pattern==: compute the target window size first, then slide and track a running count with O(1) updates instead of recomputing from scratch each time.

### Formula to remember

```
Number of elements ≤ K = window size
```

Then:

```
minimum swaps = minimum number of elements > K
                in any window of that size
```

So this is essentially:

**Count good elements → create window of that size → find minimum bad elements in any window.**

Time complexity:

```
O(n)
```

Space complexity:

```
O(1)
```

This is a classic **fixed-size sliding window** problem.


```
count
  ↓
How many good elements do I need together?

good
  ↓
How many good elements are currently together?

maxGood
  ↓
What is the maximum number of good elements
I managed to get together in any window?

```  
                  Good elements
                    we NEED
                       ↓
                    count
                       -
                    maxGood
                       ↓
                 Bad elements
                 in best window
                       ↓
                  MINIMUM SWAPS

### One-line intuition

> **We need a window of `count` elements. The best window is the one containing the most good elements (`maxGood`). Everything else in that window is bad and must be swapped out.**


```for (int i = cnt; i < n; i++) {
            if (input[i] <= k) good++;              // element entering window
            if (input[i - cnt] <= k) good--;          // element leaving window
            maxGood = max(maxGood, good);
        }
        ```
        
So **you are absolutely right that the next window starts at `1`**.

The trick is:

> **`k` is not the window start. `k` points to the new element entering the window.**