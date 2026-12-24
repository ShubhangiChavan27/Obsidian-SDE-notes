
These are common patterns used to solve array problems quickly. The main idea: instead of recalculating a value (max, sum, product, XOR) again and again, we calculate it once and store it at each index.

---
## General Rules

1. **Including self:** the cumulative value at index `i` counts `arr[i]` itself.
2. **Excluding self:** the cumulative value at index `i` ignores `arr[i]`. Use `arr[i-1]` for prefix, or `arr[i+1]` for suffix, as the =="up to"== point instead.
3. This pattern is not limited to ==sum== — it works the same way for ==max, min, product, XOR,== and other operations, as long as the operation lets you build the answer step by step from the previous result.
4. ==Suffix== arrays are built with a ==reverse loop==, but the logic is the mirror image of the prefix version: same rule, just walking from the end toward the start instead of start toward the end.

---

## 1. Prefix Maximum

A prefix maximum array keeps track of the highest value seen from the start of the array up to each current index.

**Example:** Input: `[1, 3, 2, 5, 4]` Output: `[1, 3, 3, 5, 5]`

**How it works:**

- First element: stays the same, since there is no earlier number to compare with.
- Next elements: compare the current number with the previous maximum.
- Update rule: keep the larger value between the current element and the old maximum.

**Pseudocode:**

```
Set max = INT_MIN
For each number in the list:
    If number > max:
        max = number
    Save max at this position
```

**Time complexity:** O(n)

---

## 2. Prefix Sum

A prefix sum array stores the running total of all elements from the start up to each index.

**Example:** Input: `[1, 3, 2, 5, 4]` Output: `[1, 4, 6, 11, 15]`

**How it works:**

- First element: stays the same.
- Next elements: add the current number to the running total.

**Pseudocode:**

```
Set sum = 0
For each number in the list:
    sum = sum + number
    Save sum at this position
```

**Time complexity:** O(n)

**Common use:** finding the sum of any range `[i, j]` in O(1) time, using `prefixSum[j] - prefixSum[i-1]`.

---

## 3. Suffix Maximum

A suffix maximum array keeps track of the highest value seen from the end of the array up to each current index (going backward).

**Example:** Input: `[1, 3, 2, 5, 4]` Output: `[5, 5, 5, 5, 4]`

**How it works:**

- Last element: stays the same.
- Go from the end toward the start.
- Update rule: keep the larger value between the current element and the max seen so far (from the right side).

**Pseudocode:**

```
Set max = INT_MIN
For each number in the list, starting from the last index and moving backward:
    If number > max:
        max = number
    Save max at this position
```

**Time complexity:** O(n)

---

## 4. Suffix Sum

A suffix sum array stores the running total of all elements from the end up to each index.

**Example:** Input: `[1, 3, 2, 5, 4]` Output: `[15, 14, 11, 9, 4]`

**How it works:**

- Last element: stays the same.
- Go from the end toward the start, adding the current number to the running total.

**Pseudocode:**

```
Set sum = 0
For each number in the list, starting from the last index and moving backward:
    sum = sum + number
    Save sum at this position
```

**Time complexity:** O(n)

---

## 5. Prefix Product

A prefix product array stores the running product of all elements from the start up to each index.

**Example:** Input: `[1, 3, 2, 5, 4]` Output: `[1, 3, 6, 30, 120]`

**Pseudocode:**

```
Set product = 1
For each number in the list:
    product = product * number
    Save product at this position
```

**Note:** if the array has a `0` in it, every product after that index becomes `0`. Handle this case separately in problems like "product of array except self."

**Time complexity:** O(n)

---

## 6. Suffix Product

A suffix product array stores the running product of all elements from the end up to each index.

**Example:** Input: `[1, 3, 2, 5, 4]` Output: `[120, 120, 40, 20, 4]`

**Pseudocode:**

```
Set product = 1
For each number in the list, starting from the last index and moving backward:
    product = product * number
    Save product at this position
```

**Time complexity:** O(n)

**Common use:** combining prefix product and suffix product solves "product of array except self" without using division.

---

## 7. Prefix XOR

A prefix XOR array stores the running XOR of all elements from the start up to each index.

**Example:** Input: `[1, 3, 2, 5, 4]` Output: `[1, 2, 0, 5, 1]`

**Pseudocode:**

```
Set xorValue = 0
For each number in the list:
    xorValue = xorValue XOR number
    Save xorValue at this position
```

**Time complexity:** O(n)

**Common use:** finding XOR of any range `[i, j]` in O(1) time, using `prefixXor[j] XOR prefixXor[i-1]`.

---

## 8. Suffix XOR

A suffix XOR array stores the running XOR of all elements from the end up to each index.

**Example:** Input: `[1, 3, 2, 5, 4]` Output: `[1, 0, 3, 1, 4]`

**Pseudocode:**

```
Set xorValue = 0
For each number in the list, starting from the last index and moving backward:
    xorValue = xorValue XOR number
    Save xorValue at this position
```

**Time complexity:** O(n)

---
## Quick Comparison Table

==Note: prefix[] and arr[] - here prefix[] is accumulated value==

| Type           | Direction     | Operation | Formula                    |
| -------------- | ------------- | --------- | -------------------------- |
| Prefix Max     | left to right | max       | `max(prefix[i-1], arr[i])` |
| Prefix Sum     | left to right | add       | `prefix[i-1] + arr[i]`     |
| Suffix Max     | right to left | max       | `max(suffix[i+1], arr[i])` |
| Suffix Sum     | right to left | add       | `suffix[i+1] + arr[i]`     |
| Prefix Product | left to right | multiply  | `prefix[i-1] * arr[i]`     |
| Suffix Product | right to left | multiply  | `suffix[i+1] * arr[i]`     |
| Prefix XOR     | left to right | XOR       | `prefix[i-1] XOR arr[i]`   |
| Suffix XOR     | right to left | XOR       | `suffix[i+1] XOR arr[i]`   |

## Example Problems

### Trapping Rain Water (Prefix Max and Suffix Max, including self)

**Problem:** Given a list of wall heights, find how much water gets trapped between the walls after it rains.

**Idea:** At each index `i`, the water level above that bar depends on the tallest wall to its left AND the tallest wall to its right — whichever of the two is shorter, since water can't rise above the shorter wall. Water trapped at `i` = `min(leftMax, rightMax) - height[i]` (if this is negative, it means 0 water).

Here, "left max" and "right max" must ==**include the current index itself**, because the current bar can itself be the tallest wall on that side.==

**Example:** Input (heights): `[0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]`

- Prefix max (include self): `[0, 1, 1, 2, 2, 2, 2, 3, 3, 3, 3, 3]`
- Suffix max (include self): `[3, 3, 3, 3, 3, 3, 3, 3, 2, 2, 2, 1]`

**Pseudocode:**

```
Build prefixMax[i] = max(prefixMax[i-1], height[i])   // includes self
Build suffixMax[i] = max(suffixMax[i+1], height[i])   // includes self

totalWater = 0
For each index i:
    waterHere = min(prefixMax[i], suffixMax[i]) - height[i]
    totalWater = totalWater + waterHere
```

**Time complexity:** O(n) time, O(n) extra space (can be optimized to O(1) space using two pointers).

---
### Product of Array Except Self (Prefix Product and Suffix Product, excluding self)

**Problem:** Given a list, return a new list where each position holds the product of every other element (not itself), without using division.

**Idea:** For each index `i`, the answer is `prefixProduct[i] * suffixProduct[i]` — the product of everything to the left, times the product of everything to the right. This is why "excluding self" matters here. 

**Example:** Input: `[1, 2, 3, 4]` 
Prefix product (excluding self): `[1, 1, 2, 6]` 
Suffix product (excluding self): `[24, 12, 4, 1]` 
Answer: `[1*24, 1*12, 2*4, 6*1]` → `[24, 12, 8, 6]`  

| Convention            | What prefix[i] means                                                     | Answer formula                          |
| --------------------- | ------------------------------------------------------------------------ | --------------------------------------- |
| Include self, shifted | prefix[i] = product of `arr[0..i]` (includes arr[i])                     | `answer[i] = prefix[i-1] * suffix[i+1]` |
| Exclude self, direct  | prefix[i] = product of everything **before** i (already excludes arr[i]) | `answer[i] = prefix[i] * suffix[i]`     |

---
### Range Sum Query (Prefix Sum, including self)

**Problem:** Answer many queries asking "what is the sum of elements from index `i` to `j`?" quickly.

**Idea:**  
==You need to remove everything BEFORE index i, not including index i.==
Subtracting everything up to i-1 from everything up to j leaves exactly the sum of the range i to j.
Build the prefix sum once. Then any range sum is `prefixSum[j] - prefixSum[i-1]` (O(1) per query instead of re-adding the range every time).

**Complexity:**  Building the prefix or suffix array takes O(n) once, and after that each range query can be answered in O(1) instead of re-scanning the range.

---
### Range XOR Query (Prefix XOR, including self)

**Problem:** Answer many queries asking "what is the XOR of elements from index `i` to `j`?" quickly.

**Idea:** Same as range sum, but with XOR: `prefixXor[j] XOR prefixXor[i-1]` gives the XOR of the range in O(1) per query.

Which operation combines with XOR to answer a range XOR query in O(1), similar to how subtraction is used for range sum?  ==XOR is its own inverse, meaning XOR-ing a value with itself cancels it out,== so applying XOR again removes the unwanted prefix portion.

---
## When to Use These Patterns

- Problems asking about a ==range `[i, j]`== and want a fast answer (sum, product, XOR of that range).
- Problems that need to compare =="everything before index i" with "everything after index i"== (like Trapping Rain Water, or Product of Array Except Self).
- Any problem where recalculating from scratch at each index would be too slow (O(n^2)), and precomputing brings it down to O(n).