## Problem

Given a positive integer `n`, create an `n x n` matrix. Fill it with the numbers `1` to `n*n` in spiral order (clockwise, starting from the top-left corner).

**Example 1**

```
Input: n = 3
Output: [[1,2,3],[8,9,4],[7,6,5]]
```

**Example 2**

```
Input: n = 1
Output: [[1]]
```

## What was missing in my first code

> [!warning] Three problems
> 
> 1. **The matrix had no size.** `spiralMatrix` was empty, and `push_back` only adds at the end. It cannot place a value at a chosen row and column.
> 2. **There was no counter.** One variable must start at `1` and grow by one after every write.
> 3. **Three loops were empty**, and `push_back(1)` had no semicolon.

> [!tip] What was already correct The four boundary variables (`rowStart`, `rowEnd`, `colStart`, `colEnd`) and the `while` loop were correct. Only the filling part was missing.

## Logic explanation

Think of the matrix as layers, like an onion. Each pass of the `while` loop fills one full layer. After each side is filled, that boundary moves inward.

|Step|Direction|Fixed side|Loop variable|After the loop|
|---|---|---|---|---|
|1|Left to right|row `rowStart`|column `colStart` to `colEnd`|`rowStart++`|
|2|Top to bottom|column `colEnd`|row `rowStart` to `rowEnd`|`colEnd--`|
|3|Right to left|row `rowEnd`|column `colEnd` down to `colStart`|`rowEnd--`|
|4|Bottom to top|column `colStart`|row `rowEnd` down to `rowStart`|`colStart++`|

Rules:

- In every step, write `currentValue` at the position, then increase it by 1.
- Steps 3 and 4 need an `if` check. In the middle of the matrix, the row or column may already be used up. Without the check, the same cells would be written twice.
- The loop stops when the boundaries cross each other. At that point, all cells are filled.

## Code (C++)

```cpp
class Solution {
public:
    vector<vector<int>> generateMatrix(int n) {
        // Create an n x n matrix, with every cell set to 0 at the start
        vector<vector<int>> spiralMatrix(n, vector<int>(n, 0));

        // The four boundaries of the layer we are filling now
        int rowStart = 0, colStart = 0;
        int rowEnd = n - 1, colEnd = n - 1;

        // The next number to write. It goes from 1 up to n*n
        int currentValue = 1;

        while (rowStart <= rowEnd && colStart <= colEnd) {
            // 1. Top row: left to right
            for (int col = colStart; col <= colEnd; col++) {
                spiralMatrix[rowStart][col] = currentValue++;
            }
            rowStart++;

            // 2. Right column: top to bottom
            for (int row = rowStart; row <= rowEnd; row++) {
                spiralMatrix[row][colEnd] = currentValue++;
            }
            colEnd--;

            // 3. Bottom row: right to left (only if a row is left)
            if (rowStart <= rowEnd) {
                for (int col = colEnd; col >= colStart; col--) {
                    spiralMatrix[rowEnd][col] = currentValue++;
                }
                rowEnd--;
            }

            // 4. Left column: bottom to top (only if a column is left)
            if (colStart <= colEnd) {
                for (int row = rowEnd; row >= rowStart; row--) {
                    spiralMatrix[row][colStart] = currentValue++;
                }
                colStart++;
            }
        }
        return spiralMatrix;
    }
};
```

## Dry run for n = 3

Start: `rowStart = 0, rowEnd = 2, colStart = 0, colEnd = 2, currentValue = 1`

|Step|Cells written (row, col)|Values|Boundaries after|
|---|---|---|---|
|Top row|(0,0) (0,1) (0,2)|1, 2, 3|`rowStart = 1`|
|Right column|(1,2) (2,2)|4, 5|`colEnd = 1`|
|Bottom row|(2,1) (2,0)|6, 7|`rowEnd = 1`|
|Left column|(1,0)|8|`colStart = 1`|
|Top row (second pass)|(1,1)|9|`rowStart = 2`|
|Other steps|none, the ranges are empty||loop ends|

Final matrix:

```
1 2 3
8 9 4
7 6 5
```

This matches the expected output `[[1,2,3],[8,9,4],[7,6,5]]`.

## Complexity

- **Time:** O(n²), because each cell is written exactly once.
- **Space:** O(1) extra, not counting the output matrix.

## Key idea to remember

> [!important] To place values by position, create the matrix with its full size first. Then use one counter that increases after every write.

## Related patterns

- Spiral Matrix (read the values instead of writing them) [[Spiral Matrix Traversal m x n]]
- Rotate Image
- Any problem that moves in layers with four shrinking boundaries