## Problem

Given an array `arr[]` with `N` elements, we can perform two operations:

### Operation 1: Split

Split an element `B` into two elements `C` and `D` such that:

B=C+D

Example:

```text
24 → 12, 12
```

because:

```text
24 = 12 + 12
```

### Operation 2: Merge

Merge two elements `P` and `Q` using XOR:

$P,Q \rightarrow P \oplus Q$

Example:

```text
9, 17 → 9 XOR 17 → 24
```

### Goal

Determine whether it is possible to transform the array into:

```text
[0]
```

after performing several split and merge operations.

---

# Key Observation

The most important property of XOR is:

$X ⊕ X =0$

Therefore, if we can create two equal numbers:

```text
[X, X]
```

we can merge them:

```text
X XOR X = 0
```

and obtain:

```text
[0]
```

---

# How Can We Create Two Equal Numbers?

Suppose we have a number `X`.

If `X` is even, we can split it into:

```text
X → X/2, X/2
```

For example:

```text
24 → 12, 12
```

Then:

```text
12 XOR 12 = 0
```

Therefore:

```text
Even X
  ↓
X/2 + X/2
  ↓
[X/2, X/2]
  ↓
X/2 XOR X/2
  ↓
[0]
```

So we need to somehow obtain an **even number**.

---

# How Do We Get One Number?

We can merge all elements of the array using XOR.

For example:

```text
arr = [9, 17]
```

Merge:

```text
9 XOR 17 = 24
```

Now:

```text
[24]
```

Since `24` is even:

```text
24 → 12, 12
```

Then:

```text
12 XOR 12 = 0
```

Complete sequence:

```text
[9, 17]
     ↓ XOR
[24]
     ↓ split
[12, 12]
     ↓ XOR
[0]
```

Therefore the answer is **YES**.

---

# Important Parity Observation

We don't actually need to calculate the complete XOR.

We only need to know whether the XOR result is **even or odd**.

Remember:

```text
Even → last bit is 0
Odd  → last bit is 1
```

For the last bit:

```text
0 XOR 0 = 0
0 XOR 1 = 1
1 XOR 0 = 1
1 XOR 1 = 0
```

Therefore:

```text
Odd XOR Odd   → Even
Odd XOR Even  → Odd
Even XOR Even → Even
```

So **two odd numbers cancel their last `1` bit**.

---

# Main Condition

The XOR of all elements is even **if and only if the number of odd elements is even**.

Therefore:

```text
Number of odd elements is EVEN → YES
Number of odd elements is ODD  → NO
```

---

# Example 1

```text
arr = [9, 17]
```

Both are odd:

```text
9  → odd
17 → odd
```

Number of odd elements:

```text
oddCount = 2
```

`2` is even.

Therefore:

```text
YES
```

Actual sequence:

```text
[9, 17]
   ↓
[9 XOR 17]
   ↓
[24]
   ↓
[12, 12]
   ↓
[0]
```

---

# Example 2

```text
arr = [1]
```

`1` is odd.

```text
oddCount = 1
```

`1` is odd.

Therefore:

```text
NO
```

We cannot split `1` into two equal integer values:

```text
1 → 0.5 + 0.5
```

which is not valid if the elements must be integers.

---

# Example 3

```text
arr = [2]
```

`2` is even.

```text
oddCount = 0
```

`0` is even.

Therefore:

```text
YES
```

Sequence:

```text
[2]
 ↓ split
[1, 1]
 ↓ XOR
[0]
```

---

# Example 4

```text
arr = [1, 2]
```

There is only one odd element:

```text
1 → odd
2 → even

oddCount = 1
```

Therefore:

```text
NO
```

Indeed:

```text
1 XOR 2 = 3
```

`3` is odd, so we cannot split it into two equal integer values.

---

# C++ Solution

```cpp
class Solution {
public:
    bool canMakeZero(vector<int>& arr) {

        int oddCount = 0;

        for (int i = 0; i < arr.size(); i++) {

            if (arr[i] % 2 != 0) {
                oddCount++;
            }
        }

        return oddCount % 2 == 0;
    }
};
```

---

# Why We Don't Check Adjacent Equal Elements

We don't need something like:

```cpp
if (arr[i] == arr[i + 1])
```

because the elements don't need to be equal initially.

We can **create equal elements using a split**.

Example:

```text
[9, 17]
   ↓ XOR
[24]
   ↓ split
[12, 12]
   ↓ XOR
[0]
```

So the question is not:

> "Do I already have two equal elements?"

The question is:

> "Can I eventually create two equal elements?"

An even number can always be split into two equal halves.

---

# Final Logic

```text
Count the number of odd elements.

        ↓

Is oddCount even?

   YES          NO
    ↓            ↓
   YES           NO
```

Or simply:

```cpp
return oddCount % 2 == 0;
```

---

# Important Things to Remember

### 1. XOR with itself

X⊕X=0X \oplus X = 0

### 2. Even number can be split equally

X even⇒X=X/2+X/2X \text{ even} \Rightarrow X = X/2 + X/2

### 3. Odd XOR Odd is Even

```text
1 XOR 1 = 0
```

The last bits cancel.

### 4. Even number of odd elements

```text
odd + odd → even XOR
```

Therefore:

oddCount is even⇒YES\boxed{\text{oddCount is even} \Rightarrow \text{YES}}

and

oddCount is odd⇒NO\boxed{\text{oddCount is odd} \Rightarrow \text{NO}}

---

# Complexity

We traverse the array once.

### Time

O(N)O(N)

### Space

O(1)O(1)

---

# One-Line Revision

> **Count odd elements. If the count is even → YES; otherwise → NO.**

The core chain to remember:

```text
Even XOR → can split equally
       ↓
[X, X]
       ↓
X XOR X
       ↓
0
```