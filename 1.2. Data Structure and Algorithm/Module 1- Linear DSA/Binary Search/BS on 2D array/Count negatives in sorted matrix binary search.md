## Problem

Given an `m x n` matrix `grid` sorted in non-increasing(descending) order both row-wise and column-wise, return the number of negative numbers in `grid`.

## Approach: Binary Search

Because each row is sorted from largest to smallest, once the values in a row become negative, they stay negative until the end of that row. So for each row, we can binary search for the **first index where the value is negative**. Everything from that index to the last column is negative, so the ==count of negatives== in that row is simply `columns - firstNegativeIndex`.

We repeat this for every row and add up the counts.

- Time complexity: O(rows × log(columns))
- Space complexity: O(1)

## Code

```cpp
class Solution {
public:
    int countNegatives(vector<vector<int>>& grid) {
        int rows = grid.size();
        int columns = grid[0].size();
        int totalNegatives = 0;

    // For each row, find the first index where the value becomes negative
        for (int row = 0; row < rows; row++) {
            int left = 0;
            int right = columns - 1;
            int firstNegativeIndex = columns; // default: no negative number in this row as columns-columns=0 

            while (left <= right) {
                int mid = left + (right - left) / 2;

                if (grid[row][mid] < 0) {
    // grid[row][mid] is negative, so it could be the first negative.
   // Move search to the left half to check for an earlier negative.
                    firstNegativeIndex = mid;
                    right = mid - 1;
                } else {
    // grid[row][mid] is not negative, so negative numbers must be to the right.
                    left = mid + 1;
                }
            }

            // Every value from firstNegativeIndex to the last column is negative
            totalNegatives += (columns - firstNegativeIndex);
             //if no negative then columns-columns=0
        }

        return totalNegatives;
    }
};
```

## Step-by-Step Logic

1. `left` and `right` mark the current search range in the row.
2. `mid` is the middle index of that range.
3. If `grid[row][mid]` is negative, it might not be the _first_ negative number, so we record it in `firstNegativeIndex` and search the left half (`right = mid - 1`) to check for an earlier negative.
4. If `grid[row][mid]` is not negative, the first negative number (if any) must be further right, so we move `left = mid + 1`.
5. The loop ends when `left > right`. At that point, `firstNegativeIndex` holds the correct answer for that row.

## Brute Force Code

```cpp
class Solution {
public:
    int countNegatives(vector<vector<int>>& grid) {
        int rows = grid.size();
        int columns = grid[0].size();
        int countNegative = 0;

        // Check every single cell in the grid
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < columns; j++) {
                if (grid[i][j] < 0) {
                    countNegative += 1;
                }
            }
        }
        return countNegative;
    }
};
```

## Comparison with Brute Force

| Approach                   | Time Complexity        | Space Complexity |
| -------------------------- | ---------------------- | ---------------- |
| Brute force (nested loops) | O(rows × columns)      | O(1)             |
| Binary search per row      | O(rows × log(columns)) | O(1)             |

