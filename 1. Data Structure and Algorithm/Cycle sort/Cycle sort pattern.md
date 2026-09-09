
Pattern: Rearranging / Cyclic Sort

**Core fact:** If an array's values are meant to fill a known, small range (like `1` to `n`, or `0` to `n-1`), each value has a "correct" index it belongs at. Swap values into their correct spots, then scan once — mismatches reveal the answer.

**The general template:**

```cpp
int index = 0;
while (index < n) {
    int correctIndex = /* formula based on nums[index] */;
    if (nums[index] != nums[correctIndex]) {
        swap(nums[index], nums[correctIndex]);
    } else {
        index++;
    }
}
// then scan the array once to read off the answer
```

**Why compare values, not just index vs. correctIndex:** When duplicate values are possible, checking `nums[index] != index` isn't enough — two copies of the same value could swap forever. Comparing the actual values (`nums[index] != nums[correctIndex]`) correctly recognizes when nothing more needs to happen at a position, even if it's not "truly" sorted.

### How each problem used this template

| Problem                                                  | Array size vs. value range                               | correctIndex formula | What a mismatch means                                                                         |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------- | --------------------------------------------------------------------------------------------- |
| [[missing-number-rearranging\|Missing Number]]           | size `n`, values `0` to `n`                              | `nums[index]`        | First mismatched index `i` is the missing number; if no mismatch found→ missing number is `n` |
| [[find-disappeared-numbers\|Find Disappeared Numbers]]   | size `n`, values `1` to `n`, duplicates allowed          | `nums[index] - 1`    | Every mismatched index `j` means `j + 1` is missing (can be more than one)                    |
| [[set-mismatch\|Set Mismatch]]                           | size `n`, values `1` to `n`, one duplicate + one missing | `nums[index] - 1`    | The single mismatch reveals both: `nums[j]` = duplicate, `j + 1` = missing                    |
| [[find-the-duplicate-number\|Find the Duplicate Number]] | size `n+1`, values `1` to `n`, one dup (exactly twice)   | `nums[index] - 1`    | The single mismatch's value `nums[i]` is the duplicate                                        |
| [[find-all-duplicates\|Find All Duplicates]]             | size `n`, values `1` to `n`, each value once or twice    | `nums[index] - 1`    | Every mismatched index's value `nums[i]` is a duplicate (can be more than one)                |

---

## Common Mistakes Across These Problems

1. **Comparing index instead of value during the swap check.** Once duplicates are possible, `nums[index] != index` (or `!= correctIndex`) is not reliable — it can loop forever. Always compare the actual values sitting at the two positions.
    
2. **Confusing "index" with "answer."** In [[find-all-duplicates|Find All Duplicates]], the bug was pushing `i` (the index) instead of `nums[i]` (the actual duplicate value). The index only tells you _where_ something went wrong — it's rarely the answer itself. Always ==double check: does the question want the value, or the position?==
    
3. **Overcomplicating the final scan with counters.** In [[set-mismatch|Set Mismatch]], the original attempt used a `count` variable to try to "detect" the duplicate, which broke because it kept triggering after the true duplicate was already found. When you know there's exactly one mismatch (or a small predictable number of them), a direct comparison (`nums[j] != j + 1`) is enough — no extra counting logic needed.
    
4. **Forgetting the boundary/range difference between problems.** The `correctIndex` formula changes depending on whether values start at `0` or `1`, and whether the array size equals, is one more than, or is one less than the value range. Always work out this relationship first before writing the loop.
    

---

## One-line takeaways, side by side

- **Power of Two / Hamming Weight:** `n & (n-1)` strips the rightmost `1` — use it once to test, or in a loop to count.
- **Missing Number:** Put every number in its own seat; the one seat number without its rightful owner is missing.
- **Find Disappeared Numbers:** Same seating, but duplicates mean several seats can end up empty.
- **Set Mismatch:** One seat gets a squatter and its rightful owner is displaced — the squatter is the duplicate, the empty seat number is the missing one.
- **Find the Duplicate Number:** One extra seat exists but no matching value — whoever ends up there is the duplicate.
- **Find All Duplicates:** Several squatters can appear — collect who's sitting there, not the seat numbers themselves.