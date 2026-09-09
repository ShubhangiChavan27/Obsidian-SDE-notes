[[Array]] [[`push_back()` vs Pre-sized Indexing]]

## Core Idea

Converting a **destination index** to the correct **source index** when building one array from another.

> Key question: _"For this destination index, which source index do I read from?"_

## Example: Array Concatenation

`input = [1,2,3]` → `answer = [1,2,3,1,2,3]`, where `n = input.size()`, `answer.size() = 2n`

**Mapping:**

- First half: `answer[i] = input[i]`
- Second half: `answer[i] = input[i - n]`

Why `i - n`? At `i = n`, we want `input[0]` → `n - n = 0`. Pattern holds for all `i ≥ n`.

## Implementation

**Understanding version** (loop over destination):

```cpp
vector<int> answer(2 * n);
for (int i = 0; i < 2 * n; i++) {
    answer[i] = (i < n) ? input[i] : input[i - n];
}
```

**Concise version** (loop over source):

```cpp
vector<int> answer(2 * n);
for (int i = 0; i < n; i++) {
    answer[i]     = input[i];
    answer[i + n] = input[i];
}
```

One source element → written to two destination positions.

## ⚠️ Loop Boundary Trap

If reading `input[i]`, ==always keep `0 ≤ i < input.size()`.==

❌ Wrong:

```cpp
for (int i = 0; i < 2*n; i++)
    answer[i] = input[i];   // out-of-bounds when i = n
```

Cause: loop bound matches _destination_ size, but index is used on _source_ array.

## General 3-Step Pattern

When destination size ≠ source size:

1. Source range → `0 to n-1`
2. Destination range → `0 to (destSize-1)`
3. Destination → Source mapping formula

For concatenation:

```
0 ... n-1   → 0 ... n-1
n ... 2n-1  → 0 ... n-1     (sourceIndex = destIndex - n)
```

## 🧠 When to Recognize This Pattern

Applies to problems involving:

- copying / duplicating an array
- shifting or rotating elements
- rearranging elements
- placing elements into a larger array
- combining two arrays  [[Concatenation of Array]]
- mapping one index range to another

**Before coding, always ask:** _Destination index → Source index — what's the formula?_ This habit prevents most ==off-by-one== and ==out-of-bounds== bugs.

---

#dsa #arrays #index-mapping