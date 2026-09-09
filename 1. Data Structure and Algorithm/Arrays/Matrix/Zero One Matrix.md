A **binary matrix** (also called a logical or 0-1 matrix) is ==a grid of numbers where every entry is strictly either **0** or **1**==.
int minDistance=INT_MAX;  //it should not be 0 as it will show that cell contain value 0

## Problem

- Given a matrix of 0s and 1s, return a matrix where each cell holds the distance to the **nearest 0**, using Manhattan distance (up/down/left/right moves only).
- Manhattan distance ==measures the distance between two points by adding the absolute differences of their coordinates==.
## Wrong approaches tried first (and why they fail)

- **Row-only scan (prefix/suffix within same row):** only measures horizontal distance. Misses zeros in other rows. Example: for `[[1,1,1],[1,1,1],[0,1,1]]`, cell (0,2) needs the zero at (2,0), which is never in the same row.
- **Spiral traversal:** visits cells in a fixed order based on the matrix's shape, which has nothing to do with where the zeros are. Doesn't measure distance at all.

**Key lesson:** any traversal order fixed in advance (row-by-row only, spiral, etc.) can't give shortest distance, because shortest distance depends on _where the zeros are_, not on the matrix's shape.

---

## Approach 1: Brute Force

For every cell, scan the _entire_ matrix to find the nearest zero directly.

```cpp
class Solution {
public:
    vector<vector<int>> updateMatrix(vector<vector<int>>& mat) {
        int rows = mat.size();
        int column = mat[0].size();
        vector<vector<int>> output(rows, vector<int>(column));

        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < column; j++) {
                if (mat[i][j] == 0) {
                    output[i][j] = 0;
                } else {
                    int minDistance = INT_MAX;
                    for (int r = 0; r < rows; r++) {
                        for (int c = 0; c < column; c++) {
                            if (mat[r][c] == 0) {
                                int dist = abs(i - r) + abs(j - c);
                                minDistance = min(dist, minDistance);
                            }
                        }
                    }
                    output[i][j] = minDistance;
                }
            }
        }
        return output;
    }
};
```

**Time complexity:** O((rows × column)²) — every cell may scan the whole matrix again.

---

## Approach 2: Multi-source BFS (optimized)

Start BFS from **all zero cells at once** (push every zero into the queue first), then expand outward layer by layer ("ripple"). The first time a cell is reached, that's its shortest distance — guaranteed, because BFS processes cells in order of increasing distance.

```cpp
class Solution {
public:
    vector<vector<int>> updateMatrix(vector<vector<int>>& mat) {
        int mr = mat.size();
        int mc = mat[0].size();
        vector<vector<int>> distance(mr, vector<int>(mc, -1)); // -1 = not visited yet
        queue<pair<int,int>> q;

        // Step 1: seed the queue with ALL zeros first (multi-source)
        for (int i = 0; i < mr; i++) {
            for (int j = 0; j < mc; j++) {
                if (mat[i][j] == 0) {
                    distance[i][j] = 0;
                    q.push({i, j});
                }
            }
        }

        // Step 2: BFS ripple — only starts AFTER all sources are queued
        vector<pair<int,int>> directions = {{-1,0}, {1,0}, {0,-1}, {0,1}};
        while (!q.empty()) {
            pair<int,int> current = q.front();
            int cr = current.first;
            int cc = current.second;
            q.pop();

            for (const auto& [dr, dc] : directions) {
                int nr = dr + cr;
                int nc = dc + cc;
                if (nr >= 0 && nr < mr && nc >= 0 && nc < mc) {
                    if (distance[nr][nc] == -1) {
                        distance[nr][nc] = distance[cr][cc] + 1;
                        q.push({nr, nc});
                    }
                }
            }
        }
        return distance;
    }
};
```

**Time complexity:** O(rows × column) — every cell visited once.

**Core idea to remember:** 
==neighbor's distance = current cell's distance + 1== (`distance[nr][nc] = distance[cr][cc] + 1`), NOT the distance between the neighbor and the current cell directly (that's always 1 and tells you nothing useful. Current cell carries the distance from 0 itself.).

---

## Two real bugs hit while writing the BFS (both found by testing against an example)

1. **Checking the wrong array for "visited":** wrote `if (mat[newr][newc] == -1)` — but `mat` only ever contains 0s and 1s (the original input), never -1. The "not visited" check must be on `distance` (the array actually initialized with -1), not on `mat`.
    
2. **`while` loop nested inside the seeding `for` loops:** BFS started spreading from the _first_ zero found before all other zeros were even discovered, giving wrong (too-large) distances for cells near zeros discovered later. Fix: the `while(!q.empty())` BFS loop must run only _after_ both seeding `for` loops have fully completed — i.e., after every zero is already in the queue.
    
    "==Seeding==" means planting the ==starting== points. This loop's only job is to find every zero cell in the matrix and put it into the queue _before_ any ripple/BFS spreading begins — these zeros are the "seeds" the whole BFS grows outward from.

---

## Syntax mistakes to remember

| Mistake                                        | Fix                                                                                                                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `vector<vector<int>> output[rows][column];`    | This is an array of vectors, not a 2D vector. Use constructor: `vector<vector<int>> output(rows, vector<int>(column, 0));`                       |
| `input.size-1`                                 | `size()` is a function — needs parentheses: `input.size()`                                                                                       |
| `input[].size()`                               | Must specify a row index to check column count: `input[0].size()`                                                                                |
| `pair.first()` / `pair.second()`               | `.first` and `.second` are data members, not functions — no parentheses: `pair.first`, `pair.second`                                             |
| `queue.push{i,j}`                              | ==Function call== syntax needs ==parentheses==, not curly braces: `q.push({i, j})`                                                               |
| `for(const auto& [dr][dc] : directions)`       | Structured binding uses a ==comma== inside one bracket pair: `for (const auto& [dr, dc] : directions)`                                           |
| `if (condition);`                              | A semicolon right after `if(...)` creates an empty statement — the `if` controls nothing. Remove the semicolon before the `{ }` block.           |
| Off-by-one on bounds: `nr <= rows`             | Valid indices are `0` to `size-1`, so use strict `<`: `nr < rows`. Also don't forget the lower bound: `nr >= 0`.                                 |
| `smallestDistance` initialized to `0`          | Starting at 0 makes every real distance look "not smaller." Start at `INT_MAX` so the first real value found always replaces it.                 |
| Variable declared inside `{ }` used outside it | A variable's scope ends at the closing brace of the block it was declared in. Declare it in the outer scope if it's needed after the block ends. |
