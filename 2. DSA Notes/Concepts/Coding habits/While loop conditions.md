`index < n` vs `index < n - 1`

## The Question

In a two pointer loop, `left` is always behind `right`. So why write `left < n` and not `left < n - 1`?

```cpp
while (left < n && right < n) { ... }
```

## Logic Explanation

The two conditions answer two different questions.

|Condition|Question it answers|When to use|
|---|---|---|
|`index < n`|Is this index valid?|When the code reads `nums[index]`|
|`index + 1 < n` (same as `index < n - 1`)|Does this index have a next element?|When the code reads `nums[index + 1]`|

Valid indexes of an array of size `n` are `0` to `n - 1`. So `index` is valid exactly when `index < n`.

### In the two pointer loop

- `left <= right` is always true, so when `right < n` is true, `left < n` is also true.
- That means `right < n` already protects both pointers. The `left < n` check is not needed for safety, but it is clear and harmless.
- `left < n - 1` would also give the correct answer here, because when `left == n - 1` there is no element after it to pair with. But it says "left has a next element", which this code does not need to know. It is a different idea, so it can confuse the reader and hide bugs if the code changes later.

## Code (C++)

### Case 1: Read only `nums[index]`, so use `index < n`

```cpp
int index = 0;
int n = nums.size();

while (index < n && nums[index] == value) {
    index++;   // skip all elements equal to value
}
```

### Case 2: Read `nums[index + 1]`, so use `index < n - 1`

```cpp
int n = nums.size();
int equalNeighbourCount = 0;

// We compare nums[index] with nums[index + 1],
// so the last valid index to start from is n - 2
for (int index = 0; index < n - 1; index++) {
    if (nums[index] == nums[index + 1]) {
        equalNeighbourCount++;
    }
}
```

## Dry Run

Input: `nums = [1, 1, 2]`, `n = 3`

### Case 2 with the correct condition `index < n - 1` (that is, `index < 2`)

|index|index < 2|Compare|Equal?|equalNeighbourCount|
|---|---|---|---|---|
|0|true|nums[0] with nums[1] = 1 and 1|Yes|1|
|1|true|nums[1] with nums[2] = 1 and 2|No|1|
|2|false|Loop stops||1|

Result: `1`

### Case 2 with the wrong condition `index < n`

At `index = 2`, the condition `2 < 3` is true. The code then reads `nums[index + 1]`, which is `nums[3]`. This is outside the array, so it is undefined behavior.

## Warning: `n - 1` with an unsigned type

`nums.size()` returns an unsigned type (`size_t`). If you write:

```cpp
size_t n = nums.size();
for (size_t index = 0; index < n - 1; index++) { ... }
```

and the array is empty, then `n - 1` becomes a very large number (unsigned wrap around), and the loop runs far past the array.

Safer ways:

```cpp
for (size_t index = 0; index + 1 < n; index++) { ... }   // no subtraction
```

or store the size in a signed `int`, as in `int n = nums.size();`.

## Rules to Remember

- Reading `nums[index]` means check `index < n`.
- Reading `nums[index + 1]` means check `index + 1 < n`.
- Reading `nums[index - 1]` means check `index - 1 >= 0`, or `index > 0`.
- Prefer `index + 1 < n` over `index < n - 1` to avoid problems with unsigned types.
- Choose the condition by **which element the code reads**, not by which pointer is behind.