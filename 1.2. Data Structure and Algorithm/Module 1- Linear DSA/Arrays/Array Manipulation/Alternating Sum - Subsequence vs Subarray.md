## The Common Confusion

It looks like the difference between these two problems is "which one can start with a minus sign." That is **not** correct. In both problems, the first element ever chosen always gets the **+** sign — this is fixed by the problem's own definition (position 0 is always added). So this is not where the two problems differ.

## The Real Difference: Can We Skip a Number?

||1911 — Subsequence|2036 — Subarray|
|---|---|---|
|Can the first pick be "-"?|No, always "+"|No, always "+"|
|Can we skip a number and keep our current state unchanged?|**Yes** — elements can be left out|**No** — every number between the start and end must be included|

This one difference changes the recurrence formulas.

## Side-by-Side Recurrences

**1911 (subsequence) — `sumAfterAdd` / `sumAfterSubtract`:**

```
sumAfterAdd      = max(sumAfterAdd_old,      sumAfterSubtract_old + num)
sumAfterSubtract = max(sumAfterSubtract_old, sumAfterAdd_old      - num)
```

**2036 (subarray) — `sumEndAdd` / `sumEndSubtract`:**

```
sumEndAdd      = max(num, sumEndSubtract_old + num)
sumEndSubtract =          sumEndAdd_old      - num
```

## Why the Formulas Differ

**1911 keeps the old value as an option, in both lines.** `max(sumAfterAdd_old, ...)` and `max(sumAfterSubtract_old, ...)` both mean: "I can skip this number completely, and my best answer so far stays exactly as it was." This is only possible because a subsequence is allowed to leave numbers out.

**2036 has no such option for `sumEndSubtract`.** `sumEndSubtract` means "a subarray whose last element is `nums[i]` itself." We cannot skip `nums[i]` and still say the subarray "ends at i" — if `nums[i]` is left out, that subarray does not reach index i at all. So `sumEndSubtract` is forced to be `sumEndAdd_old - num`, with no "keep the old value" choice.

**2036's `sumEndAdd` still has a "start new" option (`max(num, ...)`), but not a "skip" option.** `max(num, sumEndSubtract_old + num)` means: either start a brand new subarray right here, or extend the previous one. It does not mean "skip `num`" — both choices inside the `max` still use `num`.

## One-Line Summary

- **1911:** free choice at every number — skip it, add it, or subtract it. Two states, and both states can just carry forward the old value untouched.
- **2036:** every number in the range must be used — start fresh or continue, add or subtract. Only the "add" state can start fresh; the "subtract" state must always continue from "add," because a subarray always begins with "+".

## Related Notes

- 1911. Maximum Alternating Subsequence Sum [[Maximum Alternating Subsequence Sum]]
- 2036. Maximum Alternating Subarray Sum [[Maximum Alternating Subarray Sum]]