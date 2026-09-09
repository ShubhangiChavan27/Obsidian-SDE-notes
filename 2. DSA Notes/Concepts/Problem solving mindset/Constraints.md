**Constraints ≠ instructions to validate input.**

Constraints tell us the **guaranteed input range** and help us choose an appropriate algorithm.

Only implement boundary/error handling if the problem explicitly asks for it.

### Constraints usually tell you what input you can expect

If the problem says:

```text
Constraints:
2 <= n <= 10000
```

it means the **platform/test cases will provide only valid values**.

So you generally **do not need to write**:

```cpp
if (n < 2 || n > 10000)
{
    // Out of Bound
}
```

The constraint is there to help **you design the algorithm**, not necessarily to tell you to validate the input.

### Think of it this way

```text
Problem statement
       ↓
Constraints
       ↓
What inputs can I expect?
       ↓
Design my solution accordingly
```

For example:

```text
n <= 10000
```

tells you that an:

```cpp
O(n)
```

solution is completely reasonable.

---

### When WOULD you implement validation?

If the problem explicitly says something like:

> If `n` is outside the range, return `"Invalid Input"`.

Then you implement it.

But if it simply says:

```text
Constraints:
2 <= n <= 10000
```

you can assume:

```cpp
2 <= n <= 10000
```

[[Fizz Buzz]]