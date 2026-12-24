| **Feature / Aspect**     | **Standard Binary Search**                               | **Rotated Array Binary Search (Find Min)**                |
| ------------------------ | -------------------------------------------------------- | --------------------------------------------------------- |
| **Primary Goal**         | Find if a specific `target` value exists.                | Find the single pivot point (the overall minimum).        |
| **Array Property**       | Entire array is sorted (`[1, 2, 3, 4, 5]`).              | Array was sorted, then shifted (`[4, 5, 1, 2, 3]`).       |
| **Loop Condition**       | `low <= high`                                            | `low < high`                                              |
| **Why Loop Ends**        | `low > high` (Target not found) or `arr[mid] == target`. | `low == high` (Search window converged to 1 element).     |
| **Comparison Reference** | `arr[mid]` vs `target`                                   | `arr[mid]` vs `arr[high]`                                 |
| **Right Side Shrink**    | `high = mid - 1`                                         | ==`high = mid`== (Preserves `mid` as a candidate minimum) |
| **Left Side Shrink**     | `low = mid + 1`                                          | `low = mid + 1`                                           |
| **Return Value**         | `mid` (index) or `-1` if not found.                      | `arr[low]` (or `low` index).                              |

> 1. **Why `low < high` vs. `low <= high`?**

It all depends on **what you are looking for**: 

Pattern A: Looking for a ==_Specific Target Value_ (`low <= high`)==

- **Goal:** You want to find if a specific element (e.g., `target = 5`) exists.
- **Search space:** `[low, high]` is **inclusive**. `mid` could be the target.
- Why `<=`: When `low == high`, there is still **one element left** to check. If that element equals the target, you return it. If not, `low` crosses `high` and the loop terminates (returning -1).

Pattern B: Looking for a _==Boundary or Pivot_ (`low < high`)==

- **Goal:** You are shrinking the search space to pinpoint a transition (like the minimum element in a rotated array).
- **Search space:** You are narrowing down the range until **only 1 element remains**.
- Why `<`: When `low == high`, your search window has narrowed down to **a single index**. That remaining index _is_ your answer! If you used `low <= high`, `mid` would equal `low` and `high`, resulting in an **infinite loop** because `high = mid` wouldn't change anything.

> **2. Why `arr[mid] > arr[high]` and not `arr[mid] > arr[low]`?**

In a rotated sorted array (e.g., `[4, 5, 6, 7, 0, 1, 2]`), comparing with `arr[high]` gives you a **100% reliable rule**:

- **Compare `arr[mid]` to `arr[high]`:**

    - **If `arr[mid] > arr[high]`:** The right side is broken/unsorted, so the minimum **must** be on the right side. $\rightarrow$ `low = mid + 1`
        
    - **If `arr[mid] <= arr[high]`:** The right side is sorted, so the minimum is at `mid` or on the left side. $\rightarrow$ `high = mid`

> **Why not `arr[low]`?**
> 
> If an array is NOT rotated (e.g., `[1, 2, 3, 4, 5]`), `arr[mid] > arr[low]` ($3 > 1$) is true, but the minimum is on the left, not the right! `arr[low]` creates ambiguity, whereas `arr[high]` is always consistent.

### The Two Golden Rules to Remember

1. **When using `high = mid - 1` vs `high = mid`:** If `mid` could be the actual answer, you **must keep it** using `high = mid`. If `mid` is definitely _not_ the answer, you drop it using `low = mid + 1` or `high = mid - 1`.
    
2. **When using `low <= high` vs `low < high`:** If you use `high = mid`, you **must use `low < high`**. If you used `low <= high` with `high = mid`, when `low == high`, `mid` becomes equal to `high`, setting `high = mid` again and causing an infinite loop.