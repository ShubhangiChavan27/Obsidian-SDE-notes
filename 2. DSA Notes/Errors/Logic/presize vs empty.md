## Indexed Assignment vs Push_back

### The Mistake (from Update Matrix problem)

```cpp
output.push_back(minDistance);   // wrong here
```

should have been

```cpp
output[i][j] = minDistance;      // correct
```

### Why It's Wrong

`push_back` **adds a new element to the ==end==** of a container. It does not place a value at a specific index.

This matters here because `output` was already created with a fixed size:

```cpp
vector<vector<int>> output(row, vector<int>(column));
```

This means `output` already has `row` rows, each pre-filled with `column` zeros. There is no empty container waiting to be filled with `push_back` — every position already exists. Using `push_back` on this would just keep appending extra elements onto whichever row it's called on, instead of setting the value at position `(i, j)`.

### Rule of Thumb

- If the container was **pre-sized** (created with a size, like `vector<int> v(n)`), use **indexing**: `v[i] = value;`
- If the container is **empty** and growing one element at a time (like `vector<int> v;`), use **push_back**: `v.push_back(value);`

### Simple Example

```cpp
// Pre-sized — must use indexing
vector<int> a(5);        // 5 elements, all 0
a[2] = 10;                // correct
a.push_back(10);          // wrong — adds a 6th element instead

// Empty — must use push_back
vector<int> b;             // 0 elements
b.push_back(10);           // correct — b now has 1 element
b[0] = 10;                  // wrong — index 0 doesn't exist yet, undefined behavior
```

### This Connects to Earlier Vector Initialization Notes

Same underlying idea as `answer(n)` vs `answer[n]`:

- `vector<int> answer(n)` — pre-sized, must be indexed
- `vector<int> answer` then later `answer.push_back(...)` — empty, grows with push_back

Mixing the two styles (pre-sizing the vector but then trying to `push_back` into it) is the recurring error pattern.

### Quick Checklist Before Submitting

- [ ] Is my container pre-sized? If yes, use `v[i] = value`, not `push_back`
- [ ] Is my container empty and growing? If yes, use `push_back`, not indexing

### Related

- [[Write the Return Variable First]] — declaring the return variable clearly upfront helps avoid this mistake
- [[Always Assign the Output in Every Branch]] — a second mistake found in the same code
- [[`push_back()` vs Pre-sized Indexing]] — file under Errors > Syntax > Vector Initialization

[[Array Pair Divisible By K]]