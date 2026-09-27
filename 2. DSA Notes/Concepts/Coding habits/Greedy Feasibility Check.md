###  Why "At Least m", Not "Exactly m"

**Category:** Concepts > Coding Habits **Related problem:** Magnetic Force Between Balls (Microsoft)

## The Question

In the greedy check function used inside ==binary-search-on-answer== problems, why does the code check:

```cpp
return ballsPlaced >= m;
```

instead of:

```cpp
return ballsPlaced == m;
```

when we only actually have `m` balls to place?

## The Core Idea

If a certain spacing (`minDistance`) is loose enough to fit **more** than `m` balls, it is automatically loose enough to fit **exactly** `m` balls too. You would simply leave some baskets empty. So "at least m" and "exactly m" both count as success  `>=` is the correct, more general check.

In other words: fitting more balls than needed is not a failure, it is a sign that the spacing has room to spare.

## Worked Example

```
position = [1, 2, 3, 4, 5, 6, 7]
m = 3
minDistance being tested = 2
```

Walking left to right, placing a ball whenever the gap from the last placed ball is at least 2:

|Position|Distance from last ball|Placed?|
|---|---|---|
|1|— (first ball)|Yes|
|2|1 → too close|No|
|3|2 → meets 2|Yes|
|4|1 → too close|No|
|5|2 → meets 2|Yes|
|6|1 → too close|No|
|7|2 → meets 2|Yes|

Result: 4 balls could be placed (positions 1, 3, 5, 7), but we only have 3 balls.

This does **not** mean `minDistance = 2` fails. It means the layout has extra room — we would just use 3 of those 4 available slots (for example, 1, 3, 5) and leave basket 7 unused. So `minDistance = 2` is achievable.

## Why This Matters for the Binary Search Direction

The binary search is ==hunting for the **largest** spacing that still works. I==f a spacing lets us fit more balls than needed, that is a signal that we could likely demand an even **larger** (stricter) spacing and still succeed. This is exactly why the search moves toward bigger `minDistance` values after a "room to spare" result.

If the check incorrectly used `==` instead of `>=`, a spacing that easily succeeds (by fitting extra balls) would be wrongly marked as a failure, and the binary search would move in the wrong direction — searching smaller spacings when it should be searching larger ones.

## Note on the Early Exit

```cpp
if (ballsPlaced >= m) {
    return true;
}
```

This early exit means the function usually returns `true` as soon as `m` balls are placed, without finishing the loop. The final line:

```cpp
return ballsPlaced >= m;
```

mainly acts as a safety net for the case where the loop finishes scanning every basket and `ballsPlaced` never reached `m` — in that case, it correctly returns `false`.

## Takeaway (General Pattern)

Whenever a greedy feasibility check is answering "can I achieve at least this much?", the comparison should almost always be `>=` (or `<=`, depending on direction), not `==`. Exact-match thinking is a common trap when moving from "how many can I place" to "did I place enough."