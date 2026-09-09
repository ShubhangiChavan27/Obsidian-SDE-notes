
`SpiralMatrix(N,(vector<int>N))` Error

### Error: 
```cpp
vector<vector<int>> SpiralMatrix(N,(vector<int>N));
```

Error: `expected primary-expression before 'N'` `vector<vector<int>> SpiralMatrix(N,(vector<int>N));`
### Why this fails

- **Type inside parentheses:** Writing `(vector<int>N)` looks like a function parameter declaration, which is invalid syntax inside a constructor argument.
- **Missing size argument:** The inner `vector<int>` needs to know how many elements to allocate per row. Passing `vector<int>(N)` specifies that each of the `N` rows will contain a vector initialized with `N` integers.
## The Fix

Construct a `vector<int>` with size `N` inside the outer constructor:

```cpp
vector<vector<int>> SpiralMatrix(N, vector<int>(N));
```

## See also

[[`push_back()` vs Pre-sized Indexing]] — mixing `push_back()` with a pre-sized vector.

[[answer(n) vs answer square bracket]] — `[n]` after the type creates an array of vectors, not one sized vector.