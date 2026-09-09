## Why Column Count Is Mandatory in C++ Multi-Dimensional Arrays

## Core Idea

Computer memory is ==linear== (1D). A multi-dimensional array like `arr[i][j]` doesn't actually exist as a grid in memory — it's stored as ==one continuous block== and the compiler translates the 2D index into a single memory offset.

## Storage Order: Row-Major

C++ stores multi-dimensional arrays in **row-major order**:

- All of row 0 is stored first
- Then all of row 1
- Then all of row 2
- ...and so on

Example: `arr[3][4]` (3 rows, 4 columns) is stored as:

```
row0: arr[0][0] arr[0][1] arr[0][2] arr[0][3]
row1: arr[1][0] arr[1][1] arr[1][2] arr[1][3]
row2: arr[2][0] arr[2][1] arr[2][2] arr[2][3]
```

laid out back-to-back in one flat sequence of 12 elements.

## The Address Formula

To locate `arr[i][j]`, the compiler computes:

```
address = base_address + (i * total_columns + j) * sizeof(element)
```

- `i * total_columns` skips over all the complete rows before row `i`
- `+ j` moves to the correct column within that row
- `* sizeof(element)` converts the element count into a byte offset

## Why Column Count Can't Be Omitted

`total_columns` is a required input to this formula. Without it, the compiler has no way to know how many elements make up one "row," so it cannot compute where row `i` begins.

This is why:

- `int arr[][4];` — valid. Column count (4) is given; row count can be inferred from the initializer.
- `int arr[3][];` — invalid. Missing column count means the address formula is unsolvable.

## Why the First Dimension CAN Be Omitted

The row count (first dimension) only affects **how much total memory to allocate** — it plays no role in the per-element address formula. The compiler can infer it by counting how many rows are provided in the initializer list, so leaving it out doesn't break anything.

## Quick Reference

|Dimension|Role|Can Omit?|
|---|---|---|
|Rows (1st)|Total size / allocation|Yes (inferred from initializer)|
|Columns (2nd+)|Used directly in address formula|No|

## Related

- Row-major vs column-major order (C++ uses row-major; Fortran/MATLAB use column-major)
- 2D array vs vector of vectors (`vector<vector<int>>` doesn't have this restriction — see Errors > Syntax > Vector Initialization)