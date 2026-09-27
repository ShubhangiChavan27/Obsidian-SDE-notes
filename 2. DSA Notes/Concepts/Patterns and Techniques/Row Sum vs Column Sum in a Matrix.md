## Question

In this code, one row stays fixed while we move through the columns. Does it give the row sum instead of the column sum?

```cpp
vector<int> column_sum(column, 0);
for (int i = 0; i < row; i++)
    for (int j = 0; j < column; j++)
        column_sum[j] += mat[i][j];
```

## Answer

No. It gives the **column sum**.

The ==loop order does not decide the result==. The **index used on the result array** decides it.

- `column_sum[j]` uses the column index `j`, so each column has its own total.
- For a row sum, we need `row_sum[i]`.

## Logic Explanation

1. The outer loop picks one row `i`.
2. The inner loop visits every column `j` in that row.
3. Each value `mat[i][j]` is added to `column_sum[j]`, which is the total for its own column.
4. When the outer loop moves to the next row, the same `column_sum[j]` slots keep growing.
5. After all rows are done, `column_sum[j]` holds `mat[0][j] + mat[1][j] + ... + mat[row-1][j]`. This is the sum of column `j`.

## Example

Matrix:

||col 0|col 1|col 2|
|---|---|---|---|
|row 0|1|2|3|
|row 1|4|5|6|

Dry run:

|Step|Values added|column_sum after this step|
|---|---|---|
|Start|none|[0, 0, 0]|
|i = 0|1, 2, 3|[1, 2, 3]|
|i = 1|4, 5, 6|[5, 7, 9]|

Check: column 0 is 1 + 4 = 5, column 1 is 2 + 5 = 7, column 2 is 3 + 6 = 9. This matches.

## Code: Column Sum

```cpp
// One total for each column
vector<int> column_sum(column, 0);

for (int i = 0; i < row; i++) {           // go through each row
    for (int j = 0; j < column; j++) {    // go through each column in this row
        column_sum[j] += mat[i][j];       // add the value to its column total
    }
}
```

## Code: Row Sum (for comparison)

```cpp
// One total for each row
vector<int> row_sum(row, 0);

for (int i = 0; i < row; i++) {
    for (int j = 0; j < column; j++) {
        row_sum[i] += mat[i][j];          // only the index changed: i instead of j
    }
}
```

## Key Point to Remember

The loop order is the same in both codes. Only the index on the result array changes.

|Result index|What it sums|
|---|---|
|`result[j]`|column sum|
|`result[i]`|row sum|

Simple rule: the ==result array is indexed by the thing you want== **one answer for**. One answer per column means index by `j`. One answer per row means index by `i`.

## Time and Space

- Time: O(row × column), because every element is visited once.
- Space: O(column) for the column sum, or O(row) for the row sum.

## Related Notes

- [[Special position Binary matrix]]