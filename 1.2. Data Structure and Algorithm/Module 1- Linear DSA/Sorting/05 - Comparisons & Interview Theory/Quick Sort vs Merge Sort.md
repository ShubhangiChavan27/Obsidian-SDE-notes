tags: [dsa, sorting, quick-sort, merge-sort, interview] difficulty: medium

## Problem Statement

Compare Quick Sort and Merge Sort. Explain time complexity, space complexity, stability, and when to use each one. Be ready to answer interview questions on this topic.

---
### Logic (One Line Each)

- **Quick Sort:** Do the hard work first (partition around a pivot), then sort the two parts. The pivot goes to its final place.
- **Merge Sort:** Split the array into two halves first, sort each half, then do the hard work last (merge the two sorted halves).

```
Quick Sort  : partition  ->  recurse left, recurse right
Merge Sort  : recurse left, recurse right  ->  merge
```

---
### A Correction About Space Complexity

Some sources say "Quick Sort needs no extra storage, so space is O(N)". This is confusing and not accurate.

- Quick Sort is **in-place**. It ==🟡does not need a second array of size N. It only swaps elements inside the original array.==
- But recursion uses the **call stack**:
    - Average case: **O(log N)**
    - Worst case: **O(N)** (very unbalanced partitions)
- The input array itself takes O(N), but this is normally not counted. Extra (auxiliary) space is what we count.
- So the correct answer is: **extra space is O(log N) on average and O(N) in the worst case**, not "O(N) always".

Merge Sort on arrays needs an **auxiliary array of size N** (temp) for merging, plus O(log N) stack. So the extra space is **O(N)**.

---

## Main Comparison Table

| Factor                                         | Quick Sort                                    | Merge Sort                                     |
| ---------------------------------------------- | --------------------------------------------- | ---------------------------------------------- |
| Best time                                      | O(N log N)                                    | O(N log N)                                     |
| Average time                                   | O(N log N)                                    | O(N log N)                                     |
| Worst time                                     | O(N^2)                                        | O(N log N)                                     |
| Extra space (arrays)                           | O(log N) average, O(N) worst (stack only)     | O(N) (auxiliary array)                         |
| In-place                                       | Yes                                           | No (for arrays)                                |
| ==🟡Stable==                                   | No (by default)                               | Yes                                            |
| Speed in practice                              | Usually faster (good cache use, fewer writes) | Slightly slower on arrays (copying to buffers) |
| Works well on linked lists                     | Not natural (needs random access)             | Very good (only pointer changes)               |
| Works for external sorting (huge data on disk) | Not suitable                                  | Suitable                                       |
| Partition or merge                             | Partition is the main work                    | Merge is the main work                         |
| Split of the array                             | Uneven (depends on pivot)                     | Always equal halves                            |

---
## How to Approach the Choice

Ask these questions in order:

1. Is **stability** needed (keep the order of equal keys)? If yes, use Merge Sort.
2. Is a **guaranteed O(N log N)** time needed? If yes, use Merge Sort.
3. Is the data a **linked list** or **too big for memory**? Use Merge Sort.
4. Is it an **in-memory array** and speed and low memory matter most? Use Quick Sort (with a random pivot or median of three).

---
## Why Quick Sort Is Often Faster in Practice

- It works **in-place**, so it touches less memory and writes less data.
- It reads the array in order, so it uses the **CPU cache** well.
- Its inner loop is short and simple.
- Both have O(N log N), but Quick Sort has a smaller constant factor.

---
## Why Quick Sort Is Not Stable

Swapping elements that are far apart can jump an element over an equal element.

Example: `[3a, 3b, 1]` with pivot = 1. Partition swaps `3a` with `1`, giving `[1, 3b, 3a]`. Now `3b` comes before `3a`, so the original order of equal elements is lost.

---
## How to Avoid Quick Sort's Worst Case

| Problem                                                   | Fix                                                                                                             |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Sorted or reverse sorted input with last element as pivot | Choose a **random pivot**                                                                                       |
| Bad pivot in general                                      | Use **median of three** (first, middle, last)                                                                   |
| Many duplicate elements                                   | Use **3-way partition** (less than, equal to, greater than)                                                     |
| Deep recursion (stack overflow)                           | Recurse on the **smaller part first**, and loop on the larger part. Stack stays O(log N) even in the worst case |
| Still worried about the worst case                        | Use **Introsort**: switch to Heap Sort when recursion goes too deep                                             |

---
## Interview Questions and Answers

**Q1. What is the time complexity of Quick Sort in best, average, and worst case?** Best and average: O(N log N). Worst: O(N^2), when the pivot is always the smallest or largest element.

**Q2. When does the worst case happen?** When the array is already sorted (or reverse sorted) and the pivot is the first or last element. Each partition removes only one element, so we get N levels of recursion with O(N) work each.

**Q3. Is Quick Sort in-place? What is its space complexity?** Yes, it is in-place (no second array). The extra space is the recursion stack: O(log N) on average and O(N) in the worst case.

**Q4. Why is Quick Sort usually faster than Merge Sort if both are O(N log N)?** Better cache use, fewer memory writes, and no copying to a temporary array. The constant factor is smaller.

**Q5. Is Quick Sort stable? Can it be made stable?** No, not by default. It can be made stable by using extra space (for example, partition into new lists), but then it loses its in-place advantage.

**Q6. Why is Merge Sort preferred for linked lists?** Merging needs only pointer changes, so no auxiliary array is needed. Finding the middle is done with slow and fast pointers. ==🟡Quick Sort needs random access, which linked lists do not have.==

**Q7. Which sort is used for external sorting (data bigger than memory)?** Merge Sort. We sort chunks that fit in memory, write them to disk, and then merge the sorted chunks.

**Q8. How would you reduce Quick Sort's worst-case stack depth to O(log N)?** After partitioning, recurse on the smaller part and use a loop for the larger part. The smaller part is at most half the size, so the depth is at most log N.

**Q9. How does Quick Sort handle many duplicates?** With the normal partition, many equal elements can give unbalanced splits. A 3-way partition (Dutch National Flag idea) groups all equal elements in the middle and does not recurse on them.

**Q10. Which sorting algorithm do real libraries use?** Most libraries use hybrids. As far as I know: C++ `std::sort` uses ==🟡Introsort (Quick Sort + Heap Sort + Insertion Sort),== and Python and Java (for objects) use Timsort (Merge Sort + Insertion Sort), which is stable. Check the language documentation to confirm for your version.

**Q11. You must sort employees by department, then keep the earlier salary order inside each department. Which sort?** A stable sort, so Merge Sort (or any stable sort). Quick Sort could break the earlier order.

**Q12. Find the Kth largest element without fully sorting. Which idea?** Quick Select. It uses the same partition step but recurses into only one side. Average time is O(N).

**Q13. Can Merge Sort be done in-place?** It is possible but complex and usually not worth it. The standard array version uses O(N) extra space.

**Q14. Count the number of inversions in an array. Which sort helps?** Merge Sort. While merging, if an element from the right half is taken before the remaining left elements, those left elements are all inversions with it.

---
## Memorisation

**Short rhyme-free memory lines**

- Quick Sort = **Q**uick + **in-place** + **unstable** + worst O(N^2).
- Merge Sort = **M**ore memory + **stable** + always O(N log N).

**Two-second decision**

```
Need stable or guaranteed time or linked list or huge data  ->  Merge Sort
Need fast and low memory for an array in memory             ->  Quick Sort
```

**Common mistakes to avoid**

- Saying Quick Sort space is O(1). The recursive stack is still used.
- Saying Quick Sort space is O(N) always. It is O(log N) on average.
- Saying Merge Sort has worst case O(N^2). It is always O(N log N).
- Forgetting that Quick Sort's speed advantage is about the constant factor, not the Big-O.