## Problem

Given an array `points` where `points[i] = [xi, yi]` is a point on the X-Y plane, return the maximum number of points that lie on the same straight line.

**Examples**

- `points = [[1,1],[2,2],[3,3]]` gives `3`
- `points = [[1,1],[3,2],[5,3],[4,1],[2,3],[1,4]]` gives `4`

**Constraints**

- 1 <= points.length <= 300
- -10^4 <= xi, yi <= 10^4
- All the points are unique.

## Logic

1. Two points always make a line. A third point is on the same line only if it has the same slope from the first point.
2. Take each point `i` as an **anchor**. For every point `j` after it, find the slope from `i` to `j`. Count how many points share each slope in a hash map.
3. Points with the same slope from the same anchor are on one line with the anchor. So for this anchor, the best line has `(highest count) + 1` points. The `+ 1` is the anchor itself.
4. The answer is the best value over all anchors.

We only look at points after `i` (`j > i`). A line is always found from its first point, so looking backward is not needed.

### Why not use a decimal slope (`dy / dx`)?

Decimal numbers are not exact. Two different slopes can look equal, and two equal slopes can look different. Also, a vertical line has `dx = 0`, so we cannot divide.

Instead, we store the slope as a pair of integers `(dx, dy)` and make it unique in two ways:

1. **Divide by the gcd.** `(2, 4)` and `(1, 2)` are the same slope. After dividing by the gcd, both become `(1, 2)`.
2. **Fix the sign.** `(1, -1)` and `(-1, 1)` are the same slope. We always make `dx` positive. If `dx` is zero (a vertical line), we make `dy` positive.

## Code

```cpp
class Solution {
public:
    int maxPoints(vector<vector<int>>& points) {
        int totalPoints = points.size();
        if (totalPoints <= 2) return totalPoints;  // 1 or 2 points are always on one line

        int answer = 1;

        for (int anchor = 0; anchor < totalPoints; anchor++) {
            // slope (as a reduced integer pair) -> number of points with that slope
            map<pair<int, int>, int> slopeCount;
            int bestFromAnchor = 0;

            for (int other = anchor + 1; other < totalPoints; other++) {
                int dx = points[other][0] - points[anchor][0];
                int dy = points[other][1] - points[anchor][1];

                // Step 1: divide by the gcd so equal slopes have the same pair
                int g = gcd(abs(dx), abs(dy));
                dx /= g;
                dy /= g;

                // Step 2: fix the sign so (1,-1) and (-1,1) become the same pair
                if (dx < 0 || (dx == 0 && dy < 0)) {
                    dx = -dx;
                    dy = -dy;
                }

                slopeCount[{dx, dy}]++;
                bestFromAnchor = max(bestFromAnchor, slopeCount[{dx, dy}]);
            }

            // + 1 for the anchor point itself
            answer = max(answer, bestFromAnchor + 1);
        }

        return answer;
    }
};
```

`gcd` is in the `<numeric>` header (C++17). Because all points are unique, `dx` and `dy` are never both zero, so `g` is never zero.

## Dry run 1

Input: `points = [[1,1],[2,2],[3,3]]`

**anchor = 0, point (1,1)**

|other|point|dx, dy|gcd|reduced|slopeCount|bestFromAnchor|
|---|---|---|---|---|---|---|
|1|(2,2)|1, 1|1|(1,1)|{(1,1):1}|1|
|2|(3,3)|2, 2|2|(1,1)|{(1,1):2}|2|

`answer = max(1, 2 + 1) = 3`

**anchor = 1, point (2,2)**

|other|point|dx, dy|gcd|reduced|slopeCount|bestFromAnchor|
|---|---|---|---|---|---|---|
|2|(3,3)|1, 1|1|(1,1)|{(1,1):1}|1|

`answer = max(3, 1 + 1) = 3`

**anchor = 2**: no points after it, so `bestFromAnchor = 0` and `answer` stays 3.

Output: `3`

## Dry run 2 (sign fix and vertical line)

Input: `points = [[1,1],[3,2],[5,3],[4,1],[2,3],[1,4]]`

**anchor = 0, point (1,1)**

|other|point|dx, dy|reduced|slopeCount|
|---|---|---|---|---|
|1|(3,2)|2, 1|(2,1)|{(2,1):1}|
|2|(5,3)|4, 2|(2,1)|{(2,1):2}|
|3|(4,1)|3, 0|(1,0)|{(2,1):2, (1,0):1}|
|4|(2,3)|1, 2|(1,2)|{(2,1):2, (1,0):1, (1,2):1}|
|5|(1,4)|0, 3|(0,1)|{(2,1):2, (1,0):1, (1,2):1, (0,1):1}|

`bestFromAnchor = 2`, so `answer = 3`.

Notice: `(1,4)` is a vertical line (`dx = 0`). It becomes `(0,1)`, not a division by zero.

**anchor = 1, point (3,2)**

|other|point|dx, dy|reduced|after sign fix|slopeCount|
|---|---|---|---|---|---|
|2|(5,3)|2, 1|(2,1)|(2,1)|{(2,1):1}|
|3|(4,1)|1, -1|(1,-1)|(1,-1)|{(2,1):1, (1,-1):1}|
|4|(2,3)|-1, 1|(-1,1)|dx < 0, so (1,-1)|{(2,1):1, (1,-1):2}|
|5|(1,4)|-2, 2|(-1,1)|dx < 0, so (1,-1)|{(2,1):1, (1,-1):3}|

`bestFromAnchor = 3`, so `answer = max(3, 3 + 1) = 4`.

The sign fix is what joins `(4,1)`, `(2,3)` and `(1,4)` into one group with the anchor `(3,2)`.

The remaining anchors cannot give more than 4, so the output is `4`.

## Complexity

- **Time:** O(n^2 log C). Two nested loops, and each step does one gcd (log of the coordinate size, `C`) and one map operation.
- **Space:** O(n). The map holds at most `n - 1` slopes for one anchor.

## Common mistakes

- Using `double` for the slope. It gives wrong results because of rounding.
- Dividing by `dx` when `dx = 0` (vertical line).
- Forgetting the sign fix, so `(1,-1)` and `(-1,1)` are counted as different slopes.
- Forgetting the `+ 1` for the anchor point.
- Resetting the answer for each anchor, or not clearing the map for each anchor. The map must be created inside the outer loop.