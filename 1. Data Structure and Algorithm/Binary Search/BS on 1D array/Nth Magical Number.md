## Problem

Given `n`, `a`, `b`, find the `n`-th positive number that is divisible by `a` or `b`. Return the answer modulo `10^9 + 7`.

This is LeetCode 878, "Nth Magical Number."

---
## Overall Approach (Binary Search + Inclusion-Exclusion)

The core idea: for any candidate number `mid`, we can count how many numbers from `1` to `mid` are divisible by `a` or `b`, without listing them one by one.

That count is:

```
count(mid) = (mid / a) + (mid / b) - (mid / lcm(a, b))
```

- `mid / a` counts multiples of `a` up to `mid`
- `mid / b` counts multiples of `b` up to `mid`
- `mid / lcm(a, b)` removes numbers counted twice (multiples of both `a` and `b`)

This count only ever increases as `mid` increases, so we can binary search on `mid`: find the smallest `mid` such that `count(mid) >= n`. That smallest `mid` is the answer.

### Binary search bounds

- `left = min(a, b)` — the ==smallest possible magical number== is the smaller of `a` and `b`
- `right = n * min(a, b)` — a safe upper bound, since taking every multiple of the smaller number would reach `n` magical numbers within this range.

### GCD / LCM

`gcd(a, b)` is computed with the standard Euclidean algorithm (repeated `a % b` until `b` becomes `0`). Once we have `gcd`, `lcm(a, b) = (a * b) / gcd(a, b)`.

This overall structure is correct.

---
## The Bug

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

`==left==` is declared as `long`, and by the end of the binary search it holds the ==final answer== — the actual magical number. For large `n`, `a`, `b`, this value can be much bigger than what an `int` can hold (`int` maxes out around 2.14 billion).

When a `long` value that is too large for `int` is cast to `int`, the high-order bits are discarded. The result is not "the answer, but too big" — it becomes a different, incorrect number entirely (it can even come out negative, since the sign bit may flip).

Applying `% mod` after this truncation does not help, because the correct value is already lost. You are now computing the modulo of a corrupted number.

### The general lesson

Always check what an operator binds to before assuming code does what it "reads like." `(int)left % mod` looks like "take left mod, then cast," but a cast has higher precedence than `%`, so it actually casts first.

This is the same family of bug as writing `low + (high - low/2)` instead of `low + (high - low)/2` — operator precedence silently changing the meaning of an expression that looks fine at a glance.

### The fix

Do the modulo first, while the value is still a `long` (no data lost), and cast to `int` only at the very end:

```cpp
return (int)(left % mod);
```

Since `mod = 10^9 + 7`, the result of `left % mod` is guaranteed to be less than `10^9 + 7`, which safely fits inside an `int`. The final cast is now harmless.

---

## Secondary Note (Not a Bug Here, But Fragile)

```cpp
long lcm = (a * b) / gcd(a, b);
```

`a` and `b` are declared as `int`, so `a * b` is computed using plain `int` multiplication before being assigned to a `long`. Under this problem's usual limits (`a, b <= 40000`), `a * b` stays just under the `int` limit, so it happens to work.

However, this is fragile: if the allowed range of `a` or `b` were ever larger, `a * b` would silently overflow before it's stored in a `long`. Safer version:

```cpp
long lcm = ((long)a * b) / gcd(a, b);
```

Casting `a` to `long` before multiplying forces the whole multiplication to happen in `long` arithmetic.

---

## Follow-up: Why `high = mid`, not `high = mid - 1`

This binary search finds the **smallest `mid` where `count(mid) >= n`** ("find first true" pattern).

- `if (count(mid) < n)`: `mid` is definitely too small and can never be the answer. Safe to fully exclude it: `low = mid + 1`.
- `else` (`count(mid) >= n`): `mid` ==_could_ be the answer(since >=)== — we cannot throw it away. So we keep it inside the search range by narrowing the upper bound to it: `high = mid` (not `high = mid - 1`).

Using `high = mid - 1` here would risk discarding the correct answer, because `mid` might actually be the smallest value that satisfies the condition. `high = mid - 1` is only safe when searching for the **largest** value satisfying a condition, not the smallest.

**Rule of thumb:** keep `mid` in the range whenever it could still be the final answer; only exclude it when you've proven it can't be.

---
## Second Version — Additional Bugs Found

A later attempt at this same problem had three more bugs worth recording:

### Bug A (critical): `%` used instead of `/` in the count formula

```cpp
if(((mid%a)+(mid%b)-(mid%lcm))<=n) low=mid+1;
```

The count of numbers divisible by `a` or `b` up to `mid` requires **integer division** (`mid/a`), not modulo (`mid%a`). `mid/a` ==counts multiples of `a`==; `mid%a` is just a remainder and has no relation to counting multiples. This single mistake made the binary search compare against meaningless values.

**Fix:** `(mid/a) + (mid/b) - (mid/lcm)`

### Bug B: `mid` declared as `int` instead of `long`

```cpp
int mid = low + (high-low)/2;
```

`low`/`high` are `long` and can hold values beyond `int` range (since `high = n * min(a,b)` can be large). Assigning into an `int mid` silently truncates. **Fix:** declare `mid` as `long`.

### Bug C: `<= n` used instead of `< n`

```cpp
if(... <= n) low=mid+1;
```

Should be strictly `< n`. With `<=`, once `count(mid)` hits exactly `n`, the code keeps advancing `low` past the correct answer instead of narrowing in on it. Example: `a=2, b=3, n=2` — correct answer is `3`, but with `<=` the search overshoots to `4`.

### Minor: `lcm` computed with `int` multiplication before widening

```cpp
long lcm = (long)(a*b)/gcd(a,b);
```

`a*b` still happens in `int` arithmetic before the cast. Works under typical limits (`a,b <= 40000`) but is fragile. Safer: `((long)a * b) / gcd(a,b)`.

### Corrected second version

```cpp
int nthMagicalNumber(int n, int a, int b) {
    long modulo = (long)pow(10, 9) + 7;
    long low = min(a, b);
    long high = (long)n * min(a, b);
    long lcm = ((long)a * b) / gcd(a, b);

    while (low < high) {
        long mid = low + (high - low) / 2;
        if ((mid / a) + (mid / b) - (mid / lcm) < n) low = mid + 1;
        else high = mid;    //condition for (mid...>=n) = means mid could be answer
    }
    return (int)(low % modulo);
}
```

---

## Takeaways

1. Cast after modulo, not before — `(int)(x % mod)`, never `(int)x % mod`.
2. When mixing `int` and `long`, force the widening cast before any multiplication that might overflow, not after.
3. This bug is invisible on small test cases and only shows up with large `n`/`a`/`b` — a good reminder to test with large boundary values, not just the examples given.
4. In =="find first true" binary search==, keep `mid` in range with `high = mid` whenever `mid` could still be the answer; only exclude with `low = mid + 1` when `mid` is proven too small.
5. Never confuse `%` (remainder) with `/` (integer division, ==i.e. count of multiples==) when building a counting formula — they look similar but mean very different things.
6. Watch for boundary conditions like `<=` vs `<` in binary search comparisons — an off-by-one here can cause the search to overshoot the correct answer.