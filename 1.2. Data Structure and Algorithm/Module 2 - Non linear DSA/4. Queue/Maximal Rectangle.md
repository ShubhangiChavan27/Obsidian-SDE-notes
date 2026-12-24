## Problem

Given a `rows x cols` binary `matrix` filled with `0`'s and `1`'s, find the largest rectangle containing only `1`'s and return its area.

## Example

Input:

```
matrix = [
  ["1","0","1","0","0"],
  ["1","0","1","1","1"],
  ["1","1","1","1","1"],
  ["1","0","0","1","0"]
]
```

Output: `6`

Reason: The rectangle that covers rows 1 to 2 and columns 2 to 4 contains only `1`'s. Its height is 2 and its width is 3, so the area is 2 x 3 = 6.

## Approach 1: Brute Force

### Logic Explanation

Every rectangle has a top-left corner. We try every cell that holds `1` as the top-left corner, and then grow the rectangle downward one row at a time.

1. First, build a helper table `rightRun[row][col]`. It stores how many `1`'s are in a row, starting at this cell and going to the right. This lets us know the width of a row segment in O(1) time.
2. For each cell `(startRow, startCol)` that holds `1`, move `currentRow` down from `startRow`.
3. At each row, the widest rectangle that can still fit is limited by the smallest `rightRun` value seen so far. Keep this in `minWidth`.
4. If `minWidth` becomes 0, stop. A `0` blocks the rectangle.
5. Area = `minWidth * (currentRow - startRow + 1)`. Update `maxArea`.

### Complexity

|Type|Value|Reason|
|---|---|---|
|Time|O(rows^2 x cols)|Each cell is a start, and we may go down all the rows|
|Space|O(rows x cols)|The `rightRun` table|

### C++ Code (Brute Force)

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

class SolutionBruteForce {
public:
    int maximalRectangle(vector<vector<char>>& matrix) {
        if (matrix.empty() || matrix[0].empty()) {
            return 0;
        }

        int rowCount = matrix.size();
        int colCount = matrix[0].size();
        int maxArea = 0;

        // rightRun[r][c] = number of consecutive '1's starting at (r, c) going right
        vector<vector<int>> rightRun(rowCount, vector<int>(colCount, 0));
        for (int row = 0; row < rowCount; row++) {
            for (int col = colCount - 1; col >= 0; col--) {
                if (matrix[row][col] == '1') {
                int nextRun = (col + 1 < colCount) ? rightRun[row][col + 1] : 0;
                    rightRun[row][col] = nextRun + 1;
                }
            }
        }

        // Try every cell as the top-left corner of a rectangle
        for (int startRow = 0; startRow < rowCount; startRow++) {
            for (int startCol = 0; startCol < colCount; startCol++) {

                if (matrix[startRow][startCol] == '0') {
                    continue; // A rectangle cannot start on a '0'
                }

                // Widest possible width for the current rectangle
                int minWidth = colCount;

                // Grow the rectangle downward one row at a time
                for (int currentRow = startRow; currentRow < rowCount; currentRow++) {

                    // The narrowest row limits the width of the rectangle
                    minWidth = min(minWidth, rightRun[currentRow][startCol]);

                    if (minWidth == 0) {
                        break; // A '0' blocks the rectangle, so stop growing
                    }

                    int rectangleHeight = currentRow - startRow + 1;
                    int area = minWidth * rectangleHeight;
                    maxArea = max(maxArea, area);
                }
            }
        }

        return maxArea;
    }
};

int main() {
    SolutionBruteForce solution;
    vector<vector<char>> matrix = {
        {'1', '0', '1', '0', '0'},
        {'1', '0', '1', '1', '1'},
        {'1', '1', '1', '1', '1'},
        {'1', '0', '0', '1', '0'}
    };
    cout << solution.maximalRectangle(matrix) << endl; // Output: 6
    return 0;
}
```

### Dry Run (Brute Force)

Step 1: Build `rightRun` for the example matrix.

|Row|Matrix|rightRun|
|---|---|---|
|0|1 0 1 0 0|1 0 1 0 0|
|1|1 0 1 1 1|1 0 3 2 1|
|2|1 1 1 1 1|5 4 3 2 1|
|3|1 0 0 1 0|1 0 0 1 0|

Step 2: For each top-left cell that holds `1`, grow downward. Example for `(startRow = 1, startCol = 2)`:

|currentRow|rightRun at (currentRow, 2)|minWidth|height|area|maxArea so far|
|---|---|---|---|---|---|
|1|3|3|1|3|3 (or more from earlier cells)|
|2|3|3|2|6|6|
|3|0|0|stop|-|6|

Step 3: Best area found from every top-left cell.

|Top-left (row, col)|Best area|Top-left (row, col)|Best area|
|---|---|---|---|
|(0, 0)|4|(2, 0)|5|
|(0, 2)|3|(2, 1)|4|
|(1, 0)|3|(2, 2)|3|
|(1, 2)|6|(2, 3)|2|
|(1, 3)|4|(2, 4)|1|
|(1, 4)|2|(3, 0)|1|
|||(3, 3)|1|

Final answer: `maxArea = 6`.

## Approach 2: Histogram + Monotonic Stack (Optimal)

### Logic Explanation

The key idea is to turn each row of the matrix into a histogram, and then use the solution of [[1.2. Data Structure and Algorithm/Module 2 - Non linear DSA/4. Queue/Largest Rectangle in Histogram]].

1. Keep an array `columnHeights` of size `cols`. For each column, it stores how many `1`'s are stacked in a straight line going up from the current row.
2. Go through the matrix row by row:
    - If `matrix[row][col]` is `'1'`, add 1 to `columnHeights[col]`.
    - If it is `'0'`, reset `columnHeights[col]` to 0 (the line of `1`'s is broken).
3. After updating a row, `columnHeights` is a histogram whose base is the current row. Any rectangle of `1`'s that ends at this row is a rectangle inside this histogram.
4. Calculate the largest rectangle in this histogram with the monotonic stack method. Update `maxArea`.

### Complexity

|Type|Value|Reason|
|---|---|---|
|Time|O(rows x cols)|Each row costs O(cols) for the update and O(cols) for the stack|
|Space|O(cols)|`columnHeights` and the stack|

### C++ Code (Optimal)

```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <algorithm>
using namespace std;

class Solution {
public:
    int maximalRectangle(vector<vector<char>>& matrix) {
        if (matrix.empty() || matrix[0].empty()) {
            return 0;
        }

        int rowCount = matrix.size();
        int colCount = matrix[0].size();
        int maxArea = 0;

// columnHeights[c] = number of continuous '1's ending at the current row in column c
        vector<int> columnHeights(colCount, 0);

        for (int row = 0; row < rowCount; row++) {

            // Update the histogram for this row
            for (int col = 0; col < colCount; col++) {
                if (matrix[row][col] == '1') {
                    columnHeights[col] += 1; // Bar grows
                } else {
                    columnHeights[col] = 0;  // Bar is broken by a '0'
                }
            }

            // Largest rectangle in this histogram
            maxArea = max(maxArea, largestRectangleInHistogram(columnHeights));
        }

        return maxArea;
    }

private:
    // Same solution as the note "Largest Rectangle in Histogram"
    int largestRectangleInHistogram(const vector<int>& heights) {
        int barCount = heights.size();
        int maxArea = 0;

        // Stack of indexes; the heights at these indexes are in increasing order
        stack<int> indexStack;

        // The extra step (currentIndex == barCount) acts as a bar of height 0
        for (int currentIndex = 0; currentIndex <= barCount; currentIndex++) {
            int currentHeight = (currentIndex == barCount) ? 0 : heights[currentIndex];

            while (!indexStack.empty() && currentHeight < heights[indexStack.top()]) {
                int poppedHeight = heights[indexStack.top()];
                indexStack.pop();

                // Width goes from the first shorter bar on the left
                // to the first shorter bar on the right (currentIndex)
                int rectangleWidth;
                if (indexStack.empty()) {
                    rectangleWidth = currentIndex;
                } else {
                    rectangleWidth = currentIndex - indexStack.top() - 1;
                }

                maxArea = max(maxArea, poppedHeight * rectangleWidth);
            }

            indexStack.push(currentIndex);
        }

        return maxArea;
    }
};

int main() {
    Solution solution;
    vector<vector<char>> matrix = {
        {'1', '0', '1', '0', '0'},
        {'1', '0', '1', '1', '1'},
        {'1', '1', '1', '1', '1'},
        {'1', '0', '0', '1', '0'}
    };
    cout << solution.maximalRectangle(matrix) << endl; // Output: 6
    return 0;
}
```

### Dry Run (Optimal)

Step 1: Build `columnHeights` row by row, and find the largest rectangle of each histogram.

|Row|Matrix row|columnHeights|Largest rectangle in this histogram|maxArea so far|
|---|---|---|---|---|
|0|1 0 1 0 0|[1, 0, 1, 0, 0]|1|1|
|1|1 0 1 1 1|[2, 0, 2, 1, 1]|3 (bars 1, 1 and 2 at columns 2 to 4, min height 1)|3|
|2|1 1 1 1 1|[3, 1, 3, 2, 2]|6 (columns 2 to 4, min height 2)|6|
|3|1 0 0 1 0|[4, 0, 0, 3, 0]|4 (column 0 alone, height 4)|6|

Step 2: Stack trace for row 2, `heights = [3, 1, 3, 2, 2]`, `barCount = 5`.

|currentIndex|currentHeight|What happens|Stack after|maxArea (this row)|
|---|---|---|---|---|
|0|3|Stack is empty. Push 0.|[0]|0|
|1|1|1 < 3. Pop 0: height 3, stack empty, width = 1, area = 3. Push 1.|[1]|3|
|2|3|3 is not less than 1. Push 2.|[1, 2]|3|
|3|2|2 < 3. Pop 2: height 3, top is 1, width = 3 - 1 - 1 = 1, area = 3. Push 3.|[1, 3]|3|
|4|2|2 is not less than 2. Push 4.|[1, 3, 4]|3|
|5 (extra)|0|Pop 4: height 2, top is 3, width = 1, area = 2. Pop 3: height 2, top is 1, width = 5 - 1 - 1 = 3, area = 6. Pop 1: height 1, stack empty, width = 5, area = 5.|[]|6|

Final answer: `maxArea = 6`.

## Comparison

|Approach|Time|Space|Note|
|---|---|---|---|
|Brute Force|O(rows^2 x cols)|O(rows x cols)|Easy to understand, slower for large matrices|
|Histogram + Monotonic Stack|O(rows x cols)|O(cols)|Best solution, expected in interviews|

## Key Points to Remember

- A matrix problem can often be turned into a known 1D problem. Here, each row becomes a histogram.
- `columnHeights[col]` grows by 1 on a `'1'` and resets to 0 on a `'0'`.
- The answer is the best histogram answer among all rows.
- The matrix has characters (`'1'` and `'0'`), not integers, so compare with `'1'`.
- Remember to handle an empty matrix.
- Related note: [[1.2. Data Structure and Algorithm/Module 2 - Non linear DSA/4. Queue/Largest Rectangle in Histogram]]