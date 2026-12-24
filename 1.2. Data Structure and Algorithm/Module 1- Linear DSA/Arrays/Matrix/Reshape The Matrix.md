## Problem

Given a matrix `mat` of size `m x n`, and two integers `r` and `c`, reshape the matrix into a new one of size `r x c`, keeping the elements in the same ==row-traversing order==.

If `r x c` does not have the same total number of elements as the original matrix, the reshape is not possible - return the original matrix unchanged.

## Key Idea

Think of the original matrix as one long flat list of elements, read row by row. If we number each element from `0` to `(row * column) - 1`, we can convert back and forth between a flat index and a 2D position using division and remainder:

- Row in original matrix: `k / column`
- Column in original matrix: `k % column`
- Row in new matrix: `k / c`
- Column in new matrix: `k % c`

This works because both matrices store the same elements in the same order - only the "width" used to wrap the row changes.

## Solution (C++)

```cpp
class MatrixReshape {
public:
    vector<vector<int>> solve(vector<vector<int>> input, int r, int c) {
        vector<vector<int>> reshape_matrix(r, vector<int>(c));
        int row = input.size();
        int column = input[0].size();

        if ((r * c) != (row * column)) {
            return input;
        } else {
            for (int i = 0; i < row * column; i++) {
                // Flatten the index
                int oldrow = i / column;
                int oldcolumn = i % column;
                int newrow = i / c;
                int newcolumn = i % c;
                reshape_matrix[newrow][newcolumn] = input[oldrow][oldcolumn];
            }
        }
        return reshape_matrix;
    }
};
```

## Mistake I Made Earlier (and fixed)

My first attempt tried to compute the flat position once, outside the loop, using a binary-search-style midpoint calculation. Then inside the loop, I incremented both `flatrow` and `flatcolumn` together on every step:

```cpp
flatrow++;
flatcolumn++;
```

This moves diagonally through the matrix instead of row by row, so the values ended up in the wrong places.

**The fix:** use a single counter `i` that walks through every element exactly once, from `0` to `row * column - 1`. Then compute the row and column separately for each matrix using ==division and remainder== - never increment them by hand.

**Runtime Error:**     `vector<vector<int>> reshapeMat()`
 In C++, you need to ==resize the new matrix before you can assign== values to its elements. Additionally, you're not actually initiating the dimensions of `reshapeMat`, so the program may lead to ==undefined behavior== when you attempt to ==access elements of an uninitialized vector==.

Here are the steps to correct it:

1. **Initialization:** Before you start assigning values, you should resize `reshapeMat` to `r` rows and `c` columns.
2. **Filling the values:** After resizing, you can assign the values as you’re currently attempting.

```
vector<vector<int>> reshapeMat(r, vector<int>(c));      // Resize reshape Matrix
```

## Complexity

- Time: O(row * column) - visit every element exactly once
- Space: O(row * column) - for the new reshaped matrix (not counting the output itself, extra space is O(1))

## Takeaway

When converting between two different-shaped 2D layouts holding the same elements in the same order, ==flatten to a single index first. Division and remainder== against the width handle the row/column split cleanly, with no manual counters to keep in sync.