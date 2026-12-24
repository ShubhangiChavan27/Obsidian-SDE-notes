
1. **Dimensions and initialisation**
    Get rows, columns, queue and problem-specific variables.
    
2. **Find starting points**
    Push initial cells into queue.
    
3. **Define directions**
    4 directions or 8 directions.
    
4. **BFS loop**
    Pop current cell and explore neighbours.
    
5. **Validate neighbour**
    Boundary check + problem-specific eligibility check.
    
6. **Update and push**
    Mark visited/update distance, then push into queue.

This structure is common to all three problems.

# **2. The biggest differences between the three**

This is the part you should memorise carefully.

|Feature|01 Matrix|Rotting Oranges|Binary Matrix|
|---|---|---|---|
|Starting points|All `0`s|All rotten `2`s|Only `(0,0)`|
|Queue|Multi-source|Multi-source|Single-source|
|Directions|4|4|8|
|Visited marking|`distance != -1`|Change `1` to `2`|Change `0` to `1`|
|Level processing|No|Yes|Yes|
|Answer|Distance matrix|Minutes|Shortest path length|

Notice something important:

**The BFS neighbour exploration is almost identical.**

The main differences are initialization, eligibility condition, and what you update.

# **3. Memorise each problem using its unique identity**

## **A. 01 Matrix – Distance propagation**

Identity: Distance array

Think: _Every zero is a source. Find distance to nearest zero._

```
// 1. Initialise
distance = -1;

// 2. Push all zeroes
if (mat[row][col] == 0) {
    distance[row][col] = 0;
    cellQueue.push({row, col});
}

// 3. BFS
while (!cellQueue.empty()) {
    current = cellQueue.front();
    cellQueue.pop();

    // 4. Explore 4 directions
    for (int d = 0; d < 4; d++) {

        // Calculate neighbour

        // 5. Check boundary + unvisited
        if (valid && distance[newRow][newCol] == -1) {

            // 6. Update distance + push
            distance[newRow][newCol] =
                distance[current.first][current.second] + 1;

            cellQueue.push({newRow, newCol});
        }
    }
}
```

**Memory trigger:** `-1 → 0 → BFS → distance + 1`

Important: No level-size loop is needed because each cell carries its own distance.

## **B. Rotting Oranges – Level-by-level BFS**

Identity: Fresh count + minutes

Think: _All rotten oranges spread infection simultaneously. Count how many minutes pass._

```
// 1. Initialise
int freshCount = 0;

// 2. Find all rotten oranges
if (grid[i][j] == 2) {
    rottenQueue.push({i, j});
}
else if (grid[i][j] == 1) {
    freshCount++;
}

// 3. BFS
int minutes = 0;

while (!rottenQueue.empty() && freshCount > 0) {

    // Process current level
    int levelSize = rottenQueue.size();

    for (int times = 0; times < levelSize; times++) {

        current = rottenQueue.front();
        rottenQueue.pop();

        // 4. Explore 4 directions
        for (int d = 0; d < 4; d++) {

            // Calculate neighbour

            // 5. Check boundary + fresh orange
            if (valid && grid[newRow][newCol] == 1) {

                // 6. Mark rotten + decrease fresh + push
                grid[newRow][newCol] = 2;
                freshCount--;
                rottenQueue.push({newRow, newCol});
            }
        }
    }

    minutes++;
}

return freshCount == 0 ? minutes : -1;
```

**Memory trigger:** `Count fresh → Push rotten → Level BFS → Convert → Decrease → Minutes++`

Why level processing?

Because all oranges infected in the same BFS level rot during the same minute.

## **C. Shortest Path Binary Matrix – Level-by-level BFS**

Identity: Path length + destination

Think: _Start at top-left, reach bottom-right using 8 directions._

```
// 1. Check starting and ending cells
if (grid[0][0] == 1 || grid[n-1][n-1] == 1)
    return -1;

// 2. Push starting cell
cellQueue.push({0, 0});
grid[0][0] = 1;

// 3. Initialise path length
int pathLength = 1;

// 4. BFS
while (!cellQueue.empty()) {

    int levelSize = cellQueue.size();

    for (int times = 0; times < levelSize; times++) {

        current = cellQueue.front();
        cellQueue.pop();

        // 5. Check destination
        if (current.first == n-1 &&
            current.second == n-1)
            return pathLength;

        // 6. Explore 8 directions
        for (int d = 0; d < 8; d++) {

            // Calculate neighbour

            // 7. Check boundary + unvisited land
            if (valid && grid[newRow][newCol] == 0) {

                // Mark visited + push
                grid[newRow][newCol] = 1;
                cellQueue.push({newRow, newCol});
            }
        }
    }

    pathLength++;
}

return -1;
```

**Memory trigger:** `Check blocked → Push start → Path = 1 → Level BFS → Destination → Explore 8 → Path++`

# **4. The most important distinction: Level BFS vs Distance BFS**

This is where you might get confused, so let's isolate it.

**01 Matrix – Distance is stored in the matrix**

```
distance[newRow][newCol] =
    distance[current.first][current.second] + 1;
```

Each cell remembers its own distance. No level-size loop needed.

**Rotting Oranges – Time is stored separately**

```
int levelSize = rottenQueue.size();

for (int times = 0; times < levelSize; times++) {
    // Process one minute
}

minutes++;
```

One complete BFS level represents one minute.

**Binary Matrix – Path length is stored separately**

```
int pathLength = 1;

int levelSize = cellQueue.size();

for (int times = 0; times < levelSize; times++) {
    // Process one level
}

pathLength++;
```

One BFS level represents one additional step in the path.

Notice the difference between the last two:

|Rotting Oranges|Binary Matrix|
|---|---|
|`minutes = 0`|`pathLength = 1`|
|Start with rotten sources|Start with one cell|
|Process level|Process level|
|`minutes++`|`pathLength++`|
|Finish when fresh = 0|Return when destination reached|

Why does Binary Matrix start with 1? Because the starting cell itself counts as one cell in the path.

# **5. Your common template for all three**

This is what I recommend writing in your Obsidian notes and revising before solving grid BFS questions.

```
// PHASE 1: Dimensions + initialisation

// PHASE 2: Find starting points and push into queue

// PHASE 3: Define directions

// PHASE 4: BFS
while (!cellQueue.empty()) {

    // Optional: level processing
    int levelSize = cellQueue.size();

    for (int times = 0; times < levelSize; times++) {

        // Pop current
        auto current = cellQueue.front();
        cellQueue.pop();

        // Optional: destination check

        // Explore directions
        for (int d = 0; d < directionCount; d++) {

            // Calculate newRow, newCol

            // Boundary + problem-specific condition
            if (valid && eligible) {

                // Mark visited / update answer
                // Push neighbour
            }
        }
    }

    // Optional: update level answer
}

// PHASE 5: Return answer
```

The optional sections are important:

- 01 Matrix: no level processing, no separate level answer.
    
- Rotting Oranges: level processing + minutes.
    
- Binary Matrix: level processing + destination check + path length.
    

# **6. Active recall – identify the correct structure**

Let's test whether you can distinguish the three without looking at the code.

**Grid BFS recognition test**

6/6

**1****.** **Which problem uses distance = -1 as its visited marker?**

01 Matrix

Rotting Oranges

Binary Matrix

Correct! 01 Matrix uses the distance matrix to track visited cells.

**2****.** **Which problem uses freshCount and processes one level per minute?**

01 Matrix

Rotting Oranges

Binary Matrix

Correct! Rotting Oranges counts fresh cells and increments minutes after each level.

**3****.** **Which problem starts pathLength at 1?**

01 Matrix

Rotting Oranges

Binary Matrix

Correct! The starting cell itself counts as one cell in the path.

**4****.** **Which problem uses 8 directions?**

01 Matrix

Rotting Oranges

Binary Matrix

Correct! Binary Matrix permits diagonal movement too.

**5****.** **Which problem updates distance using current distance + 1?**

01 Matrix

Rotting Oranges

Binary Matrix

Correct! Its distance is stored directly in the distance matrix.

**6****.** **In which two problems do we need levelSize?**

01 Matrix and Rotting Oranges

Rotting Oranges and Binary Matrix

All three

Correct! Both use level-based processing to track minutes or path length.

Check answers

**Score:** **6****/6**
