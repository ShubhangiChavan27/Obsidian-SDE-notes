## Two Basic Rules

### Rule 1: Sequential loops → ADD complexities

```
for (...) {}   // n
for (...) {}   // n
for (...) {}   // n
```

- Each loop runs one after another (not inside each other).
- Total = O(n) + O(n) + O(n) = O(3n) = **O(n)**
- We drop the constant (3) because Big-O cares about growth rate, not exact count.

### Rule 2: Nested loops → MULTIPLY complexities

```
for (...) {          // n
    for (...) {       // n
        for (...) {   // n
            ...
        }
    }
}
```

- Each loop runs inside the other.
- Total = O(n) × O(n) × O(n) = **O(n³)**

---

## Why We Drop Constants

Big-O measures **rate of growth**, not the exact number of operations.

|Actual|Simplified|
|---|---|
|O(5n)|O(n)|
|O(100n)|O(n)|
|O(1,000,000n)|O(n)|

These are not equally fast in real life — O(1,000,000n) runs much slower than O(5n) for the same n. But they all grow **at the same rate** as n increases (linearly), so they belong to the same Big-O category.

**Key idea:** Actual runtime (real speed) and asymptotic growth (Big-O category) are two different things. Big-O tells you how the runtime scales as input grows, not the exact speed.

---

## Time Complexity: Best to Worst

|Order|Complexity|Name|Example|
|---|---|---|---|
|1 (Best)|O(1)|Constant|Accessing an array element by index|
|2|O(log n)|Logarithmic|Binary search|
|3|O(n)|Linear|Single loop through n elements|
|4|O(n log n)|Linearithmic|Merge sort, quick sort (avg case)|
|5|O(n²)|Quadratic|Two nested loops (double loop)|
|6|O(n³)|Cubic|Three nested loops (triple loop)|
|7|O(2ⁿ)|Exponential|Recursive Fibonacci (naive), subsets generation|
|8 (Worst)|O(n!)|Factorial|Generating all permutations|

**General rule of thumb:**

- Sequential code blocks → **add** complexities, then keep only the largest term
- Nested loops/calls → **multiply** complexities
- Always simplify by dropping constants and lower-order terms

**Note :** In computer science, **lower-order terms** mean ==the parts of a mathematical formula that grow slower than the fastest part as the input size gets very large==. We drop them to find the big picture of how long an algorithm takes.

- **Example:** In the expression \(3n^2 + 5n + 2\), the term \(3n^{2}\) is the highest-order term.
- **Dropped parts:** \(5n\) and \(2\) are the lower-order terms. The number \(3\) is a constant factor. 

**How Big-O Notation Uses This** :

- **Big-O Focus:** Big-O notation ==only cares about the worst-case growth rate for huge inputs.==

- **Constant drop:** We change \(3n^{2}\) to just \(n^{2}\).

- **Final result:** The expression simplifies to \(O(n^2)\).