> [!NOTE]
> "If `std::sort` guarantees O(n log n) worst-case time complexity, is it as stable as Merge Sort?"

No. **Time complexity and stability are two different properties.**

Even though `std::sort` and Merge Sort both guarantee O(n log n) worst-case time, they differ in stability.

### **1. What is stability?**

A sorting algorithm is **stable** if elements with equal keys retain their original relative order after sorting.

Example:

Original array:
```
(5, A), (3, B), (5, C), (2, D)
```
After sorting by the first value:

==🟡**Stable sort:**==
```
(2, D), (3, B), (5, A), (5, C)
```
==🟡**Unstable sort (possible):**==
```
(2, D), (3, B), (5, C), (5, A)
```
Notice that A and C had equal keys, but their relative order changed.

### **2. C++ sorting comparison**

|Algorithm|Worst-case TC|Stable?|
|---|---|---|
|`std::sort`|O(n log n)|No|
|Merge Sort|O(n log n)|Yes, if implemented stably|
|`std::stable_sort`|O(n log n)*|Yes|
|Heap Sort|O(n log n)|No|
|Insertion Sort|O(n²)|Yes|
|Selection Sort|O(n²)|No (standard implementation)|

*For std::stable_sort, O(n log n) when sufficient extra memory is available; otherwise its complexity can be O(n log² n).

### **3. What should you remember?**

- `std::sort()` → Fast general-purpose sorting, not stable.
- `std::stable_sort()` → Stable sorting.
- Merge Sort → Can be stable, depending on implementation.

**Interview takeaway:** O(n log n) does not mean stable. ==🟡Stability depends on how equal elements are handled during sorting.==

### **4. What sorting algorithm does** `std::sort` **use?**

C++ typically implements `std::sort` using ==🟢**Introsort**== (a hybrid of three algorithms):

- Quick sort – for fast average performance.
- Heap sort – to guarantee O(n log n) worst-case time.
- Insertion sort – for small partitions.

| Algorithm   | Time complexity                 |
| ----------- | ------------------------------- |
| Quick sort  | O(n log n) average, O(n²) worst |
| Heap sort   | O(n log n) worst                |
| Merge sort  | O(n log n) worst                |
| `std::sort` | O(n log n) worst                |
### **5. Then why explicitly use Merge Sort?**

Because sometimes you need properties that `std::sort` doesn't provide.

|Requirement|Preferred sort|
|---|---|
|General-purpose sorting|`std::sort`|
|Guaranteed O(n log n)|`std::sort` or Merge sort|
|Stable sorting|`std::stable_sort`|
|Count inversions|Merge sort|
|Count smaller elements after self|Merge sort|
|Count reverse pairs|Merge sort|
|Small bounded integer range|Counting sort|

**Important distinction:**

- `std::sort` guarantees O(n log n) worst-case time.
- Merge sort is useful when you need to perform additional calculations during merging, such as inversion counting.

**Memory trick:**

- Just need sorting → `std::sort`.
- Need counting while merging → Merge Sort.
- Small value range → Counting Sort.