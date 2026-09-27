**Problem Given an m x n binary matrix `mat`, return the number of special positions in `mat`.**

A position `(i, j)` is special if `mat[i][j] == 1` and all other elements in row `i` and column `j` are 0.

**Example**

```
mat = [[1,0,0],[0,0,1],[1,0,0]]
Output = 1
Explanation: (1, 2) is special because mat[1][2] == 1 and all other elements in row 1 and column 2 are 0.
```

---
## Errors > Syntax > Uninitialized Accumulator

**Buggy line:**

```cpp
int sum += input[i][j];
```

**Why it fails:**

- `int sum` declares `sum` fresh with no value.
- `+=` needs `sum` to already hold a value before adding to it.
- This does not compile, and even if it did, `sum` would reset every inner loop step instead of accumulating.

**Fix:** Declare and initialize the accumulator *before* the loop, not inside it.  

```cpp
int sum = 0;
for (int j = 0; j < column; j++) {
    sum += input[i][j];
}
```

---
## Errors > Logic > Swapped Loop Indices

**Buggy line (inside column loop):**

```cpp
for (int n = 0; n < column; n++) {
    for (int m = 0; m < row; m++) {
        sum += input[n][m];   // wrong
    }
}
```

Here `n` is meant to be the column index and `m` the row index, but `input[n][m]` reads it backwards - it accesses `input[column_index][row_index]` instead of `input[row_index][column_index]`.

**Fix:** `input[m][n]`, matching row index first, column index second.

---
## Working Solution (O(m·n) time, O(m+n) space)

```cpp
class NumSpecial {
public:
    int solve(vector<vector<int>> input) {
        int row = input.size();
        int column = input[0].size();

        vector<int> row_sum(row, 0);
        vector<int> column_sum(column, 0);

        for (int i = 0; i < row; i++)
            for (int j = 0; j < column; j++)
                row_sum[i] += input[i][j];

        for (int j = 0; j < column; j++)
            for (int i = 0; i < row; i++)
                column_sum[j] += input[i][j];

        int special = 0;
        for (int i = 0; i < row; i++)
            for (int j = 0; j < column; j++)
                if (input[i][j] == 1 && row_sum[i] == 1 && column_sum[j] == 1)
                    special++;

        return special;
    }
};
```

A position is special only if the cell is 1, and its row total and column total are both exactly 1 (that 1 being the cell itself).

---
## Optimized Solution (O(m·n) time, O(n) space)

```cpp
class NumSpecial {
public:
    int solve(vector<vector<int>> input) {
        int row = input.size();
        int column = input[0].size();

        vector<int> column_sum(column, 0);
        for (int i = 0; i < row; i++)
            for (int j = 0; j < column; j++)
                column_sum[j] += input[i][j];

        int special = 0;
        for (int i = 0; i < row; i++) {
            int rowTotal = 0;
            for (int j = 0; j < column; j++)
                rowTotal += input[i][j];

            if (rowTotal != 1) continue;   // skip rows that can't have a special position

            for (int j = 0; j < column; j++) {
                if (input[i][j] == 1 && column_sum[j] == 1) {
                    special++;
                    break;   // only one 1 in this row, stop scanning it
                }
            }
        }

        return special;
    }
};
```

**What changed:**

1. Dropped the ==`row_sum`== array - a row's sum is only needed while processing that row, so it is ==computed inline== instead of stored for all rows in advance. Extra space drops from O(m+n) to O(n).
2. `if (rowTotal != 1) continue;` skips columns-checking entirely for rows that cannot contain a special position.
3. `break` stops scanning a row as soon as its one 1 is found and confirmed special, since no other cell in that row can qualify.

[[Row Sum vs Column Sum in a Matrix]]

---
## Complexity Comparison

| Version          | Time   | Extra Space |
| ---------------- | ------ | ----------- |
| Original (fixed) | O(m·n) | O(m + n)    |
| Optimized        | O(m·n) | O(n)        |

Time complexity stays O(m·n) in both — every cell must be checked at least once, since there is no way to know if a cell is special without looking at its row and column. The optimization reduces memory and skips unnecessary comparisons, not the asymptotic time bound.