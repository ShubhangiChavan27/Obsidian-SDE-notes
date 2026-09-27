## Problem Statement

The n-queens puzzle is the problem of placing `n` queens on an `n x n` chessboard so that no two queens attack each other.

Given an integer `n`, return the number of distinct solutions to the n-queens puzzle.

A queen attacks any piece in the same row, same column, or same diagonal.

## Logic Explanation

This is a backtracking problem, similar in structure to other "try one choice, undo, try the next" problems.

**Key idea: one queen per row**

Since no two queens can ever share a row, we can decide in advance that we will place exactly one queen in each row. This turns the problem into: "for row 0, which column should the queen go in? For row 1, which column? ..." and so on, always making sure the choice does not conflict with queens placed in earlier rows.

**What to check before placing a queen at `(row, col)`**

1. Is this column already used by a queen from an earlier row?
2. Is this diagonal (top-left to bottom-right direction) already used?
3. Is this anti-diagonal (top-right to bottom-left direction) already used?

**Tracking used columns and diagonals with vectors**

Instead of scanning the whole board every time, we track "used" positions with boolean vectors:

- `usedColumn[col]` — size `n`, marks whether a column already has a queen.
- Every cell on the same top-left-to-bottom-right diagonal shares the same value of `row - col`. So we use `usedDiagonal1[row - col + n - 1]` (we add `n - 1` so the index never goes negative) to mark that diagonal.
- Every cell on the same top-right-to-bottom-left diagonal shares the same value of `row + col`. So we use `usedDiagonal2[row + col]` to mark that diagonal.

**Backtracking structure**

1. A helper function works on one row at a time.
2. Base case: if `row == n`, it means we placed a queen successfully in every row — that is one complete, valid solution. Increase the solution count by 1.
3. Otherwise, for the current row, try every column from `0` to `n - 1`:
    - If the column and both diagonals are free, place the queen there: mark the column and both diagonals as used, and call the helper for the next row.
    - When that recursive call returns, undo the placement: mark the column and both diagonals as free again. This is the backtrack step, letting us try the next column in this row.

Since the problem only asks for the count of solutions (not the actual boards), we only need a counter — there is no need to store or print the board layout.

## Dry Run

Dry run for `n = 4`.

Columns used so far: `usedColumn` Diagonals used so far: `usedDiagonal1` (index = row - col + n - 1), `usedDiagonal2` (index = row + col)

```
row = 0: try col = 0 -> free, place queen (0,0)
  row = 1: try col = 0 -> column used, skip
           try col = 1 -> diagonal (row-col = 0) used, skip
           try col = 2 -> free, place queen (1,2)
    row = 2: try col = 0 -> column used, skip
             try col = 1 -> diagonal (row+col = 3) used, skip
             try col = 2 -> column used, skip
             try col = 3 -> diagonal (row-col = -1) used, skip
             no valid column -> backtrack, remove queen (1,2)
    row = 1: try col = 3 -> free, place queen (1,3)
      row = 2: try col = 0 -> column used, skip
               try col = 1 -> free, place queen (2,1)
        row = 3: try col = 0 -> column used, skip
                 try col = 1 -> column used, skip
                 try col = 2 -> diagonal (row+col=5) used, skip
                 try col = 3 -> column used, skip
                 no valid column -> backtrack
      remove queen (2,1) -> try col = 2, col = 3 -> both fail
      backtrack to row 1, no more columns -> backtrack to row 0
row = 0: try col = 1 -> free, place queen (0,1)
  ... (similar exploration) ...
```

Continuing this process for all starting columns eventually finds:

`Total distinct solutions for n = 4 -> 2`

(The two classic solutions are queens at columns `[1,3,0,2]` and `[2,0,3,1]` for rows `0,1,2,3`.)

## C++ Code

```cpp
#include <iostream>
#include <vector>
using namespace std;

class Solution {
public:
    // helper function: tries to place a queen in each row, one row at a time
    void helper(int currentRow,
                int boardSize,
                vector<bool>& usedColumn,
                vector<bool>& usedDiagonal1,   // index by (row - col + boardSize - 1)
                vector<bool>& usedDiagonal2,   // index by (row + col)
                int& solutionCount) {

        // base case: a queen has been placed in every row, so this is one valid solution
        if (currentRow == boardSize) {
            solutionCount++;
            return;
        }

        // try placing the queen in every column of the current row
        for (int col = 0; col < boardSize; col++) {

            int diagonal1Index = currentRow - col + boardSize - 1;
            int diagonal2Index = currentRow + col;

            // skip this column if it conflicts with an earlier queen
            if (usedColumn[col] || usedDiagonal1[diagonal1Index] || usedDiagonal2[diagonal2Index]) {
                continue;
            }

            // place the queen: mark column and both diagonals as used
            usedColumn[col] = true;
            usedDiagonal1[diagonal1Index] = true;
            usedDiagonal2[diagonal2Index] = true;

            // move on to the next row
            helper(currentRow + 1, boardSize, usedColumn, usedDiagonal1, usedDiagonal2, solutionCount);

            // backtrack: remove the queen so we can try the next column
            usedColumn[col] = false;
            usedDiagonal1[diagonal1Index] = false;
            usedDiagonal2[diagonal2Index] = false;
        }
    }

    int totalNQueens(int boardSize) {
        int solutionCount = 0;

        // size of diagonal vectors: there are (2 * boardSize - 1) diagonals in each direction
        vector<bool> usedColumn(boardSize, false);
        vector<bool> usedDiagonal1(2 * boardSize - 1, false);
        vector<bool> usedDiagonal2(2 * boardSize - 1, false);

        helper(0, boardSize, usedColumn, usedDiagonal1, usedDiagonal2, solutionCount);

        return solutionCount;
    }
};

int main() {
    Solution solution;
    int boardSize = 4;

    int totalSolutions = solution.totalNQueens(boardSize);

    cout << "Total distinct solutions for n = " << boardSize << ": " << totalSolutions << endl;

    return 0;
}
```

### Notes on the code

- `usedColumn[col]` is `true` if some queen in an earlier row already occupies that column.
- `usedDiagonal1` tracks the top-left to bottom-right diagonals. All cells on the same such diagonal share the value `row - col`, which can be negative, so we shift it by adding `boardSize - 1` to keep the index within a valid range.
- `usedDiagonal2` tracks the top-right to bottom-left diagonals. All cells on the same such diagonal share the value `row + col`, which is always between `0` and `2 * boardSize - 2`.
- `currentRow` tracks which row we are currently placing a queen in. When it reaches `boardSize`, every row has a queen, so we have one complete valid solution.
- `solutionCount` is passed by reference so every recursive call updates the same shared counter.
- The three `= false` lines after the recursive call are the backtrack step: they undo the placement so the next column can be tried cleanly.

## Complexity (Approach 1)

- **Time Complexity:** O(n!) in the worst case, since the number of choices shrinks by roughly one at each row due to the column and diagonal constraints.
- **Space Complexity:** O(n) for the three tracking vectors and the recursion depth.

---

# Approach 2: Scanning the Board (Taught in Class)

This approach does not use extra tracking vectors. Instead, it stores the board itself as a `vector<string>`, where each row is a string of `n` characters — `'.'` for an empty cell and `'Q'` for a queen. Before placing a queen, we check the board directly by scanning upward from the current cell.

## Logic Explanation

The overall backtracking structure is the same as before — one queen per row, try each column, place, recurse, then undo. The only difference is how we check whether a position is safe.

**Why we only need to check upward, not downward or sideways**

Queens are placed one row at a time, starting from row 0. When we are deciding about `(row, col)`, every row below `row` is still completely empty — no queen has been placed there yet. So there is nothing to check downward. Also, within the same row, only one queen is ever placed (in the current call), so there is nothing to check left or right in the same row either. This means we only need to look **upward**, in three directions:

1. **Same column, going up:** starting from `(row - 1, col)`, move upward one row at a time, checking for a `'Q'`.
2. **Upper-left diagonal:** starting from `(row - 1, col - 1)`, move up and to the left (decrease both row and column together), checking for a `'Q'`.
3. **Upper-right diagonal:** starting from `(row - 1, col + 1)`, move up and to the right (decrease row, increase column), checking for a `'Q'`.

If none of these three scans find a `'Q'`, the position `(row, col)` is safe to place a queen.

**Why the board is passed by reference**

The board is modified in place: a `'Q'` is written when placing a queen, and it is changed back to `'.'` when backtracking. If the board were passed by value (a copy) into the helper function, this in-place modification would still work correctly, but the function would copy the entire board on every single recursive call, which is unnecessary and slow. Passing by reference (`vector<string>&`) avoids this copying.

## Dry Run

Dry run for `n = 4`, focusing on the `isValid` checks for placing the third queen.

Say queens are already placed at `(0, 1)` and `(1, 3)`, and we are now checking row 2.

```
board so far:
row 0: . Q . .
row 1: . . . Q
row 2: . . . .   <- deciding this row
row 3: . . . .

Try (row=2, col=0):
  check column 0, upward: (1,0)='.' , (0,0)='.' -> no queen found
  check upper-left diagonal from (1,-1): out of bounds immediately -> no queen found
  check upper-right diagonal from (1,1): (1,1)='.' , (0,2)='.' -> no queen found
  isValid(2,0) -> true, place queen at (2,0)

board now:
row 0: . Q . .
row 1: . . . Q
row 2: Q . . .
row 3: . . . .
```

The helper then moves to row 3 to continue the search. If row 3 fails for every column, it backtracks, removes the queen from `(2,0)`, and tries `(2,1)` next.

## C++ Code

```cpp
class Solution {
public:
    int count = 0;

    // checks whether placing a queen at (row, col) is safe,
    // given the queens already placed in rows above
    bool isValid(vector<string>& board, int row, int col, int n) {
        // 1. check the same column, upward
        int checkRow = row - 1;
        while (checkRow >= 0) {
            if (board[checkRow][col] == 'Q') {
                return false;
            }
            checkRow--;
        }

        // 2. check the upper-left diagonal
        int diagRow = row - 1, diagCol = col - 1;
        while (diagRow >= 0 && diagCol >= 0) {
            if (board[diagRow][diagCol] == 'Q') {
                return false;
            }
            diagRow--;
            diagCol--;
        }

        // 3. check the upper-right diagonal
        diagRow = row - 1;
        diagCol = col + 1;
        while (diagRow >= 0 && diagCol < n) {
            if (board[diagRow][diagCol] == 'Q') {
                return false;
            }
            diagRow--;
            diagCol++;
        }

        // no conflicts found
        return true;
    }

    // helper function: tries to place a queen in each row, one row at a time
    void helper(int n, vector<string>& board, int row) {
        // base case: a queen has been placed in every row, so this is one valid solution
        if (row == n) {
            count++;
            return;
        }

        // try placing the queen in every column of the current row
        for (int column = 0; column < n; column++) {
            if (isValid(board, row, column, n)) {
                board[row][column] = 'Q';        // place the queen
                helper(n, board, row + 1);       // move to the next row
                board[row][column] = '.';        // backtrack: remove the queen
            }
        }
    }

    int totalNQueens(int n) {
        // board of n rows, each row is a string of n dots (empty cells)
        vector<string> board(n, string(n, '.'));
        helper(n, board, 0);
        return count;
    }
};
```

### Notes on the code

- `board` is a `vector<string>` of size `n`, where each row starts as `n` dots (`'.'`). `'Q'` marks a placed queen.
- `board(n, string(n, '.'))` builds `n` rows, each being the string `"...."` (for `n = 4`) — note the second argument to `string(...)` must be a single character (`'.'`), not an empty string, or it will not compile correctly.
- `isValid` only scans **upward** from `(row, col)` in three directions, because ==rows below the current one are always empty== at the time of checking, and the current row never has more than one queen at a time.
- `helper` takes `board` by reference (`vector<string>&`) so the same board is shared and modified across all recursive calls, instead of being copied every time.
- The pattern `board[row][column] = 'Q'` followed later by `board[row][column] = '.'` is the place-then-backtrack pattern: try a choice, explore it fully, then undo it before trying the next choice.
- `count` is a member variable, so it is shared across all calls to `helper` without needing to be passed by reference explicitly.

## Complexity (Approach 2)

- **Time Complexity:** O(n! × n) in the worst case — the same O(n!) branching as Approach 1, but each `isValid` call costs up to O(n) since it scans the board instead of doing an O(1) lookup.
- **Space Complexity:** O(n²) for the board itself, plus O(n) for the recursion depth.

## Approach 1 vs Approach 2

||Approach 1 (tracking vectors)|Approach 2 (board scanning)|
|---|---|---|
|Extra memory used|Three `vector<bool>` of size ~n|One `vector<string>` board of size n × n|
|Validity check cost|O(1) per check|O(n) per check (scans upward)|
|Easier to visualize|No (no visible board)|Yes (board matches the real chessboard)|
|Overall time complexity|O(n!)|O(n! × n)|

Both approaches produce the same correct answer — the tracking-vector approach is faster, while the board-scanning approach is closer to how the problem is visualized on an actual chessboard.