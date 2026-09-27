## Problem

Given a signed 32-bit integer `x`, return `x` with its digits reversed. If reversing causes the value to go outside the signed 32-bit integer range (`INT_MIN` to `INT_MAX`), return `0`.

---
## Bug 1 — `x` never updated (infinite loop)

```cpp
while(x>0){
    lastdigit=x%10;
    reversenum= (reversenum*10)+lastdigit;
    lastdigit=x/10;   // wrong: overwrites lastdigit, x itself never shrinks
}
```

`x/10` was being stored into `lastdigit` instead of into `x`. Since ==`x` never changes, the loop condition `x>0` stays true forever==.

**Fix:** update `x` directly.

```cpp
x = x / 10;
```

---

## Bug 2 — Negative numbers not handled

```cpp
while(x>0){   // skips negative x entirely
```

**Fix:** use `x != 0` instead of `x > 0`. In C++, `%` and `/` preserve sign for negative operands (e.g. `-123 % 10 == -3`, `-123 / 10 == -12`), so digits and sign come out correctly without extra logic.

```cpp
while (x != 0) {
```

---

## Bug 3 — Overflow check on the wrong variable type

If `reversenum` is declared as ==`int`, the check== `reversenum > INT_MAX` can ==**never** be true== — an ==`int` can't hold a value bigger than `INT_MAX`== in the first place. The overflowing computation `reversenum*10 + lastdigit` becomes undefined behavior. On one run this "wrapped around" and silently produced a wrong answer (`1056389759` instead of the expected `0` for input `1534236469`) instead of erroring out.

**Fix:** declare `reversenum` as `long` (or `long long` for portability — see note below) so it can safely hold values slightly beyond the `int` range before the overflow check runs.

```cpp
long reversenum = 0;
```

---

## Bug 4 — Overflow check placed _before_ the update, not after

```cpp
if(reversenum>INT_MAX || reversenum<INT_MIN){   // checks the OLD value
    return 0;
}
reversenum = (reversenum*10)+lastdigit;          // THEN updates it
```

This checks last iteration's result, not the value about to be computed this iteration. If overflow happens on the very last digit, the loop exits (`x` becomes `0`) before the next check ever runs — the overflowed value slips through and gets returned.

**Fix:** compute `reversenum` first, then check it, every iteration.

```cpp
reversenum = (reversenum * 10) + lastdigit;
if (reversenum > INT_MAX || reversenum < INT_MIN) {
    return 0;
}
```

---
## Platform note — `long` vs `long long`

`long` is 64-bit on Linux/Mac, but only 32-bit on Windows (MSVC) — same width as `int`. On MSVC, `reversenum*10+lastdigit` could overflow `long` itself before the check runs. Use `long long` instead for a fix that's safe on any platform.

---
## Final Corrected Solution

```cpp
class Solution {
public:
    int reverse(int x) {
        int lastdigit = 0;
        long long reversenum = 0;   // long long: safe on all platforms
        while (x != 0) {
            lastdigit = x % 10;
            x = x / 10;
            reversenum = (reversenum * 10) + lastdigit;

            if (reversenum > INT_MAX || reversenum < INT_MIN) {
                return 0;
            }
        }
        return (int)reversenum;
    }
};
```

---

## Alternate Approach — Pre-Check Overflow (Pure `int`, No `long long`)

Instead of computing `reversenum*10+lastdigit` first and then checking whether it overflowed (which needs a wider type like `long long` to safely observe the overflow), this method predicts overflow **before** it happens, so `reversenum` can stay a plain `int`.

```cpp
if(reversenum>INT_MAX/10 || reversenum<INT_MIN/10){
    return 0;
}
```

`INT_MAX/10 = 214748364` and `INT_MIN/10 = -214748364` (integer division truncates toward zero). If `reversenum` is strictly greater than `214748364`, then `reversenum*10` is guaranteed to exceed `INT_MAX` regardless of the digit added — so it's safe to return `0` before the overflowing multiplication ever happens.

### Edge case this simple check misses

If `reversenum` is **exactly** `214748364`, then `reversenum*10 = 2147483640`. Adding a `lastdigit` of `0`–`7` stays within `INT_MAX` (`2147483647`), but `8` or `9` pushes it over — and `214748364 > 214748364` is false, so the check above doesn't catch it.

**Fix:** add an equality check against the last digit.

```cpp
if (reversenum > INT_MAX/10 || (reversenum == INT_MAX/10 && lastdigit > 7)) {
    return 0;
}
if (reversenum < INT_MIN/10 || (reversenum == INT_MIN/10 && lastdigit < -8)) {
    return 0;
}
reversenum = reversenum*10 + lastdigit;
```

### Two more bugs hit while implementing this method

**Bug A — check placed before `lastdigit` is computed for this iteration**

```cpp
while(x!=0){
     if(reversenum>INT_MAX/10 && lastdigit>7 || ...){   // uses OLD lastdigit
        return 0;
    }
    lastdigit=x%10;   // computed AFTER the check
```

On the first loop pass, `lastdigit` is still its initial value (`0`), not the digit about to be added. On later passes, it's checking last iteration's digit, not this one's.                                                          **Fix:** compute `lastdigit` first, then check.

**Bug B — `&&` used instead of `||` for the general overflow condition**

```cpp
reversenum>INT_MAX/10 && lastdigit>7   // wrong
```

This only triggers overflow when **both** conditions are true together. But if `reversenum` is already strictly greater than `INT_MAX/10`, the multiply alone guarantees overflow — regardless of `lastdigit`. The `lastdigit>7` check only belongs with the narrower ==_equality_ edge cas==e (`reversenum == INT_MAX/10`), not the general one.                                                                         **Fix:** use `||` to separate the general case from the boundary case, as shown below.

### Full Solution — Method 2 (final, working version)

```cpp
class Solution {
public:
    int reverse(int x) {
        int reversenum = 0;
        while (x != 0) {
            int lastdigit = x % 10;   // computed first, before any check
            x = x / 10;

  if (reversenum > INT_MAX/10 || (reversenum == INT_MAX/10 && lastdigit > 7)) {
                return 0;
            }
  if (reversenum < INT_MIN/10 || (reversenum == INT_MIN/10 && lastdigit < -8)) {
                return 0;
            }

            reversenum = reversenum*10 + lastdigit;
        }
        return reversenum;
    }
};
```

### Method 1 vs Method 2

||Method 1 (`long long`)|Method 2 (pre-check, pure `int`)|
|---|---|---|
|Extra type needed|Yes — `long long`|No — stays `int` throughout|
|When overflow is checked|After computing the new value|Before computing the new value|
|Edge case to watch|Check must run _after_ the update, every iteration|Must handle the exact-boundary case (`== INT_MAX/10` or `== INT_MIN/10`) separately|

---

## Key Takeaways

- **Update the ==loop control variable== itself** (`x`), not a decoy variable — a typo like storing `x/10` into the wrong variable causes an infinite loop.
- **`x != 0` handles negatives correctly**; `x > 0` silently skips them. C++'s `%` and `/` already preserve sign for negative operands.
- **Overflow checks only work if the variable holding the value is wide enough to exceed the limit being checked** — checking ==`int > INT_MAX`== on an `int` variable is ==always false==, by definition.
- **Check overflow _after_ computing the new value, not before** — checking the old value means the last iteration's overflow can slip through undetected.
- **`long` is not guaranteed 64-bit across platforms** (32-bit on MSVC) — prefer `long long` when portability matters.
- **Extract a value before checking or using it in that same iteration** — checking `lastdigit` before computing it means the check runs against stale (or uninitialized) data.
- **`&&` vs `||` changes what a boundary check actually catches** — a general overflow condition and a narrow equality edge case usually need to be combined with `||` (either is enough to trigger), not `&&` (both required).