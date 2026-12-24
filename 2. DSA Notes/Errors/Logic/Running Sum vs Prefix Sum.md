They are the same idea. The difference is mostly in how the words are used.

**Running sum** is the total so far while you move through a list. You keep one variable and update it at each step. It is usually used when you only need the current total, for example a running balance or a stream of data.

**Prefix sum** is an array that stores the total up to each position. You build it once and keep it, so you can answer questions about any range later.

**Example:** `arr = [3, 1, 4, 2]`

- Running sum at each step: 3, 4, 8, 10
- Prefix sum array: `[3, 4, 8, 10]`

The numbers are the same. The difference is that the prefix sum array is saved.

**Why the saved array is useful:** it lets you find the sum of any range in O(1) time. For the sum from index `l` to `r`:

```python
# prefix[i] = sum of arr[0..i]
range_sum = prefix[r] - (prefix[l - 1] if l > 0 else 0)
```

For `l = 1, r = 2`: `prefix[2] - prefix[0] = 8 - 3 = 5`, which is `1 + 4`.

**One more detail:** some people build the prefix array with an extra `0` at the start: `[0, 3, 4, 8, 10]`. Then the formula is simply `prefix[r + 1] - prefix[l]`, and you do not need a special case for `l = 0`.

**Short summary:**

||Running sum|Prefix sum|
|---|---|---|
|Stored|Only the current value|Whole array|
|Typical use|One pass, current total|Many range queries|
|Range query|Not possible later|O(1)|

If you like, I can write this as an Obsidian note with a dry run.