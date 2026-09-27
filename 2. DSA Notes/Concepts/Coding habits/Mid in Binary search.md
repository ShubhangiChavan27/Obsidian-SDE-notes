### Why `mid = low + (high - low)/2` instead of `mid = (low + high) / 2`

Both formulas give the same midpoint mathematically ==(1-1/2=1/2)==, but they behave differently in C++.

- `(low + high) / 2` can **overflow**. `int` in C++ typically maxes out around `2,147,483,647`. If `low` and `high` are both large, their sum can exceed this limit _before_ the division happens, which is undefined behavior and can produce a negative or garbage `mid`.
- `low + (high - low) / 2` avoids this because `high - low` is just the size of the current search range — always smaller than `high` or `low` alone — so the intermediate value never overflows.

**Example:** `low = 1,500,000,000`, `high = 2,000,000,000`

- `low + high` = `3,500,000,000` → overflows a 32-bit `int`, giving a wrong `mid`.
- `high - low` = `500,000,000` → `/2 = 250,000,000` → `low + 250,000,000 = 1,750,000,000` → correct.

For this matrix problem specifically, overflow would only realistically happen if `m*n` reaches into the billions. But `low + (high - low) / 2` is the standard safe idiom for binary search in C++, so it's good practice to use it by default.
