
### Attempt 1

```cpp
if((n && (n-1))==0){
    return true;
}
```

**Bug:** Used logical AND (`&&`) instead of bitwise AND (`&`). `n && (n-1)` only checks if both are non-zero (truthy) and gives `0` or `1` — it does not test the bit pattern of `n` at all.

**Fix:** Use `(n & (n-1))`. A power of two has exactly one bit set (e.g. `1000`). Subtracting 1 flips that bit and everything after it (`0111`). ANDing the two gives `0` only for powers of two.

### Attempt 2

```cpp
if (n>=0){
    if((n & (n-1))==0){
        return true;
    }
}
else{
    return false;
}
```

**Bug 1:** `n >= 0` includes `0`. For `n = 0`: `(0 & -1) == 0` is true, so the function wrongly returns `true`. `0` is not a power of two — condition should be `n > 0`.

**Bug 2:** Missing `return` when the inner `if` is false. Control falls off the end of the function with no return value — undefined behavior in C++.

### Correct Version

```cpp
class Solution {
public:
    bool isPowerOfTwo(int n) {
        return n > 0 && (n & (n - 1)) == 0;
    }
};
```

### Trace (n = 8)

- Binary of 8: `1000`
- Binary of 7 (n-1): `0111`
- `1000 & 0111 = 0000` → power of two ✅

