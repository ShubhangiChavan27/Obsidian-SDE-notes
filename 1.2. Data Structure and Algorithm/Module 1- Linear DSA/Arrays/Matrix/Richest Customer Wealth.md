### Problem

Given an m x n grid `accounts`, where `accounts[i][j]` is money customer `i` has in bank `j`, return the maximum wealth among all customers.

- Row = one customer
- Column = one bank
- Wealth = sum of a customer's row

### Examples

```
accounts = [[1,2,3],[3,2,1]]
Output: 6

accounts = [[1,5],[7,3],[3,5]]
Output: 10
```

### Python Solution

```python
def maximumWealth(accounts):
    return max(sum(row) for row in accounts)
```

### C++ Solution

```cpp
class RichestCustomerWealth {
public:
    int solve(vector<vector<int>> input) {
        int customer = input.size();
        int bank = input[0].size();
        int maxWealth = 0;

        for (int i = 0; i < customer; i++) {
            int total = 0;  // reset for each customer
            for (int j = 0; j < bank; j++) {
                total += input[i][j];
            }
            maxWealth = max(maxWealth, total);
        }
        return maxWealth;
    }
};
```

### Common Bug

Forgetting to ==reset `total` to 0 at the start of each customer's row== causes money to carry over between customers, giving a wrong (too large) answer.

### Alternate Valid Version

Comparing `max()` inside the inner loop (per bank) instead of after the row finishes also works, since totals only grow as banks are added. It is correct but does more comparisons than needed - one extra per bank instead of one per customer.

### Complexity

- Time: O(m * n)
- Space: O(1) extra

### Why O(m * n) Is Already Optimal

Every value in the grid ==must be read at least once== to know each customer's total wealth - there is ==no way to skip== any account value. So O(m * n) is the best possible time complexity for this problem; it cannot be optimized further.

Note: it's O(m * n), not O(n * n) - m is the number of customers (rows) and n is the number of banks (columns). They're only equal if the grid happens to be square.