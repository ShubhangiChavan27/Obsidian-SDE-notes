## Problem Statement

In the universe Earth C-137, Rick discovered a special form of magnetic force between two balls if they are put in his new invented basket. Rick has `n` empty baskets, the `ith` basket is at `position[i]`, Morty has `m` balls and needs to distribute the balls into the baskets such that the **minimum magnetic force** between any two balls is **maximum**.

Rick stated that magnetic force between two different balls at positions `x` and `y` is `|x - y|`.

Given the integer array `position` and the integer `m`. Return _the required force_.

You are given an array `position`, where each value is the location of a basket. You are also given an integer `m`, the ==number of balls== you must place into these baskets (one ball per basket, at most).

The magnetic force between two balls placed at positions `x` and `y` is `|x - y|`.

You need to place all `m` balls into baskets so that the **smallest** force between any two balls is as **large** as possible. Return that maximum possible value of the minimum force.

##### **LOGIC :**

1. Forget balls and baskets for a moment. Think of ==chairs in a row==, and people who want to sit far apart from each other.
2. You have chairs at these positions: 1, 2, 3, 4, 7. You need to seat 3 people. You want to choose seats so that the ==person sitting closest to another person is still as far away as possible==. That's it - that's the whole goal in plain words.

### Example

```
position = [1, 2, 3, 4, 7], m = 3
Output: 3
```

If you place balls at 1, 4, and 7, the pairwise distances are 3, 3, and 6. The smallest of these is 3, and no arrangement of 3 balls can make the smallest distance any larger than 3.

## Why This Is a "Binary Search on the Answer" Problem

This problem does not ask you to search through the `position` array directly. Instead, it asks you to search through the space of **possible answers** - that is, the possible values of "minimum force."

Here is the key idea:

- The smallest possible force we could ever achieve is `1` (if we squeeze balls into adjacent baskets).
- The largest possible force we could ever achieve is `position[last] - position[first]` (placing only two balls, one at each end).
- If a certain force value `d` is achievable (meaning we CAN place all `m` balls with every pair at least `d` apart), then any smaller force value is also achievable, because spacing balls further apart only makes placement easier.
- This means the set of achievable force values looks like: `true, true, true, ..., true, false, false, false`. There is a clear boundary.

Whenever a problem has this "achievable up to a point, then not achievable" shape, we can binary search on the answer value itself instead of on the array indices.
## The Plan

1. **Sort** the `position` array. This is required because we are reasoning about distances between neighbouring baskets, and that only makes sense in sorted order.
2. **Binary search** on the candidate force value `d`, between `low = 1` and `high = position[last] - position[first]`.
3. For each candidate `d`, use a **greedy check function** `canPlace(d)` that answers: "If every pair of balls must be at least `d` apart, can we fit all `m` balls into the baskets?"
    - Always place the first ball in the first basket.
    - Walk through the remaining baskets in order. Place a ball in a basket only if it is at least `d` away from the last placed ball.
    - Count how many balls you managed to place. If it's `>= m`, then `d` is achievable.
4. If `d` is achievable, it means we might be able to do even better, so search the upper half (`low = d + 1`). If `d` is not achievable, we asked for too much, so search the lower half (`high = d - 1`).
5. The answer is the largest `d` for which `canPlace(d)` returned true.

## Why the Greedy Check Works

For a **fixed** minimum distance `d`, the greedy strategy of "place a ball as early as possible, then skip ahead until you find the next basket at least `d` away" is optimal. This is because placing a ball as early as possible only ever leaves _more_ room for the remaining balls, never less. So there is no better way to fit more balls in for that fixed `d` than the greedy approach.
[[Greedy Feasibility Check]]
## C++ Code

```cpp
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    // Checks whether we can place at least m balls
    // such that every pair of adjacent placed balls
    // is at least 'minDistance' apart.
    bool canPlaceBalls(vector<int>& position, int m, int minDistance) {
        int ballsPlaced = 1;          // first ball always goes in the first basket
        int lastBallPosition = position[0];

        for (int i = 1; i < position.size(); i++) {
            // Only place a ball here if it is far enough from the last one placed
            if (position[i] - lastBallPosition >= minDistance) {
                ballsPlaced++;
                lastBallPosition = position[i];
            }

            // Early exit: we already have enough balls placed
            if (ballsPlaced >= m) {
                return true;
            }
        }

        return ballsPlaced >= m;  //"at least m" and "exactly m"
    }

    int maxDistance(vector<int>& position, int m) {
        sort(position.begin(), position.end());

        int low = 1;                                     // smallest possible force
        int high = position.back() - position.front();   // largest possible force
        int bestForce = 0;

        while (low <= high) {
            int midForce = low + (high - low) / 2;   // avoids overflow, safer than (low+high)/2

            if (canPlaceBalls(position, m, midForce)) {
                // midForce works, so try for something even larger
                bestForce = midForce;
                low = midForce + 1;
            } else {
                // midForce is too ambitious, try smaller
                high = midForce - 1;
            }
        }

        return bestForce;
    }
};
```

## Walkthrough on the Example

`position = [1, 2, 3, 4, 7]`, `m = 3` (already sorted)

- Search range: `low = 1`, `high = 7 - 1 = 6`
- Try `mid = 3`: Place at 1, then 4 (since 4-1=3 ≥ 3), then 7 (7-4=3 ≥ 3). That's 3 balls placed. Achievable → `bestForce = 3`, search `low = 4`.
- Try `mid = 5`: Place at 1, then need position ≥ 6, only 7 qualifies. That's only 2 balls. Not achievable → search `high = 3`.
- `low (4) > high (3)`, loop ends.
- Answer: `bestForce = 3`. Matches the expected output.

## Complexity

- **Time:** `O(n log n)` for sorting, plus `O(n log(maxForce))` for the binary search (each check scans the array once). Overall `O(n log n + n log(maxForce))`.
- **Space:** `O(1)` extra space (ignoring the space used for sorting).

