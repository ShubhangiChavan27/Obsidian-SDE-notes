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

## Approach 1: Brute Force

### Logic Explanation

Every rectangle in the histogram is made from a range of consecutive bars, from a start index `startIndex` to an end index `endIndex`. Its height is the shortest bar in that range, and its width is the number of bars in the range.

So we can try every possible range and keep the largest area:

1. Choose a start index `startIndex` from 0 to n - 1.
2. Move the end index `endIndex` from `startIndex` to n - 1.
3. While moving, keep the smallest height seen so far in `minHeight`. (We do not need to scan the range again each time. We only compare `minHeight` with the new bar.)
4. Area of this range = `minHeight * (endIndex - startIndex + 1)`.
5. Update `maxArea` if this area is larger.

A simpler but slower way is to find the minimum of each range by scanning it again. That makes the time O(n^3). Keeping a running `minHeight` reduces it to O(n^2).

### Complexity

|Type|Value|Reason|
|---|---|---|
|Time|O(n^2)|Two loops, one for the start and one for the end|
|Space|O(1)|Only a few variables are used|

This is too slow when n is large (for example n = 100000), so it gives Time Limit Exceeded on most platforms.

### C++ Code (Brute Force)

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

class SolutionBruteForce {
public:
    int largestRectangleArea(vector<int>& heights) {
        int barCount = heights.size();
        int maxArea = 0;

        // Try every starting bar
        for (int startIndex = 0; startIndex < barCount; startIndex++) {

            // Smallest bar height in the current range
            int minHeight = heights[startIndex];

            // Extend the range one bar at a time to the right
            for (int endIndex = startIndex; endIndex < barCount; endIndex++) {

                // The shortest bar limits the height of the rectangle
                minHeight = min(minHeight, heights[endIndex]);

                int rectangleWidth = endIndex - startIndex + 1;
                int area = minHeight * rectangleWidth;

                maxArea = max(maxArea, area);
            }
        }

        return maxArea;
    }
};

int main() {
    SolutionBruteForce solution;
    vector<int> heights = {2, 1, 5, 6, 2, 3};
    cout << solution.largestRectangleArea(heights) << endl; // Output: 10
    return 0;
}
```

### Dry Run (Brute Force)

Input: `heights = [2, 1, 5, 6, 2, 3]`, so `barCount = 6`. Start: `maxArea = 0`.

|startIndex|endIndex|minHeight|width|area|maxArea|
|---|---|---|---|---|---|
|0|0|2|1|2|2|
|0|1|1|2|2|2|
|0|2|1|3|3|3|
|0|3|1|4|4|4|
|0|4|1|5|5|5|
|0|5|1|6|6|6|
|1|1|1|1|1|6|
|1|2|1|2|2|6|
|1|3|1|3|3|6|
|1|4|1|4|4|6|
|1|5|1|5|5|6|
|2|2|5|1|5|6|
|2|3|5|2|10|10|
|2|4|2|3|6|10|
|2|5|2|4|8|10|
|3|3|6|1|6|10|
|3|4|2|2|4|10|
|3|5|2|3|6|10|
|4|4|2|1|2|10|
|4|5|2|2|4|10|
|5|5|3|1|3|10|

Final answer: `maxArea = 10`. The best range is `startIndex = 2` to `endIndex = 3` (bars 5 and 6).

## Approach 2: Monotonic Stack (Optimal)

### Logic Explanation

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

### C++ Code (Monotonic Stack)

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

### Dry Run (Monotonic Stack)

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

## Comparison

|Approach|Time|Space|Note|
|---|---|---|---|
|Brute Force|O(n^2)|O(1)|Easy to write, too slow for large n|
|Monotonic Stack (Optimal)|O(n)|O(n)|Best solution, expected in interviews|

## Key Points to Remember

- Use a stack of indexes (not heights), because we need the index to calculate the width.
- Pop when the current bar is shorter than the top bar. The popped bar's height is the rectangle height.
- Width formula: `currentIndex - indexStack.top() - 1`, or `currentIndex` when the stack is empty.
- The extra bar of height 0 at the end clears the stack.
- Related problem: Maximal Rectangle (it uses this solution for each row of a matrix).