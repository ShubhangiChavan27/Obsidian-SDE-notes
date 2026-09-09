## Why is repeated division "O(log n)"?

**Claim:** dividing a number by 10 repeatedly until it reaches 0 takes `O(log n)` steps.

**True, but ==only for _repeated_ division==** — a single division (`n / 10`) done once is O(1), constant time. The `O(log n)` only appears when counting how many times you can repeat the division before reaching 0 (or 1).

**Why:** the number of divisions needed is proportional to the number of digits in `n`, which is `log₁₀(n)`.

Example with `n = 1000` (4 digits):

```
1000 / 10 = 100
100 / 10 = 10
10 / 10 = 1
1 / 10 = 0
```

4 steps, and `log₁₀(1000) = 3` — roughly matching (off by one is expected; that's what "logarithmic" growth looks like, not an exact formula).

cpp

```cpp
int count = 0;
while (n > 0) {
    n = n / 10;
    count++;
}
// count is O(log n)
```

**Connection to the Euclidean GCD algorithm** this is the same reasoning behind why `findGcd` runs in `O(log(min(a,b)))` time — each step reduces the number by a proportional/multiplicative factor rather than a fixed amount, so the total ==number of steps grows logarithmically rather than linearly==.  [[Euclidean GCD]]