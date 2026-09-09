# Transpose Matrix — Wrong Output Dimensions

## The Bug

When transposing a non-square matrix, the output vector was created with the same dimensions as the input, instead of swapped dimensions.

```cpp
// Wrong
int rows = matrix.size();
int columns = matrix[0].size();
vector<vector<int>> output(rows, vector<int>(columns));   // should be swapped

for (int i = 0; i < rows; i++) {
    for (int j = 0; j < columns; j++) {
        output[i][j] = matrix[j][i];   // matrix[j] can go out of range
    }
}
```

## Why It Fails

- The transpose of an `rows x columns` matrix must be `columns x rows`.
- `output` was sized `rows x columns` — the same as the input — so it has the wrong shape.
- Inside the loop, `matrix[j][i]` lets `j` climb as high as `columns - 1`. If `columns > rows`, this reaches past the last row of `matrix`, which is undefined behavior (often a crash or garbage values).

## The Fix

```cpp
int rows = matrix.size();
int columns = matrix[0].size();
vector<vector<int>> output(columns, vector<int>(rows));   // swapped

for (int i = 0; i < rows; i++) {
    for (int j = 0; j < columns; j++) {
        output[j][i] = matrix[i][j];   // read normally, write swapped
    }
}
```

**Key idea:** read `matrix` in its natural `[row][col]` order, and place the value into the swapped position `output[col][row]`.

## Test Case That Exposes the Bug

```
matrix = [[1,2,3],
          [4,5,6]]
```

Expected transpose:

```
[[1,4],
 [2,5],
 [3,6]]
```

With the buggy version, `output` is sized `2 x 3` instead of `3 x 2`, and the loop tries to read `matrix[2][...]`, which doesn't exist (matrix only has 2 rows) — this crashes or gives wrong results.

## Takeaway

Whenever a problem swaps rows and columns (transpose, rotate, etc.), ==always size the output vector using the **swapped** dimensions, not the original ones.== Sizing errors like this are a common source of out-of-bounds access in vector-of-vector problems.