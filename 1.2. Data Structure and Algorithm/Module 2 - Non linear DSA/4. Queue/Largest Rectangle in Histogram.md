## Problem

Given an array of integers `heights` that represents the bar heights of a histogram, where the width of each bar is `1`, return the area of the largest rectangle in the histogram.

## What is a Histogram?

A histogram is a chart made of vertical bars placed side by side, with no gaps between them. The height of each bar shows a value (for example, how many times something happened). In this problem, every bar has width `1`, so the array `[2, 1, 5, 6, 2, 3]` means six bars with these heights, one after another.

```
        6
      5 #
      # #       3
2     # #   2   #
# 1   # #   #   #
# #   # #   #   #
```

A rectangle inside the histogram must be made from consecutive bars. Its height is limited by the shortest bar in that range.

```
area = (shortest bar in the range) x (number of bars in the range)
```

## Example

- Input: `heights = [2, 1, 5, 6, 2, 3]`
- Output: `10`
- Reason: The bars with heights 5 and 6 are next to each other. The shortest of them is 5, and there are 2 bars, so the area is 5 x 2 = 10.

## Logic Explanation

### Simple idea (slow)

For every bar, treat it as the shortest bar of a rectangle. Find how far the rectangle can extend to the left and to the right, while the bars are not shorter than it. This takes O(n^2) time in the worst case.

### Better idea (monotonic stack)

We keep a stack of bar indexes. The heights of these bars always go up from the bottom of the stack to the top (this is called a monotonic increasing stack).

1. Go through the bars from left to right.
2. If the current bar is taller than (or equal to) the bar at the top of the stack, push the current index. The rectangle of the top bar can still grow to the right.
3. If the current bar is shorter than the top bar, the top bar cannot grow to the right any more. So we pop it and calculate its area:
    - `height` = height of the popped bar.
    - Right edge = current index `i` (first shorter bar on the right).
    - Left edge = the new top of the stack (first shorter bar on the left). If the stack is empty, there is no shorter bar on the left.
    - `width` = `i - leftEdge - 1`, or `i` if the stack is empty.
4. Keep popping while the current bar is shorter than the top bar.
5. At the end, we use a bar of height `0` at index `n` (a sentinel). This forces all remaining bars out of the stack so that their areas are also calculated.

Each index is pushed once and popped once, so the work is linear.

### Complexity

|Type|Value|Reason|
|---|---|---|
|Time|O(n)|Each index is pushed and popped one time|
|Space|O(n)|The stack can hold all indexes|

## C++ Code

```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <algorithm>
using namespace std;

class Solution {
public:
    int largestRectangleArea(vector<int>& heights) {
        int barCount = heights.size();
        int maxArea = 0;

        // Stack stores indexes of bars.
        // Heights of these bars are always in increasing order.
        stack<int> indexStack;

        // Go up to barCount (one extra step) to act as a bar of height 0.
        // This empties the stack at the end.
        for (int currentIndex = 0; currentIndex <= barCount; currentIndex++) {

            // The extra step uses height 0, so every remaining bar gets popped.
            int currentHeight = (currentIndex == barCount) ? 0 : heights[currentIndex];

            // Current bar is shorter than the top bar:
            // the top bar cannot extend to the right any more.
            while (!indexStack.empty() && currentHeight < heights[indexStack.top()]) {
                int poppedHeight = heights[indexStack.top()];
                indexStack.pop();

                // If the stack is empty, the popped bar was the shortest
                // so far, so its rectangle starts from index 0.
                // Otherwise, the new top is the first shorter bar on the left.
                int rectangleWidth;
                if (indexStack.empty()) {
                    rectangleWidth = currentIndex;
                } else {
                    rectangleWidth = currentIndex - indexStack.top() - 1;
                }

                int area = poppedHeight * rectangleWidth;
                maxArea = max(maxArea, area);
            }

            // Push the current index (nothing to push for the extra step,
            // but it does no harm since we stop right after).
            indexStack.push(currentIndex);
        }

        return maxArea;
    }
};

int main() {
    Solution solution;
    vector<int> heights = {2, 1, 5, 6, 2, 3};
    cout << solution.largestRectangleArea(heights) << endl; // Output: 10
    return 0;
}
```

> Note: In the last step (`currentIndex == barCount`), the push at the end of the loop adds index `barCount` to the stack, but the loop ends right after, so it does not affect the answer. Also, `heights[indexStack.top()]` is never read for this index.

## Dry Run

Input: `heights = [2, 1, 5, 6, 2, 3]`, so `barCount = 6`.

Start: `indexStack = []`, `maxArea = 0`.

|Step|currentIndex|currentHeight|What happens|Stack after (indexes)|maxArea|
|---|---|---|---|---|---|
|1|0|2|Stack is empty. Push 0.|[0]|0|
|2|1|1|1 < 2 (height of index 0). Pop 0: height 2, stack empty, width = 1, area = 2. Push 1.|[1]|2|
|3|2|5|5 is not less than 1. Push 2.|[1, 2]|2|
|4|3|6|6 is not less than 5. Push 3.|[1, 2, 3]|2|
|5|4|2|2 < 6. Pop 3: height 6, top is 2, width = 4 - 2 - 1 = 1, area = 6. Then 2 < 5. Pop 2: height 5, top is 1, width = 4 - 1 - 1 = 2, area = 10. Push 4.|[1, 4]|10|
|6|5|3|3 is not less than 2. Push 5.|[1, 4, 5]|10|
|7|6 (extra)|0|0 < 3. Pop 5: height 3, top is 4, width = 6 - 4 - 1 = 1, area = 3. Pop 4: height 2, top is 1, width = 6 - 1 - 1 = 4, area = 8. Pop 1: height 1, stack empty, width = 6, area = 6.|[]|10|

Final answer: `maxArea = 10`.

## Key Points to Remember

- Use a stack of indexes (not heights), because we need the index to calculate the width.
- Pop when the current bar is shorter than the top bar. The popped bar's height is the rectangle height.
- Width formula: `currentIndex - indexStack.top() - 1`, or `currentIndex` when the stack is empty.
- The extra bar of height 0 at the end clears the stack.
- Related problem: Maximal Rectangle (it uses this solution for each row of a matrix).