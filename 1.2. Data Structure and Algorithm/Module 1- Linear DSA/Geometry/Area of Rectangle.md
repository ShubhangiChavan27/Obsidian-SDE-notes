![[Rectangle area.png]]
## Problem

When two rectangles overlap, adding their areas directly counts the overlapping part twice. To get the correct total area, we must subtract the overlap once:

```
Total Area = Area1 + Area2 - OverlapArea
```

## Key Idea

If two rectangles overlap, the overlapping region is _also_ a rectangle. So we can find its width and height using the same corner logic, just applied differently.

## Step 1: Understand Rectangle Corners

Each rectangle has:

- Bottom-left corner: (x1, y1)
- Top-right corner: (x2, y2)

So `x1` and `x2` are the left and right edges, and `y1` and `y2` are the bottom and top edges.

## Step 2: Find the Overlapping Rectangle's Edges

Think of two rectangles lying on top of each other. The overlapping rectangle's edges are formed like this:

- **Left edge of overlap** = the _rightmost_ of the two left edges → `max(ax1, bx1)`
- **Right edge of overlap** = the _leftmost_ of the two right edges → `min(ax2, bx2)`
- **Bottom edge of overlap** = the _topmost_ of the two bottom edges → `max(ay1, by1)`
- **Top edge of overlap** = the _bottommost_ of the two top edges → `min(ay2, by2)`
### Why max for left edge, min for right edge?

Picture two rectangles side by side, overlapping in the middle.

```
Rectangle A: left = -3, right = 3
Rectangle B: left = 0,  right = 9
```

The overlap can only start where _both_ rectangles are present. Rectangle A doesn't exist before x = -3, and Rectangle B doesn't exist before x = 0. So the overlap must start at the later of the two starting points: `max(-3, 0) = 0`.

Similarly, the overlap must end at the earlier of the two ending points, because past that point at least one rectangle has already ended: `min(3, 9) = 3`.

The same reasoning applies to the y-axis (bottom and top edges), just using `ay1, ay2, by1, by2` instead.

## Step 3: Calculate Overlap Width and Height

```
overlapWidth  = min(ax2, bx2) - max(ax1, bx1)
overlapHeight = min(ay2, by2) - max(ay1, by1)
```

> **Overlap = common ending point − common starting point**
    or
> **Overlap = earliest end − latest/later start**

==Why max for beginning?== The overlap cannot start before BOTH rectangles have started.
==Why min for ending?== The overlap cannot continue after either rectangle ends.
And that's why we use **`max` at the beginning and `min` at the end**.

## Step 4: Check If the Rectangles Actually Overlap

If `overlapWidth` or `overlapHeight` comes out to **zero or negative**, the rectangles don't truly overlap (they might just touch at an edge, or not touch at all). In this case, treat the overlap area as 0.

```cpp
int overlapArea = 0;
if (overlapWidth > 0 && overlapHeight > 0) {
    overlapArea = overlapWidth * overlapHeight;
}
```

## Worked Example

```
Rectangle A: (-3, 0) to (3, 4)
Rectangle B: (0, -1) to (9, 2)
```

**Overlap edges:**

- Left = max(-3, 0) = 0
- Right = min(3, 9) = 3
- Bottom = max(0, -1) = 0
- Top = min(4, 2) = 2

**Overlap width** = 3 - 0 = 3 **Overlap height** = 2 - 0 = 2 **Overlap area** = 3 × 2 = 6

**Final Answer:**

```
Area1 = 6 × 4 = 24
Area2 = 9 × 3 = 27
Total = 24 + 27 - 6 = 45 ✔
```

## One-Line Mental Model

> The overlap always shrinks inward from both sides — take the tighter (max) start and the tighter (min) end, on both axes.

## Full Corrected Code

```cpp
class RectangleArea {
public:
    int AreaofRectangle(int x1, int y1, int x2, int y2) {
        int length = abs(y2 - y1);  //end-start
        int width = abs(x2 - x1);   //end-start
        return length * width;
    }

    int solve(int ax1, int ay1, int ax2, int ay2, int bx1, int by1, int bx2, int by2) {
        int area1 = AreaofRectangle(ax1, ay1, ax2, ay2);
        int area2 = AreaofRectangle(bx1, by1, bx2, by2);

        int overlapWidth = min(ax2, bx2) - max(ax1, bx1);
        int overlapHeight = min(ay2, by2) - max(ay1, by1);

        int overlapArea = 0;
        if (overlapWidth > 0 && overlapHeight > 0) {
            overlapArea = overlapWidth * overlapHeight;
        }

        return area1 + area2 - overlapArea;
    }
};
```

# Bug: Negative × Negative Overlap (Rectangle Area Problem)

**Folder:** Errors > Logic > Negative Times Negative (False Overlap)

## The Bug

When checking if two rectangles overlap, the overlap width and overlap height must each be checked for a **negative value individually**, before multiplying them together. Checking only the final product, or multiplying first and checking sign after, can produce a wrong answer.

## Failing Test Case

```
Rectangle A: (-2,-2) to (2,2)
Rectangle B: (3,3) to (4,4)

Expected Output: 17
Buggy Output:    16
```

These two rectangles are **diagonally separated** — B is completely to the right of and above A. They do not overlap at all.

## Why It Failed

```
overlapWidth  = min(2, 4) - max(-2, 3) = 2 - 3 = -1
overlapHeight = min(2, 4) - max(-2, 3) = 2 - 3 = -1
```

Both values are negative on their own, which correctly signals "no overlap" on each axis.

**The danger:** if the code multiplies these two negative numbers together _before_ checking their sign:

```
overlapArea = (-1) × (-1) = 1   ❌ WRONG — negative × negative = positive
```

This falsely suggests an overlap area of 1, which then gets wrongly subtracted:

```
Area1 + Area2 - overlapArea = 16 + 1 - 1 = 16   ❌ (should be 17)
```

## The Fix

Clamp **each dimension to 0 individually**, before multiplying — never rely on checking the sign of the final product.

```cpp
long overlapWidth  = max((long)(min(ax2, bx2) - max(ax1, bx1)), 0L);
long overlapHeight = max((long)(min(ay2, by2) - max(ay1, by1)), 0L);
long overlapArea   = overlapWidth * overlapHeight;
```

With this fix:

```
overlapWidth  = max(-1, 0) = 0
overlapHeight = max(-1, 0) = 0
overlapArea   = 0 × 0 = 0

Total = 16 + 1 - 0 = 17   ✔ Correct
```

## Key Takeaway

> When two quantities must each independently be non-negative before combining them, clamp them **separately first**, then combine. Never combine first and inspect the sign of the result — ==two negatives can silently cancel out and hide the exact problem== you were checking for.

This is the same principle as `max(x, 0) * max(y, 0)` — used in the original reference solution — rather than `if (x > 0 && y > 0) area = x * y`. Both are correct **only if written carefully**, but the "clamp each value to 0 first" version is more robust because it removes the possibility of a sign-cancellation bug entirely.
# Rectangle Area — Final Working Solution

**Status:** ✅ All 5 test cases passed

```cpp
class RectangleArea {
public:
    int solve(int ax1, int ay1, int ax2, int ay2, int bx1, int by1, int bx2, int by2) {
        // END - START
        int area1 = (ax2 - ax1) * (ay2 - ay1);
        int area2 = (bx2 - bx1) * (by2 - by1);

        int intersection_area
            = max((min(ax2, bx2) - max(ax1, bx1)), 0)
            * max((min(ay2, by2) - max(ay1, by1)), 0);

        return area1 + area2 - intersection_area;
    }
};
```

## Why This Version Works (and the Earlier One Didn't)

This looks almost identical to earlier attempts, but there is one critical difference in **where the clamp to 0 happens**.

### The earlier bug

```cpp
int overlapWidth = min(ax2,bx2) - max(ax1,bx1);
int overlapHeight = min(ay2,by2) - max(ay1,by1);
// clamp checked only at the very end, or not per-dimension
```

If both `overlapWidth` and `overlapHeight` were negative (rectangles diagonally separated, no overlap on either axis), multiplying two negatives produced a **false positive** overlap area, breaking the result.

### The fix in this version

```cpp
max((min(ax2,bx2) - max(ax1,bx1)), 0)   // clamp width to 0 FIRST
*
max((min(ay2,by2) - max(ay1,by1)), 0)   // clamp height to 0 FIRST
```

Each dimension is individually clamped to 0 **before** multiplying. So:

- If width is negative → becomes 0
- If height is negative → becomes 0
- `0 × anything = 0`, so there is never a false positive from two negatives cancelling out

## Key Principle

> When two values must each independently be non-negative before being combined (multiplied), **clamp each one to 0 separately, then combine**. Never combine first and inspect the sign of the result afterward — two negative values can multiply into a misleading positive number.

## Trace Through Known Test Cases

**Case 1:** A(-3,0)-(3,4), B(0,-1)-(9,2) → Expected 45

- area1 = 6×4 = 24, area2 = 9×3 = 27
- intersection_width = max(min(3,9)-max(-3,0), 0) = max(3, 0) = 3
- intersection_height = max(min(4,2)-max(0,-1), 0) = max(2, 0) = 2
- intersection_area = 3×2 = 6
- Result = 24+27-6 = **45** ✔

**Case 2:** Identical rectangles A(-2,-2)-(2,2), B(-2,-2)-(2,2) → Expected 16

- area1 = area2 = 16
- intersection = 4×4 = 16
- Result = 16+16-16 = **16** ✔

**Case 3 (the one that exposed the bug):** A(-2,-2)-(2,2), B(3,3)-(4,4) → Expected 17

- area1 = 16, area2 = 1
- intersection_width = max(min(2,4)-max(-2,3), 0) = max(-1, 0) = **0** (clamped, no false positive)
- intersection_height = max(-1, 0) = **0**
- intersection_area = 0×0 = 0
- Result = 16+1-0 = **17** ✔

