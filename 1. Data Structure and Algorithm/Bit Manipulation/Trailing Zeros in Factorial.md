
**Folder:** Errors > Logic > Missing Break in Digit Loop **Folder:** Errors > Logic > Integer Overflow in Factorial

## Original Buggy Code

```cpp
class Factorial {
public:
    int fact(int n){
        if(n==0) return 1; //0!=1
        return n*(fact(n-1));
    }
    int solve(int n) {
        int f = fact(n);
        int trailing = 0;
        while(f != 0){
            int digit = f % 10;
            if(digit == 0) trailing++;
            f /= 10;
        }
        return trailing;
    }
};
```

## Bug 1: Missing break — counts zeros anywhere, not just trailing ones

The loop walks through every digit of the factorial but never stops when it hits a non-zero digit. So it counts zero digits that appear in the middle of the number too, not only the ones at the end.

**Fix:** break as soon as a non-zero digit is found.

```cpp
while (f != 0) {
    int digit = f % 10;
    if (digit == 0) {
        trailing++;
    } else {
        break;
    }
    f /= 10;
}
```

## Bug 2: Integer overflow — `fact(n)` breaks for n >= 13

`int` can hold values up to about 2.1 billion. `13!` is already over 6 billion, so `fact(n)` overflows for any `n` of 13 or more, producing meaningless results. Problems asking for "trailing zeros in n!" often use large `n` (100, 1000...), so computing the factorial directly is not a workable approach at all.

## Correct Approach: Count Factors of 5

A trailing zero comes from a factor of 10 = 2 × 5. Across 1..n, factors of 2 are far more common than factors of 5, so the count of 5s is the limiting factor — we only need to count those.

```cpp
int solve(int n) {
    int count = 0;
    for (long long p = 5; p <= n; p *= 5) {
        count += n / p;
    }
    return count;
}
```

- `n / 5` counts multiples of 5 (each contributes one factor of 5)
- `n / 25` adds the extra factor from multiples of 25 (5×5)
- `n / 125` adds the extra factor from multiples of 125 (5×5×5)
- ...continue while `p <= n`

**Example (n = 25):**

- Multiples of 5: 25/5 = 5
- Multiples of 25: 25/25 = 1
- Total = 6 trailing zeros in 25!

### Simplified Version

Divides `n` itself repeatedly instead of tracking a separate `p`:

```cpp
int solve(int n) {
    int count = 0;
    while (n > 0) {
        n = n / 5;
        count += n;
    }
    return count;
}
```

Trace for n = 25: 25→5 (count=5), 5→1 (count=6), 1→0 (count=6). Same result, one variable instead of two.

## Takeaways

- Always add a `break` when only leading/trailing elements matter, not all matches.
- Never compute `n!` directly for large `n` — use a mathematical shortcut instead.
- For trailing zero problems, count factors of 5, since factors of 2 are never the bottleneck.