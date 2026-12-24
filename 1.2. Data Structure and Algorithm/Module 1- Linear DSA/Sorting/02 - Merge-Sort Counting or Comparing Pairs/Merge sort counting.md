**Revision memory trick:**

- Inversion Count → Count smaller right elements globally.
    
- Smaller After Self → Count smaller right elements for each left element.
    
- Reverse Pairs → Count right elements satisfying the stricter `left > 2 * right` condition.
    

**The merge-sort technique is reusable; only the counting condition and where you store the count change.**

|Concept|Count Smaller|Inversion Count|
|---|---|---|
|What is counted?|Per original index|Total pairs|
|When updating?|When picking from left|When picking from right|
|Formula|`right - (mid+1)`|`mid - left + 1`|
|Result|Count array|Single integer|

### **Remember this distinction**

Count Smaller :  Pick left → update that element's count using previously picked right elements.

Inversion Count : Pick right → count all remaining left elements that form inversions with it.
