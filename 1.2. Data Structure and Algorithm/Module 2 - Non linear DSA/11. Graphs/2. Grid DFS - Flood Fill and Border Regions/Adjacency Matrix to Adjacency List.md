## Logic explanation

Your picture shows a **grid** of 0 and 1. A grid is not the same as an adjacency matrix, so there are two cases.

**Case 1: A real adjacency matrix.** It has size V × V. The value `matrix[i][j] = 1` means there is an edge from vertex `i` to vertex `j`.

- Make an empty list for each vertex.
- Go through every cell `(i, j)` of the matrix.
- If `matrix[i][j] == 1`, add `j` to the list of `i`.

**Case 2: A grid (like your Number of Islands picture).** Here each cell is a vertex, and the neighbors are the cells up, down, left, and right.

- Give each cell a number: `id = row * cols + col`.
- For each land cell (`'1'`), look at its 4 neighbors.
- If a neighbor is inside the grid and is also land, add its id to the list.

**Complexity:**

- Case 1: Time O(V²), Space O(V + E).
- Case 2: Time O(rows × cols), Space O(rows × cols).

Note: for Number of Islands, you do not need to build the list. The "smart" way in your drawing is to run DFS or BFS directly on the grid with the 4 directions. Building the list is useful for learning, or when the problem gives you a matrix of connections.
![[Pasted image 20261123215508.png]]
## Code (Case 1: adjacency matrix)

```cpp
vector<vector<int>> matrixToList(vector<vector<int>>& matrix) {
    int vertexCount = matrix.size();

    // adjacencyList[v] will hold all neighbors of vertex v
    vector<vector<int>> adjacencyList(vertexCount);

    for (int from = 0; from < vertexCount; from++) {
        for (int to = 0; to < vertexCount; to++) {
            // A value of 1 means there is an edge from 'from' to 'to'
            if (matrix[from][to] == 1) {
                adjacencyList[from].push_back(to);
            }
        }
    }

    return adjacencyList;
}
```

## Dry run (Case 1)

Input: `matrix = [[0,1,1],[1,0,0],[1,0,0]]`

Start: `adjacencyList = [[], [], []]`

- **Row 0:** `matrix[0][1] = 1`, so add 1. `matrix[0][2] = 1`, so add 2. Now `adjacencyList[0] = [1, 2]`.
- **Row 1:** `matrix[1][0] = 1`, so add 0. Others are 0. Now `adjacencyList[1] = [0]`.
- **Row 2:** `matrix[2][0] = 1`, so add 0. Others are 0. Now `adjacencyList[2] = [0]`.

**Result:** `[[1, 2], [0], [0]]`

## Code (Case 2: grid)

```cpp
vector<vector<int>> gridToList(vector<vector<char>>& grid) {
    int rows = grid.size();
    int cols = grid[0].size();

    // One list for each cell. Cell (row, col) has id = row * cols + col
    vector<vector<int>> adjacencyList(rows * cols);

    // Directions in this order: up, down, left, right
    int rowMove[4] = {-1, 1, 0, 0};
    int colMove[4] = {0, 0, -1, 1};

    for (int row = 0; row < rows; row++) {
        for (int col = 0; col < cols; col++) {
            // Water cells have no connections
            if (grid[row][col] != '1') continue;

            int cellId = row * cols + col;

            for (int d = 0; d < 4; d++) {
                int newRow = row + rowMove[d];
                int newCol = col + colMove[d];

                // The neighbor must be inside the grid and must be land
                bool inside = newRow >= 0 && newRow < rows &&
                              newCol >= 0 && newCol < cols;
                if (inside && grid[newRow][newCol] == '1') {
                    adjacencyList[cellId].push_back(newRow * cols + newCol);
                }
            }
        }
    }

    return adjacencyList;
}
```

## Dry run (Case 2)

Input is the grid from your picture (4 rows, 5 columns):

```
1 1 1 1 0
1 1 0 1 0
1 1 0 0 0
0 0 0 0 0
```

Cell ids: row 0 is 0 to 4, row 1 is 5 to 9, row 2 is 10 to 14, row 3 is 15 to 19.

- **Cell 0** (row 0, col 0): up is outside. Down is `(1,0)` = land, id 5. Left is outside. Right is `(0,1)` = land, id 1. So `adjacencyList[0] = [5, 1]`.
- **Cell 1** (row 0, col 1): down is `(1,1)` = land, id 6. Left is id 0. Right is id 2. So `adjacencyList[1] = [6, 0, 2]`.
- **Cell 3** (row 0, col 3): down is `(1,3)` = land, id 8. Left is id 2. Right is `(0,4)` = water, skip. So `adjacencyList[3] = [8, 2]`.
- **Cell 8** (row 1, col 3): up is id 3. Down `(2,3)`, left `(1,2)`, and right `(1,4)` are all water. So `adjacencyList[8] = [3]`.
- **Cell 4** (row 0, col 4): this is water, so `adjacencyList[4] = []`.

After this, Number of Islands is the count of connected components among the land cells. You find them by running the DFS or BFS from the earlier problems.