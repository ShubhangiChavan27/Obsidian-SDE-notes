#### Bitwise AND vs Equality Check

 Original Code

```cpp
class Alternate {
public:
    bool check(int n) {
        int shiftedNumber = n >> 1;
        int xorResult = n ^ shiftedNumber;
        return (xorResult & (xorResult + 1) == 0);
    }
};
```

### What Went Wrong

In C++, the `==` operator has higher precedence than the `&` operator. This is a common surprise, because in normal math, we tend to read `a & b == c` as `(a & b) == c`, but C++ does not group it that way.

The line:

```cpp
return (xorResult & (xorResult + 1) == 0);
```

is actually evaluated as:

```cpp
return (xorResult & ((xorResult + 1) == 0));
```

Here is what happens step by step:

1. `(xorResult + 1) == 0` is evaluated first. This produces a boolean value: `true` (1) only if `xorResult` is exactly `-1`, otherwise `false` (0).
2. Then `xorResult & (that boolean)` is computed. Since the right side is almost always `0`, the whole expression usually becomes `0`.
3. So the function ends up returning `false` for almost every input, regardless of whether the bits actually alternate. (In this exact case, since the boolean is nearly always 0, the AND result is nearly always 0 too, so the bug generally causes wrong `false` results rather than always `true`.)

The fix is to force the `&` operation to run first, using explicit parentheses:

```cpp
return ((xorResult & (xorResult + 1)) == 0);
```

### Corrected Code

```cpp
class Alternate {
public:
    bool check(int n) {
        // Step 1: shift the number right by 1 bit
        int shiftedNumber = n >> 1;

        // Step 2: XOR the original number with the shifted number
        // If bits alternate, every bit position differs, giving all 1s
        int xorResult = n ^ shiftedNumber;

        // Step 3: check if xorResult is made entirely of 1s
        // A number made entirely of 1s satisfies: value & (value + 1) == 0
        // Parentheses are required here because & has lower precedence than ==
        return ((xorResult & (xorResult + 1)) == 0);
    }
};
```

### Rule to Remember

Whenever mixing bitwise operators (`&`, `|`, `^`) with comparison operators (`==`, `!=`, `<`, `>`), always wrap the bitwise part in its own parentheses. C++ evaluates comparisons before bitwise operators, which is the opposite of what most people expect from reading the expression left to right.