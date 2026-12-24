---
tags:
  - dsa
  - dynamic-programming
  - obsidian-roadmap
topic: 10. Dynamic Programming
---

> [!TIP]
> Group problems by **state & transition pattern** rather than alphabetical order so you can reuse mental templates across questions.

## 1. Grid / Matrix Path DP

- [ ] [[1. Unique Paths]] — Count paths from top-left to bottom-right moving right/down.
- [ ] [[2. Unique Paths II]] — Same grid path counting, adding obstacle (`1`) checks.
- [ ] [[3. Minimum Path Sum]] — Swap "count of paths" for "minimum cost sum" along right/down moves.

## 2. 1D Linear & Non-Adjacent DP

- [ ] [[1. Climbing Stairs]] — Classic 1D recurrence (`dp[i] = dp[i-1] + dp[i-2]`).
- [ ] [[5. House Robber - 1D DP]] — Classic pick/skip non-adjacent elements on a linear array.
- [ ] [[6. House Robber II]] — Circular version of House Robber (run linear DP twice: excluding first vs. excluding last).
- [ ] [[7. Maximum Sum Without Adjacent Elements]] — Direct variant/sibling of House Robber.
- [ ] [[4. Decode Ways]] — 1D counting with conditional transitions (1-digit vs. 2-digit valid decodes).

## 3. Strings, Subsequences & Matching DP

- [ ] [[1. Longest Common Subsequence]] — 2D DP comparing characters of two strings (`s1[i] == s2[j]` vs. mismatch).
- [ ] [[2. Longest Palindromic Subsequence]] — LCS trick: run LCS on a string and its reverse (or interval/2D DP).
- [ ] [[3. Edit Distance]] — 2D string transformation DP (insert, delete, replace).
- [ ] [[4. Regular Expression Matching]] — 2D string/pattern matching with `.` and `*` rules.

## 4. Subsequence Ordering & Sorting + DP

- [ ] [[1. Longest Increasing Subsequence (LIS)]] — Classic subsequence DP (also solvable in $O(n \log n)$ with binary search).
- [ ] [[2. Russian Doll Envelopes]] — 2D extension of LIS (sort envelopes smartly, then apply LIS on one dimension).

## 5. Pairing & Partition / Subset-Sum Style DP

- [ ] [[1. Friends Pairing Problem]] — Stay single or pair with one of the remaining friends.
- [ ] [[2. Number Of Ways To Pair People]] — Closely related to pairing/combinatorial DP transitions.
- [ ] [[7. Ways to Express an Integer as Sum of Powers]] — Counting combinations/ways using powers (knapsack/subset-sum style).

## 6. State-Space / Reachability DP

- [ ] [[1. Minimum Jumps To Reach Home]] — DP/BFS over positions with forward/backward jump constraints and forbidden spots.

---

## Suggested Study Order

1. **Grid DP:**
	[[1. Unique Paths]] → [[2. Unique Paths II]] → [[3. Minimum Path Sum]]
2. **1D Linear DP:** 
	[[1. Climbing Stairs]] → [[5. House Robber - 1D DP]] → [[6. House Robber II]] → [[7. Maximum Sum Without Adjacent Elements]] → [[4. Decode Ways]]
3. **2D String DP:**
	[[1. Longest Common Subsequence]] → [[2. Longest Palindromic Subsequence]] → [[3. Edit Distance]] → [[4. Regular Expression Matching]]
4. **LIS & Specialized DP:** 
	[[1. Longest Increasing Subsequence (LIS)]] → [[2. Russian Doll Envelopes]] → [[1. Friends Pairing Problem]] / [[2. Number Of Ways To Pair People]] / [[7. Ways to Express an Integer as Sum of Powers]] → [[1. Minimum Jumps To Reach Home]]

#### Core Difference: Number of State Variables

- **1D DP (`dp[i]`):** Each state depends on **one** changing variable—usually an index `i` (like day `i`, step `i`, or prefix length `i`), or a single capacity/sum value `j` when items are processed in an outer loop.
- **2D DP (`dp[i][j]`):** Each state depends on **two** changing variables—such as two indices `(i, j)` in two strings/grids, or `(index i, remaining sum/capacity j)` in knapsack/subset problems.
#### Side-by-Side Comparison

|**Dimension**|**1D DP**|**2D DP**|
|---|---|---|
|**State meaning**|Answer for one parameter (e.g., best answer up to index `i`)|Answer for a pair of parameters (e.g., up to index `i` with target/second index `j`)|
|**Typical problems**|Climbing Stairs, House Robber, LIS (basic), 1D-compressed Subset Sum|Longest Common Subsequence, Edit Distance, Grid Paths, 2D Subset Sum|
|**Table shape**|A single 1D array of length $O(N)$ or $O(\text{sum})$|A 2D grid of size $O(N \times M)$ or $O(N \times \text{sum})$|
|**Space complexity**|Usually $O(N)$ or $O(\text{sum})$|Usually $O(N \times M)$ or $O(N \times \text{sum})$, often reducible to 1D|