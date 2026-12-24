| **`.rbegin()`** | The **last actual element** in the container.   \|     Starting point for reverse iteration.                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **`.rend()`**   | A theoretical element **before the first element**.       \|                                   Stopping point for reverse iteration. |
We want the numbers with the **highest** count first, but ==🟡`sort` arranges elements from smallest to largest by default.==

`rbegin()` and `rend()` are reverse iterators. They look at the vector from the last element to the first. When `sort` puts the smallest element at the start of this reversed view, that element is really at the end of the vector. So the vector itself ends up from largest to smallest.

Example with `countAndValue = [(1,3), (3,1), (2,2)]`:

- Normal order: `(1,3), (3,1), (2,2)`
- The reversed view reads: `(2,2), (3,1), (1,3)`
- `sort` puts this view in ascending order: `(1,3), (2,2), (3,1)`
- The real vector, read from the front, is now `(3,1), (2,2), (1,3)`. The highest count is first.

A pair is compared by its first value (the count) first, and by the second value (the number) only if the counts are equal. This is why we store `(count, number)` and not `(number, count)`.

There is a clearer way to write the same thing, and I would suggest it for your notes:

```cpp
sort(countAndValue.begin(), countAndValue.end(), greater<pair<int, int>>());
```

Here ==🟡`greater` tells `sort` to put larger elements first.== The result is the same. Both are correct, but this version shows the meaning directly, so it is easier to read later.
