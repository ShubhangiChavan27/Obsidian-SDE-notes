## Problem

Given an `m x n` matrix where:

- Each row is sorted in ==non-decreasing(increasing/ascending)== order.
- The first integer of each row is greater than the last integer of the previous row.

Return `true` if `target` exists in the matrix, else `false`.

This second property means the matrix, read row by row, behaves like **one single sorted array**. That is what makes the O(log(m·n)) solution possible.

---

## Optimized Solution — Binary Search on Flattened Index

**Time: O(log(m·n)) | Space: O(1)**

```cpp
class SearchMatrix {
public:
    bool solve(vector<vector<int>>& input, int target) {
        if (input.empty() || input[0].empty()) return false;

        int m = input.size();
        int n = input[0].size();
        int low = 0, high = m * n - 1;

        while (low <= high) {
            int mid = low + (high - low) / 2;  // int mid= (low+high)/2;
            int row = mid / n;
            int col = mid % n;
            int value = input[row][col];

            if (value == target) {
                return true;
            } else if (value < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return false;
    }
};
```

### How it works

- Treat the matrix as a virtual 1D sorted array of size `m * n`, without actually flattening it.
- For a virtual index `mid`, ==convert back to 2D coordinates==:
    - `row = mid / n`
    - `col = mid % n`
- Run standard binary search over indices `0` to `m*n - 1`.

### Why it's correct

Because each row's first value is greater than the previous row's last value, reading the matrix ==left-to-right, top-to-bottom== gives one continuous non-decreasing sequence — exactly what ==binary search== needs.

### Why `mid = low + (high - low)/2` instead of `mid = (low + high) / 2`

Both formulas give the same midpoint mathematically ==(1-1/2=1/2)==, but they behave differently in C++.

- `(low + high) / 2` can **overflow**. `int` in C++ typically maxes out around `2,147,483,647`. If `low` and `high` are both large, their sum can exceed this limit _before_ the division happens, which is undefined behavior and can produce a negative or garbage `mid`.
- `low + (high - low) / 2` avoids this because `high - low` is just the size of the current search range — always smaller than `high` or `low` alone — so the intermediate value never overflows.

**Example:** `low = 1,500,000,000`, `high = 2,000,000,000`

- `low + high` = `3,500,000,000` → overflows a 32-bit `int`, giving a wrong `mid`.
- `high - low` = `500,000,000` → `/2 = 250,000,000` → `low + 250,000,000 = 1,750,000,000` → correct.

For this matrix problem specifically, overflow would only realistically happen if `m*n` reaches into the billions. But `low + (high - low) / 2` is the standard safe idiom for binary search in C++, so it's good practice to use it by default.

---

## Alternative Solution — Staircase Search

**Time: O(m + n) | Space: O(1)**

```cpp
class SearchMatrix {
public:
    bool solve(vector<vector<int>>& matrix, int target) {
        int i = 0;
        int j = matrix[0].size() - 1;

        while (i < matrix.size() && j >= 0) {
            if (matrix[i][j] == target)
                return true;

            if (matrix[i][j] < target)
                i++;                        //Move Down
            else
                j--;                        //Move Left
        }

        return false;
    }
};
```

### How it works

- Start at the **top-right corner**. 
- If current value equals target → found.
- If current value is smaller than target → the whole current row to the left is smaller too, so ==move down== (`i++`).
- If current value is larger than target → the whole current column below is larger too, so ==move left== (`j--`).
- Each step eliminates either a full row or a full column, giving O(m + n) total steps.
### Important distinction

This technique works on a **more general** matrix — one where each row is ==sorted== left to right AND each column is sorted top to bottom. It does **not** require the "first element of a row > last element of previous row" property. So it's more broadly applicable, but slower than binary search for this specific problem.

---
## Comparison

| Approach                         | Time        | Space | Requires flattened-sorted-array property?           |
| -------------------------------- | ----------- | ----- | --------------------------------------------------- |
| Staircase search                 | O(m + n)    | O(1)  | No — works on any row-sorted + column-sorted matrix |
| Binary search on flattened index | O(log(m·n)) | O(1)  | Yes                                                 |

**Example:** for a 1000×1000 matrix — staircase takes up to ~2000 steps, binary search takes ~20 steps.

**Takeaway:** If the problem explicitly gives you the stronger sorted property and asks for O(log(m·n)), use the binary search approach. Save the staircase technique for the more general "Search a 2D Matrix II" style problem, where rows and columns are sorted independently but rows don't necessarily continue from one another.

---
## Common mistakes to avoid

- Passing the matrix **by value** (`vector<vector<int>> matrix`) instead of by ==reference== (`vector<vector<int>>& matrix`) — ==copies== the entire matrix on every call.
- ==Off-by-one== errors in loop/search bounds — e.g. using `size() - 1` as an exclusive bound skips the last row/column entirely.
- Confusing this problem's property with "Search a 2D Matrix II" (rows sorted, columns sorted, but no cross-row ordering guarantee) — that variant requires the staircase approach and cannot use flattened binary search.

           