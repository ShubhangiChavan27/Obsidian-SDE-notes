## Rule to remember

> When the condition **fails**, always set `low = mid + 1`, never `low = mid`.

Reason: `mid` is calculated as `low + (high - low) / 2`, which **rounds down**. When `high = low + 1`, this gives `mid = low`. So `low = mid` changes nothing and the loop repeats forever.

---

## Problem used for the dry run

Find the **first index** where `arr[index] >= target`.

- `arr = [2, 4, 6, 8]`
- `target = 5`
- Expected answer: index `2` (value `6`)

Loop style: `while (low < high)`

- Condition true (`arr[mid] >= target`): `high = mid` (mid can still be the answer)
- Condition false: `low = ...` (this is the line we are testing)

---

## Wrong code (`low = mid`)

```cpp
// WRONG: low = mid can get stuck in an infinite loop
int firstIndexAtLeastTarget(vector<int>& arr, int target) {
    int low = 0;
    int high = arr.size() - 1;

    while (low < high) {
        int mid = low + (high - low) / 2;   // rounds down

        if (arr[mid] >= target) {
            high = mid;                     // mid may be the answer, keep it
        } else {
            low = mid;                      // WRONG: low may not move
        }
    }
    return low;
}
```

### Dry run (wrong code)

|Step|low|high|mid|arr[mid]|arr[mid] >= 5 ?|Action|New low|New high|
|---|---|---|---|---|---|---|---|---|
|1|0|3|0 + (3-0)/2 = 1|4|No|low = mid|1|3|
|2|1|3|1 + (3-1)/2 = 2|6|Yes|high = mid|1|2|
|3|1|2|1 + (2-1)/2 = **1**|4|No|low = mid|**1**|2|
|4|1|2|1 + (2-1)/2 = **1**|4|No|low = mid|**1**|2|
|...|1|2|1|4|No|low = mid|1|2|

At step 3, `low = 1` and `high = 2`, so `high = low + 1`.

- `(high - low) / 2 = 1 / 2 = 0` (integer division)
- So `mid = low + 0 = low`
- `low = mid` sets `low` to the same value. Nothing changes.
- Step 4 is exactly the same as step 3. The loop never ends.

### The smallest case that shows the problem

|low|high|high - low|(high - low) / 2|mid|
|---|---|---|---|---|
|4|5|1|0|4|

`mid` equals `low`. So `low = mid` is stuck.

---

## Correct code (`low = mid + 1`)

```cpp
// CORRECT: low always moves forward when the condition fails
int firstIndexAtLeastTarget(vector<int>& arr, int target) {
    int low = 0;
    int high = arr.size() - 1;

    while (low < high) {
        int mid = low + (high - low) / 2;   // rounds down

        if (arr[mid] >= target) {
            high = mid;                     // mid may be the answer, keep it
        } else {
            low = mid + 1;                  // mid is not the answer, skip it
        }
    }
    return low;                             // low == high, this is the answer
}
```

### Dry run (correct code)

|Step|low|high|mid|arr[mid]|arr[mid] >= 5 ?|Action|New low|New high|
|---|---|---|---|---|---|---|---|---|
|1|0|3|1|4|No|low = mid + 1|2|3|
|2|2|3|2|6|Yes|high = mid|2|2|

Now `low == high == 2`, so the loop stops. Answer = index `2`. This is correct.

---

## Why the two updates are different

|Case|What we know|Update|Why it is safe|
|---|---|---|---|
|Condition true|`mid` could be the answer|`high = mid`|`mid` is always smaller than `high` when `low < high` (because mid rounds down), so `high` always gets smaller|
|Condition false|`mid` is **not** the answer|`low = mid + 1`|We skip `mid` itself, so `low` always gets bigger|

Each step makes the range smaller by at least 1, so the loop must end.

---

## If you really want `low = mid`

Then `mid` must round **up**, and the other side must skip `mid`:

```cpp
// Mirror version: search for the LAST index where the condition is true
while (low < high) {
    int mid = low + (high - low + 1) / 2;   // rounds UP

    if (isValid(mid)) {
        low = mid;                          // mid may be the answer, keep it
    } else {
        high = mid - 1;                     // mid is not the answer, skip it
    }
}
```

Check with `low = 1`, `high = 2`: `mid = 1 + (2 - 1 + 1) / 2 = 2`. So `mid` is not equal to `low`, and the range becomes smaller.

---

## Quick checklist

- [ ] Loop is `while (low < high)` and `high = mid`? Then use `low = mid + 1`.
- [ ] Update is `low = mid`? Then use `mid = low + (high - low + 1) / 2` and `high = mid - 1`.
- [ ] Test the case `high = low + 1` by hand before submitting.

## Related notes

- [[Search Insert Position]]
- [[1.2. Data Structure and Algorithm/Module 1- Linear DSA/Binary Search/BS on 1D array/Lower Bound/Lower Bound]]
- [[6. Find Minimum in Rotated Sorted Array]]