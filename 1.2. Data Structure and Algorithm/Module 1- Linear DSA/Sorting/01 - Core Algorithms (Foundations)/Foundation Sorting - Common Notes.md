## 1. What is sorting?

Rearranging elements into a defined order (usually ascending). These 7 algorithms are the base. Most interview sorting questions are a variation of one of them.

## 2. Stable vs Unstable Sorting

A **stable sorting algorithm** keeps the ==🟡relative order of equal elements the same as in the original input.==

Formally, if `A[i] == A[j]` and `i < j` before sorting, then the element from `i` still appears before the element from `j` after sorting.

**Example (sort by marks):**

```
Before: (Alice, 72), (Emma, 72), (David, 45)
Stable:   (David, 45), (Alice, 72), (Emma, 72)   ← Alice before Emma
Unstable: (David, 45), (Emma, 72), (Alice, 72)   ← order may flip
```

**Why stability matters:**

- When sorting records (name + marks), ties should keep their original order.
- Multi-key sorting: sort by name first, then stably by marks, so ties on marks stay alphabetical.
- Radix sort needs a stable sort (usually counting sort) as its inner step.

**Why Selection Sort is unstable (quick proof):**

```
[4a, 4b, 2]  → swap 4a with the minimum (2) → [2, 4b, 4a]
```

`4a` jumped over `4b`, so the order changed.

|Category|Algorithms|
|---|---|
|**Stable**|Bubble Sort, Insertion Sort, Merge Sort, Counting Sort (when filled right to left), Radix Sort, Timsort, Bucket Sort (if the per-bucket sort is stable)|
|**Unstable**|Selection Sort, Quick Sort, Heap Sort|

> ==🟡Unstable algorithms can be made stable by storing the original index alongside each value and using it as a tie-breaker== (O(n) extra space), or by shifting elements instead of swapping.

## 3. One-Line Idea for Each Algorithm

|#|Algorithm|Core idea (remember this)|
|---|---|---|
|1|**Selection Sort**|Find the minimum of the unsorted part, swap it to the front.|
|2|**Bubble Sort**|Repeatedly swap adjacent out-of-order pairs, so the largest "bubbles" to the end each pass.|
|3|**Insertion Sort**|Take the next element and insert it into its correct place in the sorted left part (like sorting playing cards).|
|4|**Merge Sort**|Divide into halves, sort each, then merge two sorted halves.|
|5|**Quick Sort**|Pick a pivot, partition (smaller left, larger right), then recurse on both sides.|
|6|**Counting Sort**|Count the frequency of each value, prefix-sum to get positions, place elements from the back.|
|7|**Bucket Sort**|Scatter values into range-buckets, sort each small bucket, gather in order.|

**Memory tricks:**

- Selection: _"Select the min, swap to front."_
- Bubble: _"Largest sinks to the end."_
- Insertion: _"Shift bigger ones right, drop the key in the gap."_
- Merge: _"Split, sort, merge."_
- Quick: _"Partition around the pivot."_
- Counting: _"Count, Cumulate, Place from the back."_
- Bucket: _"Scatter, Sort small, Gather."_

## 4. Master Comparison Table

|Algorithm|Best|Average|Worst|Space|Stable?|In-place?|
|---|---|---|---|---|---|---|
|Selection|O(n²)|O(n²)|O(n²)|O(1)|No|Yes|
|Bubble|O(n)*|O(n²)|O(n²)|O(1)|Yes|Yes|
|Insertion|O(n)|O(n²)|O(n²)|O(1)|Yes|Yes|
|Merge|O(n log n)|O(n log n)|O(n log n)|O(n)|Yes|No|
|Quick|O(n log n)|O(n log n)|O(n²)|O(log n) stack|No|Yes|
|Counting|O(n + k)|O(n + k)|O(n + k)|O(n + k)|Yes|No|
|Bucket|O(n + k)|O(n + k)|O(n²)|O(n + k)|Yes**|No|

* Bubble sort is O(n) only with the "no swaps in this pass, so stop" optimisation.  
** Bucket sort is stable only if the per-bucket sort is stable.  
`k` = range of values (Counting) or number of buckets (Bucket).

## 5. Two Big Families

| |Comparison-based|Non-comparison|
|---|---|---|
|Algorithms|Selection, Bubble, Insertion, Merge, Quick|Counting, Bucket (and Radix)|
|How it sorts|Compares two elements at a time|Uses the value itself to compute the position|
|Speed limit|Cannot beat **O(n log n)** in the worst case|Can reach **O(n)**|
|Needs|Any comparable data|Known range or distribution|

## 6. When to Use Which

|Situation|Best choice|
|---|---|
|Small or nearly sorted array|**Insertion Sort** (O(n) on nearly sorted data)|
|Need guaranteed O(n log n) and stability|**Merge Sort**|
|General-purpose, fast in practice, memory-friendly|**Quick Sort**|
|Fewest swaps needed (expensive writes)|**Selection Sort** (at most n-1 swaps)|
|Small integer range (0..100, 0..9)|**Counting Sort**|
|Floats uniformly spread in a known range|**Bucket Sort**|
|Linked list sorting|**Merge Sort** (no random access needed)|
|Learning or teaching only|**Bubble Sort** (rarely used in practice)|

## 7. Key Observations Per Algorithm

- **Selection:** the swap is what breaks stability. Number of comparisons is always n(n-1)/2, even on sorted input.
- **Bubble:** after pass `i`, the last `i` elements are in their final place. Add a `swapped` flag to exit early.
- **Insertion:** the left part is **always sorted**. This is the _invariant_. It is the best of the O(n²) sorts in practice.
- **Merge:** stability depends on taking from the **left** half when values are equal (`<=`).
- **Quick:** a bad pivot (always smallest or largest) gives O(n²). Use a random or median pivot. Unstable because partition swaps jump over equal elements.
- **Counting:** the right-to-left placement loop is what makes it stable.
- **Bucket:** the bucket index formula is the whole trick. Every element in bucket `i` is smaller than every element in bucket `i+1`.

## 8. C++ STL Cheat Sheet

|Function|Behaviour|
|---|---|
|`sort(v.begin(), v.end())`|O(n log n), **not stable** (introsort: quick + heap + insertion)|
|`stable_sort(v.begin(), v.end())`|O(n log n), **stable** (merge-sort based)|
|`partial_sort(first, mid, last)`|Sorts only the smallest elements up to `mid`|
|`nth_element(first, nth, last)`|Puts the nth element in its sorted place, O(n) average (Quickselect)|
|`is_sorted(first, last)`|Checks if already sorted|

Custom order: `sort(v.begin(), v.end(), [](int a, int b){ return a > b; });` sorts descending.

## 9. Common Mistakes (All Sorting Problems)

| Mistake                                                               | How to avoid it                                             |
| --------------------------------------------------------------------- | ----------------------------------------------------------- |
| Using `sort` when stability is needed                                 | Use `stable_sort`, or sort by `(key, original index)`       |
| Comparator using `<=`                                                 | Use strict `<`. `<=` can crash `sort` (invalid comparator). |
| Off-by-one in the inner loops (`n-1-i`, `j >= 0`)                     | Dry-run with 2 or 3 elements                                |
| Forgetting the early exit in Bubble                                   | Add a `swapped` flag                                        |
| Merge Sort: using `<` instead of `<=` when picking from the left half | Breaks stability                                            |
| Quick Sort: pivot always at one end on sorted input                   | Use a random pivot                                          |
| Counting Sort: array size `max` instead of `max + 1`                  | Index goes up to max, so size must be `max + 1`             |
| Sorting only the key and losing the attached data                     | Move whole records, or sort indices                         |

## 10. Interview Questions on Sorting Basics

|Question|Short answer|
|---|---|
|Which sorts are stable?|Bubble, Insertion, Merge, Counting, Radix, Timsort.|
|Why is Quick Sort unstable?|Partitioning swaps elements that can jump over equal ones.|
|Quick Sort vs Merge Sort?|Quick: in-place and fast in practice, but O(n²) worst case. Merge: guaranteed O(n log n) and stable, but needs O(n) space.|
|Best sort for nearly sorted data?|Insertion Sort, O(n).|
|Can any comparison sort beat O(n log n)?|No. That's the lower bound. Counting and Bucket sort avoid comparisons.|
|What is an in-place algorithm?|One that uses O(1) (or very little) extra memory.|
|What does `std::sort` use internally?|Introsort (quick sort, switching to heap sort if recursion gets too deep, and insertion sort for small parts).|
|Which sort is used for linked lists?|Merge Sort.|
|Which sort makes the fewest writes?|Selection Sort.|
|How does Radix Sort work?|Sort digit by digit using a stable sort (counting sort) as the inner step.|

## 11. What Is the Interviewer Testing?

- Whether you know **trade-offs**: time vs space vs stability.
- Whether you can **choose** the right sort for the constraints (small range → counting, linked list → merge, nearly sorted → insertion).
- Whether you can implement the basics **without bugs** (loop bounds, invariants).
- Whether you understand that **sorting is a tool**: many problems become easy after sorting (two pointers, intervals, greedy).

## 12. Pattern Recognition & Related Problems

**Clues that sorting helps:**

- "Find pairs / triplets", "merge intervals", "closest", "minimum difference", "schedule" → sort first, then two pointers or greedy.
- Small value range → counting sort.
- "Maintain relative order" → stable sort.

**Related LeetCode problems:**

1. **912. Sort an Array**: implement any O(n log n) sort (Merge or Quick).
2. **75. Sort Colors**: counting sort or Dutch National Flag.
3. **148. Sort List**: merge sort on a linked list.
4. **147. Insertion Sort List**: insertion sort on a linked list.
5. **56. Merge Intervals**: sort, then merge.
6. **215. Kth Largest Element**: Quickselect idea.



