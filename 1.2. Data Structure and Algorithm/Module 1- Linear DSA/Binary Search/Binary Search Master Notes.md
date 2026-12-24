
### 1. 1D Array Patterns

| Problem / Pattern        | Time Complexity | Core Idea                                                 |
| :----------------------- | :-------------- | :-------------------------------------------------------- |
| **Lower Bound**          | $O(\log N)$     | First index where `arr[i] >= target`                      |
| **Upper Bound**          | $O(\log N)$     | First index where `arr[i] > target`                       |
| **Search Rotated Array** | $O(\log N)$     | Check which side is sorted; eliminate the non-target side |
| **Find Peak Element**    | $O(\log N)$     | Walk towards the increasing adjacent neighbor             |
| **Single Element**       | $O(\log N)$     | Pair index parity check: `mid ^ 1`                        |

---

### 2. 2D Array Patterns

| Problem | Time Complexity | Core Idea |
| :--- | :--- | :--- |
| **Count Negatives in Matrix** | $O(M + N)$ | Staircase traversal from top-right corner |

---

### 3. Answer Space & Monotonic Functions

| Problem | Time Complexity | Range $[Low, High]$ | Feasibility Check / Condition |
| :--- | :--- | :--- | :--- |
| **Sqrt(x)** | $O(\log n)$ | $[1, n]$ | $mid \times mid \le n$ |
| **Perfect Square** | $O(\log n)$ | $[1, n]$ | $mid \times mid == n$ |
| **Capacity to Ship** | $O(N \log(\sum W))$ | $[\max(W), \sum W]$ | `daysNeeded(mid) <= D` |
| **Koko Eating Bananas** | $O(N \log(\max P))$ | $[1, \max(P)]$ | `hoursNeeded(mid) <= H` |
| **Magnetic Force** | $O(N \log(\text{range}))$ | $[1, \text{max\_dist}]$ | `canPlaceBalls(mid)` |
| **Max Value at Index** | $O(\log(\text{maxSum}))$ | $[1, \text{maxSum}]$ | `calculateMinSum(mid) <= maxSum` |
| **Nth Magical Number** | $O(\log(\min(a,b) \cdot n))$ | $[1, \min(a,b) \cdot n]$ | `mid/a + mid/b - mid/lcm >= n` |

---

### 4. Monotonic Function / Boundary Search

| Problem | Key Formula / Logic |
| :--- | :--- |
| **Nth Digit** | Monotonic length blocks ($9, 180, 2700 \dots$) |
| **Preimage Size of Factorial Zeroes** | Legendre Formula: $f(x) = \sum \lfloor x / 5^k \rfloor$ |