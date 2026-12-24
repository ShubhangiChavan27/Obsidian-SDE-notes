## Problem

Compute the sum of a matrix
primary diagonal (`j == i`) 
secondary diagonal (`j == column - 1 - i`)   since (i + j = n-1)

## Bugs Found

### 1. Assignment instead of comparison

```cpp
if(j=i)        // wrong — assigns i to j, always evaluates true (if i != 0)
if(j=row-i)    // same mistake
```

Fix: use `==` for comparison, not `=`.
Otherwise, gives integer overflow error.
### 2. Uninitialized variables

```cpp
int pd, sd;    // garbage values — undefined behavior
```

Fix: `int pd = 0, sd = 0;`

### 3. Wrong index formula for secondary diagonal

Secondary diagonal of an `n x n` matrix is `j == n - 1 - i`, **not** `j == row - i`. Using `row - i` is off by one and can go out of bounds (e.g. `input[0][row]` doesn't exist).

### 4. Sum computed inside the inner loop

Not incorrect (since `pd`/`sd` are running totals, the final value is still right), but wasteful. Compute the total once, after both loops finish.

### 5. `if` vs `else if` for the center element (odd-sized matrix)

- With `else if`: center element counted **once**, in `pd` only. Correct — no extra correction needed.
- With two separate `if`s: center element counted **twice** (once in `pd`, once in `sd`). Needs a subtraction fix at the end: `diagonalSum -= input[row/2][row/2]`.

**Preferred: keep `else if`** — simpler, avoids double-counting instead of fixing it up afterward.

## Corrected Code

```cpp
class MatrixDiagonalSum {
public:
    int solve(vector<vector<int>> input) {
        int row = input.size();
        int column = input[0].size();
        int pd = 0, sd = 0;

        for (int i = 0; i < row; i++) {
            for (int j = 0; j < column; j++) {
                if (j == i) {
                    pd += input[i][j];
                } else if (j == column - 1 - i) {
                    sd += input[i][j];
                }
            }
        }

        return pd + sd;
    }
};
```

## Key Takeaway

`=` vs `==` is an easy typo to miss because `if(j=i)` compiles fine — it just silently does the wrong thing. Always double check conditional statements for this.