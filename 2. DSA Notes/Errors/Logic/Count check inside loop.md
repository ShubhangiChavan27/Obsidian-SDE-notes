
---
## Rule

If a condition depends on the **final** value of a count, check it **after** the loop ends — not inside the loop while the count is still changing.

## Concept

A count that is still being built up inside a loop is **not final** until the loop finishes. If you check it too early:

- The check can fire **too soon** — before all items have been counted, so the count you tested is only partial.
- The check can fire **too many times** — once for every loop step where the condition happens to be true, instead of just once at the end.
- A case that should have been rejected (because the true final count is different) can get wrongly accepted, since the loop hadn't finished counting yet.

The fix is always the same: ==separate "counting" from "deciding"== into two steps — first let the loop finish counting, then make the decision using the completed count.

## Simple syntax

**Wrong:**

```cpp
for (...) {
    count++;
    if (count == target) {
        // do something
    }
}
```

**Correct:**

```cpp
for (...) {
    count++;
}
if (count == target) {
    // do something
}
```
---

## General takeaway across all examples

The same shape of mistake appears whether counting divisors, vowels, or prime factors:

1. There is an **inner loop** that builds up a count.
2. There is a condition that depends on the **final** value of that count (`count == target`).
3. The mistake is placing that condition **inside** the inner loop, so it fires the moment the count reaches the target — not once the count is guaranteed to be final.

**Rule of thumb:** If the condition uses the word =="exactly" or "total"==, the check almost always belongs ==_after_ the loop== that produces the count, not inside it.

Reference:
[[Perfect Square]]