**Related:** Errors > Logic > Time Limit Exceeded (also an integer overflow-adjacent category)

```cpp
long mod = (long)(pow(10, 9) + 7);
...
return (int)left % mod;
```

### Why this is wrong

In C++, a cast like `(int)left` binds before the `%` operator. So this line is actually read as:

```cpp
return ((int)left) % mod;
```

`left` is declared as `long`, and by the end of the binary search it holds the final answer — the actual magical number. For large `n`, `a`, `b`, this value can be much bigger than what an `int` can hold (`int` maxes out around 2.14 billion).

When a `long` value that is too large for `int` is cast to `int`, the high-order bits are discarded. The result is not "the answer, but too big" — it becomes a different, incorrect number entirely (it can even come out negative, since the sign bit may flip).

Applying ==`% mod` after this truncation does not help,== because the correct value is already lost. You are now computing the modulo of a corrupted number.

### The general lesson

Always check what an operator binds to before assuming code does what it "reads like." `(int)left % mod` looks like "take left mod, then cast," but a cast has higher precedence than `%`, so it actually casts first.

[[Nth Magical Number]]