[[Four Divisors]]
### The Doubt : Why the Sqrt Divisor Loop Doesn't Check the Partner Twice

In the square-root divisor-finding loop:
`j` only goes up to the square root of the number. Since the `n/2` method checked the _whole_ range up to `n/2`, it seems like this sqrt method might be checking `partner` a second time somewhere, or missing the check that `partner` is a valid divisor.

## The Answer: No Double-Check Happens

The loop variable `j` only ever takes values from 1 up to `sqrt(x)`. It never reaches or iterates through the `partner` value. `partner` is ==not discovered by looping up to it — it is _calculated instantly_ using `partner = x / j`==, in the same step where `j` is found to be a divisor.

### Why partner is always outside the loop's range

For any number `x`, divisors always occur in pairs `(j, x/j)`. One member of each pair is always ≤ √x, and the other is always ≥ √x. This is a mathematical property of ==factor pairs==, not a coincidence of the code.

So:

- `j` — always found in the low zone: 1 to √x
- `partner` — always sits in the high zone: √x to x

Because the loop stops at √x, it physically visits only the low zone. The high-zone value (`partner`) is never visited by the loop counter — it's ==derived by division, not by iteration.==

### Walkthrough Example: x = 36 (√36 = 6)

The loop runs `j = 1, 2, 3, 4, 5, 6`:

|j|36 % j == 0?|partner = 36/j|Action|
|---|---|---|---|
|1|yes|36|count both 1 and 36|
|2|yes|18|count both 2 and 18|
|3|yes|12|count both 3 and 12|
|4|no|—|skip|
|5|no|—|skip|
|6|yes|6|partner==j → count once|

Notice: the loop never runs `j=12`, `j=18`, or `j=36`. Those numbers are only ever touched as a `partner` value, computed in one step via `x/j`. The loop counter itself never climbs that high.

### Comparison to the n/2 Method

The `n/2` approach physically walks `j` through every value from 1 up to `n/2`, which includes values like 12 and 18 directly as loop iterations. That's real, repeated iteration across the whole range — which is why it's slower.

The sqrt method skips all of that: it only does the "walking" for the low half of the divisor pairs, and gets the high half for free through simple arithmetic.

## The One Case That Needs Special Handling

The only situation where double-counting _could_ happen is when `j == partner` — this occurs when `x` is a perfect square (e.g., 36 = 6 × 6). In that case, `j` and `partner` are the same number, so it must be credited only once. This is exactly what the `if (partner == j)` branch protects against.
## How the Number Itself Gets Included

A natural question: since the loop only goes up to √x, how does the number `x` itself ever get counted as a divisor? (Every number is divisible by itself, but the loop never lets `j` reach `x`.)

The answer: it comes in automatically as the **partner of j=1**, in the very first loop iteration.

When `j = 1`:

cpp

```cpp
partner = x / 1 = x   // the number itself
```

Since `partner != j` (true for any x other than 1), this falls into the `else` branch:

cpp

```cpp
count += 2;
divisorsum += j + partner;   // adds 1 AND x itself, together, in one step
```

This is a useful contrast with the `n/2` method. In that version, the loop range was deliberately shortened to `n/2`, so it could _never_ reach the number itself — meaning the number had to be added manually, before the loop even started:

cpp

```cpp
int divisor_sum = input[i];  // manually seeded
int count = 1;                // manually seeded
```

The sqrt method needs no such manual seeding. Because divisors are discovered in pairs, both ends of the divisor range — the smallest (1) and the largest (x itself) — are captured together in the very first iteration, with no special-case setup required.

## Lesson

- In the sqrt divisor method, `j` and `partner` are never the same loop iteration doing double work — they represent ==two different zones of the divisor range==, discovered together in a single step. The loop only "walks" through the lower half; the upper half is obtained mathematically, not by additional iteration. 
- This pairing is also why the method is self-contained: it needs no manual seeding for the number itself, unlike the `n/2` approach.