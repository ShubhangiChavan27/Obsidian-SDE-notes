## Problem

LeetCode 283 — move all `0`s in an array to the end while keeping the relative order of non-zero elements, in place.

## Attempt 1 — Incomplete fill

```cpp
void moveZeroes(vector<int>& nums) {
    int n = nums.size();
    int k = 0;

    for (int i = 0; i < n; i++) {
        if (nums[i] != 0) {
            nums[k] = nums[i];
            k++;
        }
    }
}
```

**Bug:** only copies non-zero values to the front. Never clears the leftover values in positions `k` to `n-1`.

`[0,1,0,3,12]` → `[1,3,12,3,12]` instead of `[1,3,12,0,0]`.

**Fix:** add a second loop to zero out the tail.

```cpp
for (int i = k; i < n; i++) {
    nums[i] = 0;
}
```

## Attempt 2 — Same-index overwrite

```cpp
void moveZeroes(vector<int>& nums) {
    int n = nums.size();
    int k = 0;

    for (int i = 0; i < n; i++) {
        if (nums[i] != 0) {
            nums[k] = nums[i];
            nums[i] = 0;
            k++;
        }
    }
}
```

**Bug:** when ==`k == i`== (no zero encountered yet), `nums[k] = nums[i]` and `nums[i] = 0` act on the **same memory location**. The ==zero-out immediately overwrites the value just "saved."==

Example, `[1,2,0,0,3]`:

- `i=0, k=0`: same index → value `1` gets wiped to `0`
- `i=1, k=1`: same index → value `2` gets wiped to `0`
- Result: `[0,0,3,0,0]` instead of `[1,2,3,0,0]`

Worked on `[0,1,0,3,12]` only by coincidence — the first element was already `0`, so `k` never equaled `i` at the moment a non-zero value was found.

### Fix A — guard against same index

```cpp
if (k != i) {
    nums[k] = nums[i];
    nums[i] = 0;
}
k++;
```

### Fix B — use swap (preferred)

```cpp
void moveZeroes(vector<int>& nums) {
    int n = nums.size();
    int k = 0;

    for (int i = 0; i < n; i++) {
        if (nums[i] != 0) {
            swap(nums[k], nums[i]);
            k++;
        }
    }
}
```

`swap` is naturally safe even when `k == i`, since it doesn't rely on separate read/write steps on the same location.

## Key takeaway

> [!warning] Two-pointer array in-place tricks When writing `nums[k] = nums[i]` followed by `nums[i] = 0` (or any second write), always check whether `k` and `i` can be the same index. If they can, the second write may overwrite/replace/clobber the first. `std::swap` avoids this class of bug entirely.