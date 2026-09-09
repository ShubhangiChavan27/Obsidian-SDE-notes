Vector Initialization: `vector<int> ans[n]` vs `vector<vector<int>> ans`
## The Question

Are these the same thing?
```cpp
vector<int> ans[n];        // ?
vector<vector<int>> ans;   // ?
```

**No — they're similar in spirit but not the same.**
## `vector<int> ans[n]` — array of vectors

A C-style **array of `n` vectors**, fixed at compile time to exactly `n` slots.

- Each slot `ans[i]` is a `vector<int>`, which can grow independently with `push_back`.
- The outer array itself **cannot** be resized — no adding or removing rows.
## `vector<vector<int>> ans` — vector of vectors

Fully dynamic at **both** levels.

- The outer vector can grow or shrink — `push_back` a new row anytime.
- Each inner vector can also grow or shrink independently.
## Rule to remember

|Syntax|Outer container|Can add/remove rows?|
|---|---|---|
|`vector<int> ans[n];`|Fixed-size C array|No|
|`vector<vector<int>> ans;`|Resizable vector|Yes|

`[n]` on the outside almost always means "fixed-size C array," regardless of what's inside it.

Most DSA problems (spiral matrix, adjacency lists, etc.) ==need to add/remove rows dynamically== — so `vector<vector<int>> ans` is usually the ==right choice==, not `vector<int> ans[n]`.

## NOTE : `int array[]` vs `vector<int> array[]`

A related but different question — what's stored in each slot, not whether the outer container is fixed or resizable.

- **`int array[]`** — a C-style array of plain `int`s. Each slot holds a number: `[1, 2, 3, 4]`.
- **`vector<int> array[]`** — a C-style array of `vector<int>`s. Each slot holds a whole vector: `[{1,2}, {3}, {4,5,6}]`.

So the real contrast is: what's stored in each slot. `int array[]` stores numbers. `vector<int> array[]` stores vectors of numbers — this is one level up, ==useful for things like adjacency lists== (`vector<int> adj[n]`, where `adj[i]` is the ==list of neighbors for node `i`==).

Both are still fixed-size C-style arrays at the outer level. The `[]` (or `[n]`) always means "plain array" — the type written before it just tells you what each slot holds.

`vector<int> array[]` is the same "array of vectors" idea as `vector<int> ans[n]` above, just without a size in the brackets. It's commonly used for adjacency lists: `vector<int> adj[n]`, where `adj[i]` is the list of neighbors for node `i`.

## See also

[[`push_back()` vs Pre-sized Indexing]] — mixing `push_back()` with a pre-sized vector.

[[answer(n) vs answer square bracket]] — `[n]` after the type creates an array of vectors, not one sized vector.

[[Vector of Vectors-Spiral Matrix]] — a related trap when initializing a vector of vectors with a size argument.