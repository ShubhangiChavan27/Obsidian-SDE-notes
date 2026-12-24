[[1. Kth Largest Element in an Array (Quick Select)]]
## 1. Core Difference

| Feature                 | 2-Pointer Partition                         | 3-Way Partition                                      |
| ----------------------- | ------------------------------------------- | ---------------------------------------------------- |
| Main idea               | Place one pivot in its correct position     | Divide array into 3 regions                          |
| Pointers                | `i`, `j`                                    | `lt`, `i`, `gt`                                      |
| Pivot                   | Usually `nums[low]`                         | Random pivot value                                   |
| Pivot placement         | Pivot is swapped into final position        | Pivot value does not need a final single position    |
| Regions after partition | Left of pivot, pivot, right of pivot        | Smaller, equal, greater                              |
| Duplicates              | May be processed across multiple iterations | All equal elements grouped together                  |
| Main advantage          | Simple partition logic                      | Efficient when many duplicates exist                 |
| Partition return        | Returns `pivotIndex`                        | No single pivot index; uses `lt` and `gt` boundaries |

## 2. Pointer Responsibilities

### 2-Pointer Partition

|Pointer|Responsibility|
|---|---|
|`i`|Moves from left to right, finds element greater than pivot|
|`j`|Moves from right to left, finds element less than or equal to pivot|

**Remember: Opposite directions.**

### 3-Way Partition

|Pointer|Responsibility|
|---|---|
|`lt`|Boundary of smaller elements|
|`i`|Current element to inspect|
|`gt`|Boundary of greater elements|

**Remember: L-I-G = Less, Inspect, Greater.**

## 3. Partition Logic Comparison

### A. 2-Pointer Partition

```
int pivot = nums[low];
int i = low;
int j = high;

while (i < j) {
    while (i <= high && nums[i] <= pivot)
        i++;

    while (j >= low && nums[j] > pivot)
        j--;

    if (i < j)
        swap(nums[i], nums[j]);
}

swap(nums[low], nums[j]);
return j;
```

Memory sequence: **L-R-S-P**

1. L: Move `i` right while element `<= pivot`.
2. R: Move `j` left while element `> pivot`.
3. S: Swap misplaced elements if `i < j`.
4. P: Place pivot at `j`, return `j`.

After partition:

- Left side: elements `<= pivot`
- Pivot: at `j`
- Right side: elements `> pivot`

### B. 3-Way Partition

```
int lt = low;
int i = low;
int gt = high;

while (i <= gt) {
    if (nums[i] < pivot) {
        swap(nums[lt], nums[i]);
        lt++;
        i++;
    }
    else if (nums[i] > pivot) {
        swap(nums[i], nums[gt]);
        gt--;
    }
    else {
        i++;
    }
}
```

Memory sequence: **S-G-E**

1. S: Smaller → Swap, increment `lt` and `i`.
2. G: Greater → Swap, decrement `gt` only.
3. E: Equal → Increment `i` only.

After partition:

- `[low ... lt-1]` → Smaller
    
- `[lt ... gt]` → Equal
    
- `[gt+1 ... high]` → Greater
    

**Important:** For greater elements, do not increment `i`, because the swapped-in element has not been inspected.

Now consider:
```
nums = [5, 7, 3, 8]
pivot = 5

lt = 1;  i  = 1; gt = 3;
```
Current element is `7`, which is greater than pivot.
Execute:
```
swap(nums[i], nums[gt]);
gt--;
```
Array becomes:
```
[5, 8, 3, 7]
```
Now `i` is still pointing to `8`. But have we checked `8`?
**No!** It just arrived from the right side.

It could be:
- Smaller than pivot
- Equal to pivot
- Greater than pivot
We must inspect it before moving `i`.

That's why we only decrement `gt`.

|Situation|What happens at `i`?|Increment `i`?|
|---|---|---|
|Smaller|Known smaller element is placed correctly|Yes|
|Equal|Already belongs in equal region|Yes|
|Greater|Unknown element arrives from `gt`|No|

## 4. Random Pivot Selection

Both can use randomized pivot selection, but their implementation differs.

|2-Pointer version|3-Way version|
|---|---|
|`randomInd = low + rand() % (high-low+1)`|`pivot = nums[low + rand() % (high-low+1)]`|
|`swap(nums[low], nums[randomInd])`|No swap required|
|`pivot = nums[low]`|Pivot is stored as a value|

Why? The 2-pointer partition expects the pivot at `nums[low]`. The 3-way partition only needs the pivot value for comparisons.

## 5. Quickselect Decision Logic

### 2-Pointer

```
if (pivotIndex == target)
    return nums[pivotIndex];
else if (pivotIndex < target)
    low = pivotIndex + 1;
else
    high = pivotIndex - 1;
```

### 3-Way

```
if (target < lt)
    high = lt - 1;
else if (target > gt)
    low = gt + 1;
else
    return pivot;
```
==🟡These lines choose which part of the array to search next, based on the target index `n - k`:==

- If `target < lt`, the target lies in the region of values **less than the pivot**, so set `high = lt - 1` to search that region.
- If `target > gt`, it lies in the region of values **greater than the pivot**, so set `low = gt + 1` to search that region.
- If `target` is between `lt` and `gt`, it lies in the pivot-equal region, so the answer is the pivot.

==🟡This works because the partition leaves indices before `lt` below the pivot, `lt..gt` equal to it, and indices after `gt` above it.==

|Target location|2-Pointer|3-Way|
|---|---|---|
|Target is left|`high = pivotIndex - 1`|`high = lt - 1`|
|Target is right|`low = pivotIndex + 1`|`low = gt + 1`|
|Target found|`pivotIndex == target`|`lt <= target <= gt`|

## 6. Common Points

Both approaches:

- Can be used in Quickselect.
- Can select a random pivot.
- ==🟢Avoid sorting the entire array.==
- Use `target = n - k` for kth largest in ascending-order indexing.
- Repeatedly discard the region that cannot contain the target.
- Have average O(n) time complexity with randomized pivots.

## 7. Final Memory Trick

|2-Pointer|3-Way|
|---|---|
|Two pointers|Three pointers|
|Opposite directions|One current pointer, two boundaries|
|One pivot gets final position|Equal elements form a region|
|L-R-S-P|S-G-E|
|Returns pivot index|Uses `lt` and `gt`|

**One-line recall:**

- 2-pointer = Find misplaced elements from both ends, swap, place pivot.
    
- 3-way = Inspect every element and put it into smaller, equal or greater region.