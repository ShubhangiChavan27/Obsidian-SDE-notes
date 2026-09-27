## Version 1 - Initial Attempt

```cpp
int digits(int n){
     int count=0,lastdigit=0;
     while(n>0){
     lastdigit=n%10;
     n=n/10;
     if(n%lastdigit==0) count++;
     return count;
     }
}
```

**Bugs:**

1. `return count;` sits _inside_ the `while` loop → function exits after checking only the first digit.
2. Checks `n % lastdigit` (the _remaining_ number after removing a digit) instead of the _original_ number.
3. `solve()` calls `digits(left)` every iteration instead of `digits(i)` → same number checked repeatedly.
4. No check for digit `0`.

---

## Version 2 - Second Attempt

```cpp
bool isSelfdividing(int n){
     int original=n,lastdigit=0;
     while(n>0){
     lastdigit=n%10;
     if(original%lastdigit!=0 && lastdigit==0) return false;
     n=n/10;
     }
     return true;
}
```

**Bugs:**

1. **Wrong logic operator (`&&` instead of `||`)** — should reject the number if _either_ condition holds (digit is zero, OR not divisible). Using `&&` requires _both_ to be true, so a non-zero digit that fails divisibility slips through.
2. **Divide-by-zero crash** — C++ evaluates `&&`/`||` left to right. Since `original % lastdigit` is written _first_, it gets evaluated before the zero-check, so `lastdigit == 0` causes undefined behavior (crash) before it's ever caught.

**Fix:** swap the order and use `||`, so the zero-check runs first and short-circuits:

```cpp
if (lastdigit == 0 || original % lastdigit != 0) return false;
```

---

## Version 3 - Third Attempt

```cpp
bool isSelfdividing(int n){
     int lastdigit=0, original=n;
     while(n>0){
          lastdigit=n%10;
          if(lastdigit!=0 && original%lastdigit==0) {
               return true;
          }
          n=n/10;
     }
     return false;
}
```

**Bug: checks if _any_ digit divides the number, instead of requiring _all_ digits to divide it.**

Trace through `n = 26`:

- `lastdigit = 6`: `26 % 6 = 2`, not zero → condition fails, loop continues.
- `lastdigit = 2`: `26 % 2 == 0` → condition is true → **returns `true` immediately**.

`26` gets marked as self-dividing, but it isn't — digit `6` fails (`26 % 6 != 0`). The function returned early on digit `2` without ever confirming digit `6` also works.

**Fix:** flip the logic to ==fail fast on the first bad digit, and only succeed after every digit has been checked==:

```cpp
if (lastdigit == 0 || original % lastdigit != 0) return false;
// ...after the loop:
return true;
```

---

## Final Correct Version

```cpp
class SelfDividingNumbers {
public:
    bool isSelfDividing(int n) {
        int original = n;
        while (n > 0) {
            int digit = n % 10;
            if (digit == 0 || original % digit != 0) {
                return false;
            }
            n = n / 10;
        }
        return true;
    }

    vector<int> solve(int left, int right) {
        vector<int> output;
        for (int i = left; i <= right; i++) {
            if (isSelfDividing(i)) {
                output.push_back(i);
            }
        }
        return output;
    }
};
```

---

## Key Takeaways

- Always separate the **original number** from the **number being broken into digits** — divisibility checks need the original.
- ==`return` inside a loop exits early==; only put it there when you genuinely want to stop after the first iteration.
- Order matters in ==short-circuit conditions== (`&&` / `||`) — put the "safe" check first when it guards against something unsafe (like division by zero).
- `&&` requires both conditions true; `||` requires only one. Pick based on whether you want "reject if any condition fails" (→ `||`) or "reject only if all fail" (→ `&&`).
- **"Any" vs "all" loop pattern:** if the requirement is =="all items must satisfy X", fail fast== (`return false`) the moment one item breaks the rule, and only `return true` after the loop completes. If the requirement is "==at least one item must satisfy X==", it's the reverse: succeed fast (`return true`) the moment one item matches, and only `return false` after the loop completes. Mixing these up (returning `true` early when you need "all") lets bad values slip through unchecked.

### Related

- See: Errors > Syntax > Vector Initialization