### 1. `push_back()` does NOT remove from the original vector

```cpp
output.push_back(positives[i]);
```

This **copies the value** from `positives` into `output`.

Example:

```text
positives = [2, 4, 6]
output    = []

output.push_back(positives[0])

positives = [2, 4, 6]
output    = [2]
```

The `2` remains in `positives`.

---

### 2. `i` and `j` retain their values after a loop

In the code:

```cpp
int i = 0, j = 0;
```

`i` and `j` are **local variables**, not global variables.

A `while` loop does **not reset** the variable when it ends.

Example:

```cpp
int i = 0;

while (i < 3) {
    i++;
}

cout << i;
```

Output:

```text
3
```

The value of `i` is retained after the loop.

---

### 3. Why the three `while` loops don't copy elements multiple times

Suppose: [[Alternate Positive Negative Array]]

```text
positives = [2, 4, 6, 8]
negatives = [-1, -3]
```

Initially:

```text
i = 0
j = 0
```

#### First while

```cpp
while (i < positives.size() && j < negatives.size()) {
    output.push_back(positives[i]);
    output.push_back(negatives[j]);

    i++;
    j++;
}
```

Progress:

```text
i: 0 → 1 → 2
j: 0 → 1 → 2
```

After the loop:

```text
i = 2
j = 2
```

So the first four elements have already been processed.

---

#### Second while

```cpp
while (i < positives.size()) {
    output.push_back(positives[i]);
    i++;
}
```

It starts with:

```text
i = 2
```

Therefore it processes:

```text
positives[2] → 6
positives[3] → 8
```

It **doesn't start from `positives[0]` again**.

---

#### Third while

```cpp
while (j < negatives.size()) {
    output.push_back(negatives[j]);
    j++;
}
```

Here:

```text
j = 2
negatives.size() = 2
```

Therefore:

```text
j < negatives.size()
2 < 2 → false
```

So this loop doesn't execute.

---

### ⭐ Key Concept

**A `while` loop ending does not reset its variables.**

```text
int i = 0

       ↓
while loop
       ↓
i changes
       ↓
loop ends
       ↓
i keeps its new value
       ↓
next loop uses that value
```

Therefore, the three loops work **continuously**, rather than each starting from `0`.

### Remember

> **`push_back()` copies the element. `i++` moves the position forward. The loop does not reset `i` or `j`.**

### Important exception: variable declared **inside** the loop/block

```
while (...) {
    int i = 10;
}

cout << i;   // ERROR
```

Here `i` **doesn't exist outside the `{ }` block** because it was declared inside it.

So for your Obsidian note, I'd write:

> **Variables retain their updated values after `while`, `for`, or `if` blocks, provided the variables were declared outside the block and are still in scope.**