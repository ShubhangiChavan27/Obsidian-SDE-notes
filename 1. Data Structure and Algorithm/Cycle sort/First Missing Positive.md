### Problem

Given an unsorted integer array `nums`, return the smallest positive integer not present in it. Constraint: O(n) time, O(1) auxiliary space.

Approach used: **cyclic sort / index placement** — place each value `v` (where `1 <= v <= n`) at index `v-1`. Then scan for the first index `j` where `nums[j] != j+1`.

---

## Bug 1 — Wrong `while` loop condition

```cpp
while(n>0){   // wrong: n never changes, so this loops forever or never runs
```

**Fix:** loop while the pointer is still inside the array.

```cpp
while(index < n){
```

---

## Bug 2 — Missing `index++` when swap doesn't happen

If `nums[index]` is in valid range but already equals `nums[correctIndex]` (already placed, or a duplicate), nothing happens and `index` never advances → infinite loop.

**Fix:** advance `index` whenever no swap occurs.

```cpp
if(nums[index]>0 && nums[index]<=n && nums[index]!=nums[correctIndex]){
    swap(nums[index],nums[correctIndex]);
}
else{
    index++;
}
```

---

## Bug 3 — Wrong comparison in the final scan

```cpp
if(nums[j]!=j){        // wrong
```

After placing value `v` at index `v-1`, a correctly-placed array satisfies `nums[j] == j+1`, not `nums[j] == j`.

**Fix:**

```cpp
if(nums[j]!=j+1){
    return j+1;
}
```

Note: ==`n+1` at the end isn't an array index== — it's the plain answer returned when `nums[0..n-1]` already equals `1..n` in order, meaning every number up to `n` is present, so the ==smallest missing one is the next integer, `n+1`==.

---

## Bug 4 — Signed integer overflow (UBSan runtime error)

```
runtime error: signed integer overflow: -2147483648 - 1 cannot be represented in type 'int'
```

**Cause:** `correctIndex` was computed _before_ checking whether `nums[index]` is in valid range:

```cpp
int correctIndex = nums[index] - 1;   // computed unconditionally
if (nums[index] > 0 && nums[index] <= n ...)
```

If `nums[index] == INT_MIN`, then `nums[index] - 1` overflows `int` → undefined behavior.

**Fix:** only compute `correctIndex` after confirming `nums[index]` is between `1` and `n`.

```cpp
if (nums[index] > 0 && nums[index] <= n) {
    int correctIndex = nums[index] - 1;   // safe now: guaranteed 0..n-1
    if (nums[index] != nums[correctIndex]) {
        swap(nums[index], nums[correctIndex]);
    } else {
        index++;
    }
} else {
    index++;
}
```

---

## Final Corrected Solution

```cpp
class Solution {
public:
    int firstMissingPositive(vector<int>& nums) {
        int n = nums.size();
        int index = 0;

        while (index < n) {
            if (nums[index] > 0 && nums[index] <= n) {
                int correctIndex = nums[index] - 1;
                if (nums[index] != nums[correctIndex]) {
                    swap(nums[index], nums[correctIndex]);
                } else {
                    index++;
                }
            } else {
                index++;
            }
        }

        for (int j = 0; j < n; j++) {
            if (nums[j] != j + 1) {
                return j + 1;
            }
        }
        return n + 1;
    }
};
```

---

## Key Takeaways

- **Loop conditions must involve a variable that actually changes inside the loop** — `n` never changed, `index` does.
- **Every branch of a swap-based rearrangement loop needs to guarantee progress** (either a swap that fixes a position, or an index increment).
- **Compute derived values (like `correctIndex`) only after validating their inputs** — this avoids both out-of-bounds access and undefined behavior like overflow.
- **O(n) time despite the nested check:** each swap places at least one number into its correct final spot, and a number is swapped into place at most once, so total swaps are bounded by `n`.