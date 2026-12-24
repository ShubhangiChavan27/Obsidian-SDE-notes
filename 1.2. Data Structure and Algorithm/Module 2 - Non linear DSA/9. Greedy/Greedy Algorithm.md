
tags: [dsa, greedy, algorithms] aliases: [Greedy, Greedy Approach]
## 1. What is a Greedy Algorithm?

A greedy algorithm builds a solution step by step. At each step it picks the **best local choice** available right now. It hopes that these local choices will give the best **global** result.

- It makes one decision at a time.
- A decision, once made, is **never reconsidered**.
- The best local choice does not always give the best global answer. So we must check that greedy is correct for the problem.

---

## 2. Two Properties a Greedy Problem Must Have

### A. Greedy Choice Property

A problem has this property if there is an optimal solution that **begins with the greedy choice**.

### B. Optimal Substructure

A problem has this property if an optimal solution to the problem **contains optimal solutions to its smaller subproblems**.

> [!note] Both properties must be true. If only one is true, greedy may give a wrong answer.

---

## 3. How to Create a Greedy Algorithm

1. Find the subproblem of the given problem.
2. Decide what the required solution is (for example: the minimum number of coins, or the shortest path).
3. Create an iterative base case that leads to the goal.

### When can we use a greedy algorithm?

1. The locally optimal choices can build a global solution **without changing earlier decisions**.
2. The problem can be divided easily into subproblems.

---
## 4. How to Identify a Greedy Problem

There is no single rule for every problem. Look for these patterns:

1. The problem asks for a **minimum** or a **maximum**.
2. You can make decisions **one by one**.
3. Choices can be **ordered** using some criterion (sorting is often needed).
4. A locally optimal choice can be **proven safe**.
5. Making a choice **reduces the remaining problem** to a smaller one.

---

## 5. Limitations

1. It may get stuck in a loop, because it does not know about the next greedy choice.
2. Some greedy algorithms cannot handle graphs with negative edges (for example, Dijkstra's algorithm).
3. It is hard to prove that a greedy method is correct. Without a proof, we cannot be sure the answer is optimal.
4. Locally optimal solutions may build a non-optimal global solution.

---

## 6. Example from My Notes: Coin Change (Minimum Coins)

**Problem:** Coins available: ₹50, ₹20, ₹10, ₹5, ₹1. Make the amount ₹86 using the minimum number of coins.

### Logic

1. Sort the coins from largest to smallest.
2. Take the largest coin that is not more than the remaining amount.
3. Use it as many times as possible, then reduce the amount.
4. Move to the next smaller coin. Repeat until the amount is 0.

### Why does greedy work here?

These coin values are such that a bigger coin can always replace many smaller coins. So taking the biggest coin first is safe.

### Code (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

// Returns the minimum number of coins needed to make targetAmount.
// coinValues must be sorted in descending order.
int minCoinsGreedy(vector<int>& coinValues, int targetAmount) {
    int remainingAmount = targetAmount;
    int totalCoins = 0;

    for (int coin : coinValues) {
        // How many coins of this value fit in the remaining amount
        int coinsUsed = remainingAmount / coin;

        totalCoins += coinsUsed;

        // Amount left after using these coins
        remainingAmount = remainingAmount % coin;
    }

    return totalCoins;
}

int main() {
    vector<int> coinValues = {50, 20, 10, 5, 1};
    int targetAmount = 86;

    cout << minCoinsGreedy(coinValues, targetAmount) << endl; // Output: 5
    return 0;
}
```

### Complexity

- Time: O(n), where n is the number of coin types (after sorting, which costs O(n log n)).
- Space: O(1).

### Dry Run (targetAmount = 86)

|Step|Coin|remainingAmount before|coinsUsed = remaining / coin|totalCoins|remainingAmount after = remaining % coin|
|---|---|---|---|---|---|
|1|50|86|86 / 50 = 1|1|86 % 50 = 36|
|2|20|36|36 / 20 = 1|2|36 % 20 = 16|
|3|10|16|16 / 10 = 1|3|16 % 10 = 6|
|4|5|6|6 / 5 = 1|4|6 % 5 = 1|
|5|1|1|1 / 1 = 1|5|1 % 1 = 0|

**Answer:** 5 coins (50 + 20 + 10 + 5 + 1 = 86).

### When greedy fails (counter example)

Coins = {4, 3, 1}, amount = 6.

- Greedy: 4 + 1 + 1 = **3 coins**
- Best: 3 + 3 = **2 coins**

So greedy is wrong here. We need **dynamic programming** instead. This shows why we must prove the greedy choice is safe before using it.

---

## 7. Quick Summary

- Greedy = best local choice at every step, never go back.
- Needs: greedy choice property + optimal substructure.
- Usually asks for a minimum or maximum, and often needs sorting.
- Always test with a counter example or prove correctness.
- If greedy fails, think about dynamic programming.

## 8. Related Notes

- [[Dynamic Programming]]
- [[Disjoint Set Union (DSU)]]
- [[Sorting]]