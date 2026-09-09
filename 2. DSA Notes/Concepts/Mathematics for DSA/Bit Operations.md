A quick-reference table of common bitwise operations and formulas.

| Operation                        | Formula                                                 | What It Does                                      |
| -------------------------------- | ------------------------------------------------------- | ------------------------------------------------- |
| Check even/odd                   | x mod 2= x & 1                                          | 0 = even, 1 = odd                                 |
| Multiply by $2^k$                | $x \ll k = x \times 2^{k}$                              | Left shift multiplies                             |
| Divide by $2^k$                  | $x \gg k = \left\lfloor \dfrac{x}{2^{k}} \right\rfloor$ | Right shift divides (integer division)            |
| XOR with 0                       | $x \oplus 0 = x$                                        | Identity property                                 |
| XOR with self                    | $x \oplus x = 0$                                        | Self-cancellation                                 |
| XOR is commutative               | $x \oplus y = y \oplus x$                               | Order doesn't matter                              |
| Swap without temp variable       | $a = a \oplus b,; b = a \oplus b,; a = a \oplus b$      | Swaps a and b using only XOR                      |
| Find single non-repeating number | $a_1 \oplus a_2 \oplus \dots \oplus a_n$                | Works when all other numbers appear exactly twice |
| Check power of 2                 | x & (x−1)=0                                             | True only when x is a power of 2 (x > 0)          |
| Get rightmost set bit            | x & (−x)                                                | Isolates the lowest set bit                       |
| Clear rightmost set bit          | x & (x−1)                                               | Turns off the lowest set bit                      |
| Count set bits                   | Repeat x= (x & (x−1)) until x=0                         | Brian Kernighan's technique; count iterations     |
| Check if i-th bit is set         | (x ≫ i) & 1                                             | Returns 1 if bit i is set, else 0                 |
| Set the i-th bit                 | x ∣ (1 ≪ i)                                             | Turns bit i on                                    |
| Clear the i-th bit               | x & ∼(1 ≪ i)                                            | Turns bit i off                                   |
| Toggle the i-th bit              | $x \oplus (1 \ll i)$                                    | Flips bit i                                       |

---
[[Array to Single Zero - Split and Merge]]

Odd XOR Odd   → Even
Odd XOR Even  → Odd
Even XOR Even → Even

Ex. 1 XOR 1 = 0

So **two odd numbers produce an even XOR**.

That's why the condition is:

> **The array must contain an even number of odd elements.**