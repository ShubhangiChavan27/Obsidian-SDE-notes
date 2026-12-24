
**Problem:** Given an `m x n` matrix, return all elements in spiral order.

### Idea

Maintain ==4 shrinking boundaries==: `rs` (row start), `re` (row end), `cs` (col start), `ce` (col end). Peel the matrix layer by layer: top row → right column → bottom row → left column, shrinking boundaries after each pass.

### Template

```cpp
vector<int> spiralOrder(vector<vector<int>>& matrix) {
    int rs = 0, cs = 0;
    int re = matrix.size() - 1;
    int ce = matrix.empty() ? 0 : matrix[0].size() - 1;
    vector<int> answer;

    while (rs <= re && cs <= ce) {
        // top row: L -> R
        for (int i = cs; i <= ce; i++)
            answer.push_back(matrix[rs][i]);
        rs++;

        // right column: T -> B
        for (int i = rs; i <= re; i++)
            answer.push_back(matrix[i][ce]);
        ce--;

        // bottom row: R -> L (guard: row must still exist)
        if (rs <= re) {
            for (int i = ce; i >= cs; i--)
                answer.push_back(matrix[re][i]);
            re--;
        }

        // left column: B -> T (guard: column must still exist)
        if (cs <= ce) {
            for (int i = re; i >= rs; i--)
                answer.push_back(matrix[i][cs]);
            cs++;
        }
    }
    return answer;
}
```

### Common mistakes (from my own bug)

- **Loop bounds must match the phase's direction**, not be hardcoded to 0/rs/etc.
    - Top row: `i` from `cs` to `ce` (inclusive) - NOT `i < ce`.
    - Right col: `i` from **updated `rs`** to `re` - NOT `i < rs` starting from 0.
    - Bottom row: `i` from `ce` down to `cs` (inclusive) - NOT `i > cs` (misses `cs`).
    - Left col: `i` from `re` down to `rs` (inclusive) - NOT `i > rs` (misses `rs`).
- **Guards needed on bottom row & left col** (`if (rs<=re)`, `if (cs<=ce)`) ==to avoid double-counting== when only one row or one column remains (single row/column matrices).
- Update boundary (`rs++`, `ce--`, `re--`, `cs++`) **immediately after** each pass, before the next one uses it.

### Complexity

- Time: O(m×n) - each element visited once.
- Space: O(1) extra (excluding output array).

**Spiral Matrix Traversal — Pseudocode**

```
rs = 0, cs = 0
re = num_rows - 1
ce = num_cols - 1
answer = []

while rs <= re AND cs <= ce:

    # top row: left -> right
    for i = cs to ce:
        add matrix[rs][i]
    rs = rs + 1

    # right column: top -> bottom
    for i = rs to re:
        add matrix[i][ce]
    ce = ce - 1

# bottom row:right -> left (only if a row remains) check if rows still exist
    if rs <= re:
        for i = ce down to cs:
            add matrix[re][i]
        re = re - 1

# left column:bottom -> top(only if a column remains) check if columns still exist
    if cs <= ce:
        for i = re down to rs:
            add matrix[i][cs]
        cs = cs + 1

return answer
```

Key things to remember while coding it:

- ==Bounds are always inclusive== (`<=`, not `<`).
- Update the boundary right after each pass, before the next pass uses it.
- The last two passes need the `if` guards, or you'll double-count on single-row/single-column matrices.
![[Spiral matrix.png]]

### Related patterns

- Same boundary-shrinking technique applies to: 
- **Spiral Matrix II** (generate spiral), [[Spiral Matrix II]]
- **Rotate Matrix**, 
- **Print matrix in diagonal/zigzag order**.