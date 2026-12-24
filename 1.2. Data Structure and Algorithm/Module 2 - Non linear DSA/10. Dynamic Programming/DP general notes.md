For every DP problem, make sure you can answer these questions without looking at the solution:

1. What is my DP state?
2. What choices can I make?
3. What is my recurrence?
4. What are my base cases?
5. How do I convert recursion into tabulation?

These five questions will help you build the logic independently.

> ```
> Memoisation
> 
> I. countWays() 
> 
> 1. Base case
> 2. Memoization check / Memo lookup
> 3. Calculate using recurrence relation + save
> 4. return
> 
> II. climbStairs()
> 
> 1. Initialise vector
> 2. Call recursive function
> 
> Tabulation
> 
> 1. Base case
> 2. Create DP Vector
> 3. Initialise first two
> 4. Loop from 3 to n
> 5. Return waystoReach[n]
> ```
### Why the Base Cases Are Needed: Out-of-Bounds Array Access

If you skip `if (n == 1) return 1;` and `if (n == 2) return 2;`, look at what happens when `n = 1`:
1. `vector<int> ways(n + 1);` creates a vector of size **2** (valid indices are `0` and `1`).
2. `ways[1] = 1;` succeeds.
3. **`ways[2] = 2;` writes past the end of the vector** (index `2` is out of bounds for a size-2 array!). That is **undefined behavior** in C++—it can crash your program or corrupt memory.

|Concept|Order maintained?|Continuous?|
|---|---|---|
|Subset|No|No|
|Subsequence|Yes|No|
|Subarray|Yes|Yes|

Memory trick
- Subset → Select any elements.
- Subsequence → Select elements in the same order.
- Subarray → Select continuous elements.

Yes! `[7, 9]` **is a valid subset** of `[2, 9, 1, 7]`.

Why? Because a subset doesn't care about the original order. It only cares whether the elements exist in the original array.
However:
- **Subset:** `[7, 9]` → Valid.
- **Subsequence:** `[7, 9]` → Invalid, because 7 comes after 9 in the original array.
- **Subarray:** `[7, 9]` → Invalid, because they are not contiguous and their order is reversed.

Remember: **Every subsequence is a subset, but every subset is not a subsequence.**

**Important for DP and recursion:** Subset Sum, Subset Count and 0/1 Knapsack are commonly solved using the pick/not-pick approach. LCS (Longest Common Subsequence) also uses the concept of maintaining relative order.
