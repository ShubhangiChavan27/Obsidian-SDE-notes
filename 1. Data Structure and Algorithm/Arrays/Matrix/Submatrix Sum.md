![[Submatrix Sum I.png]]

![[Submatrix Sum II.png]]
# Submatrix Sum of All Submatrices

## Problem

Given an N x N (or general row x column) 2-D matrix, find the sum of all possible submatrices. Each submatrix's sum is added to a running total, over every possible submatrix in the matrix.
## Key Idea

Instead of generating every submatrix directly (very expensive), flip the question: for each individual cell, count how many submatrices contain that cell. Multiply the cell's value by that count, then add up over all cells.
## Counting How Many Submatrices Contain a Cell

For a cell at row i, column j (0-indexed) in a matrix with "row" rows and "column" columns:

A submatrix is defined by choosing a top row, a bottom row, a left column, and a right column, such that the chosen cell falls inside that range.

- Ways to choose the top row: i + 1
- Ways to choose the bottom row: row - i
- Ways to choose the left column: j + 1
- Ways to choose the right column: column - j

So:

count(i, j) = (i + 1) × (row - i) × (j + 1) × (column - j)
## Final Formula

total = sum over all i, j of arr[i][j] × count(i, j)
## Verification with Example

For the 2x2 all-ones matrix:

- (0,0): 1×2×1×2 = 4
- (0,1): 1×2×2×1 = 4
- (1,0): 2×1×1×2 = 4
- (1,1): 2×1×2×1 = 4

Total = 4 + 4 + 4 + 4 = 16. Matches expected output.

## C++ Solution

```cpp
class SubMatrixSum {
public:
    long long solve(vector<vector<int>> input) {
        int row = input.size();
        int column = input[0].size();
        long long sum = 0;
        for (int i = 0; i < row; i++) {
            for (int j = 0; j < column; j++) {
long long numberofsubmat = (long long)(i + 1) * (row - i) * (j + 1) * (column - j);
                sum += input[i][j] * numberofsubmat;
            }
        }
        return sum;
    }
};
```

### Notes on the code

- Return type and `sum` are `long long` instead of `int`, since the count and sum can grow larger than what a 32-bit int can hold, for bigger matrices.
- The `(long long)` cast on the first term of the multiplication forces the whole multiplication to happen in 64-bit arithmetic, avoiding silent overflow.
- The logic generalizes correctly to non-square (row x column) matrices, since the row-count part and column-count part of the formula are independent of each other.

## Complexity

- Time: O(row × column), since each cell is visited once with constant work per cell.
- Space: O(1) extra space.

Compare this to the brute-force approach of generating every submatrix and summing each one, which takes roughly O(N^6) time for an N x N matrix.

## Tags

#cpp #dsa #matrix #math