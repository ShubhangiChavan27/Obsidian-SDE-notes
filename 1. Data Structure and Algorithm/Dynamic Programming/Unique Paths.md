### Problem

A robot starts at the top-left corner of an `m x n` grid. It can only move **right** or **down**. Find how many unique paths exist to reach the bottom-right corner.

---
### Approach 1: 2D Dynamic Programming

**Idea**

- Build a table `dp[i][j]` = number of ways to reach cell `(i, j)`.
- First row and first column are all `1`, since there is only one way to reach any cell there (keep moving in a straight line).
- Every other cell = ways from above + ways from left, since those are the only two directions the robot can arrive from.
- Answer is `dp[m-1][n-1]`.

**Code**

```cpp
class UniquePaths {
public:
    int count(int m, int n) {
        vector<vector<int>> dp(m, vector<int>(n, 1));
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[i][j] = dp[i-1][j] + dp[i][j-1];
            }
        }
        return dp[m-1][n-1];
    }
};
```

**Complexity**

- Time: O(m x n)
- Space: O(m x n)

---
### Approach 2: 1D Dynamic Programming (Space Optimized)

**Idea** Each row only depends on the row above it, so a full 2D table is not needed. A single 1D array can be reused and updated in place.

**Code**

```cpp
class UniquePaths {
public:
    int count(int m, int n) {
        vector<int> dp(n, 1);
        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                dp[j] = dp[j] + dp[j-1];
                // dp[j] still holds the value from the row above (ways from top)
                // dp[j-1] already holds the updated value for this row (ways from left)
            }
        }
        return dp[n-1];
    }
};
```

**Complexity**

- Time: O(m x n)
- Space: O(n)

---
### Approach 3: Combinatorics (Most Optimized)

**Combination Formula (nCr)**

```
nCr = n! / (r! * (n-r)!)
```

Or in math notation:

$$ nCr = \frac{n!}{r! \cdot (n-r)!} $$

**Mapping to this problem's variable names**

$$ ways = \frac{totalMoves!}{downMoves! \cdot (totalMoves - downMoves)!} $$

Since `totalMoves - downMoves = rightMoves`, this is the same as:

$$ ways = \frac{totalMoves!}{downMoves! \cdot rightMoves!} $$

Where:

- `n` = `totalMoves`
- `r` = `downMoves`
- `n - r` = `rightMoves`

**Idea** To go from the top-left corner to the bottom-right corner, the robot must make exactly `m-1` down moves and `n-1` right moves, in some order.

- Total moves = `(m-1) + (n-1)`
- A "path" is one specific order of down-moves and right-moves.
- The question becomes: out of all the move slots, in how many ways can we choose which slots are "down" moves? The remaining slots are automatically right moves.
- This is a combination: choosing `k` items out of `total` items.

==To go from the top-left corner to the bottom-right corner, the robot makes a fixed number of moves:==

- ==It must move down exactly `m-1` times (to cross all the rows).==
- ==It must move right exactly `n-1` times (to cross all the columns).==

==So the total number of moves is always `(m-1) + (n-1)`.==

==A "path" is just one specific order of these down-moves and right-moves. For example, if the robot needs 2 down-moves and 3 right-moves, one path could be: right, right, down, right, down. Another could be: down, down, right, right, right.==

Formula:

```
ways = C(totalMoves, downMoves) = totalMoves! / (downMoves! * rightMoves!)
```

#### Mapping the nCr Formula to the Loop Code

Problem: we cannot compute this directly in code

`totalMoves!` becomes ==too large to store== for bigger grids. So the code never calculates any factorial directly. Instead, it reaches the same final value by multiplying and dividing small numbers, one pair at a time.

---

#### Step 1: Simplify the formula by hand first

Dividing `totalMoves!` by `rightMoves!` cancels out the first part of `totalMoves!`, leaving only:

$$ \frac{totalMoves!}{rightMoves!} = (rightMoves+1) \times (rightMoves+2) \times \dots \times totalMoves $$

This is exactly `downMoves` numbers multiplied together (counting from `rightMoves+1` to `totalMoves` gives `downMoves` numbers).

So the full formula becomes:

$$ ways = \frac{(rightMoves+1) \times (rightMoves+2) \times \dots \times totalMoves}{downMoves!} $$

Now both the top and bottom have exactly `downMoves` numbers:

- Top: `rightMoves+1, rightMoves+2, ..., totalMoves`
- Bottom: `1, 2, 3, ..., downMoves`

---

### Step 2: Pair them up, one from top with one from bottom

Instead of multiplying everything on top first and dividing by everything on bottom at the end (which risks very large intermediate numbers), the code pairs them up and does one multiply + one divide immediately, before moving to the next pair:

|Pair number|Top number|Bottom number|
|---|---|---|
|1st|`rightMoves+1`|`1`|
|2nd|`rightMoves+2`|`2`|
|3rd|`rightMoves+3`|`3`|
|...|...|...|
|last|`totalMoves`|`downMoves`|

---

### Step 3: This pairing is exactly what the loop does

```cpp
for (int step = 1; step <= downMoves; step++) {
    ways = ways * (totalMoves - downMoves + step) / step;
}
```

- `totalMoves - downMoves` is just another way of writing `rightMoves`.
- So `totalMoves - downMoves + step` = `rightMoves + step`.
- When `step = 1`, this gives `rightMoves + 1` — the **first** top number.
- When `step = 2`, this gives `rightMoves + 2` — the **second** top number.
- This continues until `step = downMoves`, giving `rightMoves + downMoves = totalMoves` — the **last** top number.

At the same time, `step` itself walks through `1, 2, 3, ..., downMoves` — exactly the bottom numbers.

So each loop pass performs one row of the pairing table above: multiply by that row's top number, divide by that row's bottom number, right away.

---

### Step 4: Why divide immediately instead of at the end

If all the top numbers were multiplied first (`(rightMoves+1) * (rightMoves+2) * ... * totalMoves`), that product could become very large before ever dividing. By dividing after each single multiplication, the running value of `ways` stays small and manageable throughout the loop — and it always comes out as a whole number at each step, so nothing is lost.

## Clarifying step, rightMoves, and downMoves in the Loop

### Confirming the three key points

**1. `totalMoves - downMoves = rightMoves`**

Correct. This is just rearranging `totalMoves = downMoves + rightMoves`.

**2. `step` fills in the numbers left after `rightMoves!` was cancelled**

Correct.

- `rightMoves!` was already cancelled out from `totalMoves!` during the formula simplification (the numbers `1` through `rightMoves` are gone).
- What remains to multiply is only the numbers **after** `rightMoves`: `rightMoves+1, rightMoves+2, ..., totalMoves`.
- `step` counts `1, 2, 3, ...` and gets added to `rightMoves` each time, so `rightMoves + step` walks through exactly those remaining numbers, one at a time.

**3. `step` builds up division by `downMoves!`, one factor per pass**

Close, with one precise correction:

- `step` is not "dividing by `downMoves`" as a single value.
- Instead, `step` itself **is** the divisor, and it changes every loop pass: first divide by `1`, then `2`, then `3`, up to `downMoves`.
- Together, all these divisions (`÷1, ÷2, ÷3, ... ÷downMoves`) combine to equal dividing by `downMoves!` (since `downMoves! = 1 × 2 × 3 × ... × downMoves`).

**Summary sentence:** On each pass, `step` does two jobs at once — it picks the next number after `rightMoves` to multiply by (`rightMoves + step`), and it provides the next factor of `downMoves!` to divide by (`step`). By the time the loop finishes, all of `downMoves!` has been divided out, one piece at a time.

---

### Important clarification: rightMoves (value) is NOT the same as downMoves (value)

**Question:** Does "the numbers left after cancellation" being related to `downMoves` mean `rightMoves` equals `downMoves`?

**Answer: No.** There is a difference between the _value_ `rightMoves` and the _count_ of numbers remaining after cancellation.

- `rightMoves` (the value) tells you **where the remaining list of numbers starts**.
- `downMoves` (the value) tells you **how many numbers are in that remaining list**.

These are two different roles. They are not equal to each other in general (unless `m` happens to equal `n`).

**Why the count equals `downMoves`:**

After cancelling `rightMoves!` from `totalMoves!`, the numbers left to multiply are:

```
rightMoves+1, rightMoves+2, ..., totalMoves
```

Since `totalMoves = rightMoves + downMoves`, this list runs from `rightMoves+1` to `rightMoves+downMoves` — which is exactly `downMoves` numbers long.

---

### Quick check with example: m = 3, n = 2

- `rightMoves = 1`, `downMoves = 2`, `totalMoves = 3`
- Remaining numbers after cancellation: `2, 3` → that is `2` numbers
- Count matches `downMoves = 2` ✓
- But the value `rightMoves = 1` is not equal to `2` — so `rightMoves` (value) is not equal to `downMoves` (value), even though the **count** of remaining numbers matches `downMoves`

---

### One-line takeaway

`rightMoves` tells you where the multiplication list starts; `downMoves` tells you how long that list is (and how many division steps are needed). Same numbers used in two different roles — not the same thing.

---

### Full trace example: m = 3, n = 2

`downMoves = 2`, `rightMoves = 1`, `totalMoves = 3`

**Formula pairing table**

|Pair|Top|Bottom|
|---|---|---|
|1|1+1 = 2|1|
|2|1+2 = 3|2|

**Code trace**

|step|`ways` before|multiply by|divide by|`ways` after|
|---|---|---|---|---|
|1|1|2|1|2|
|2|2|3|2|3|

Same numbers, same order, same final answer: `3`.
[[Combination]]

---

### One-line summary

The code represents the formula's numerator and denominator, both broken into `downMoves` matching pairs, multiplied and divided one pair at a time so the numbers stay small. `step` generates each pair's top number (`rightMoves + step`) and bottom number (`step`) together.

**Code**

```cpp
class UniquePaths {
public:
    int count(int m, int n) {
        int totalMoves = (m - 1) + (n - 1);   // total steps the robot takes
        int downMoves = m - 1;                 // number of down moves to place among totalMoves

        long long ways = 1;
        // Calculate C(totalMoves, downMoves) step by step,
        // multiplying and dividing together so numbers stay small
        // and division always comes out even (no remainder)
        for (int step = 1; step <= downMoves; step++) {
            ways = ways * (totalMoves - downMoves + step) / step;
        }

        return (int)ways;
    }
};
```

**Worked example**: `m = 3`, `n = 2`

- `totalMoves = (3-1) + (2-1) = 3`
- `downMoves = 3-1 = 2`

Loop steps:

- `step = 1`: `ways = 1 * (3 - 2 + 1) / 1 = 2`
- `step = 2`: `ways = 2 * (3 - 2 + 2) / 2 = 3`

Final answer: `3`

Check by hand (3 rows, 2 columns):

1. down, down, right
2. down, right, down
3. right, down, down

3 paths — matches.

**Complexity**

- Time: O(min(m, n))
- Space: O(1)

---
### Summary Table

|Approach|Time|Space|
|---|---|---|
|2D DP|O(m x n)|O(m x n)|
|1D DP|O(m x n)|O(n)|
|Combinatorics|O(min(m, n))|O(1)|

---
### When to Use Which

- In an interview: start with the 2D DP solution, since it directly shows the reasoning.
- If asked to optimize space: mention the 1D DP solution.
- If asked for the most efficient solution: mention combinatorics, and be ready to explain why the division always works evenly (a known property of computing combinations this way).