## **When is Sorting + Two Pointers better?**

There are situations where sorting is preferable.

|Problem scenario|Preferred approach|
|---|---|
|Standard Two Sum|HashMap|
|3Sum|Sorting + Two Pointers|
|4Sum|Sorting + Two Pointers|
|Find pairs with a given difference|Depends on constraints|
|Find closest pair to target|Sorting + Two Pointers|
|Count pairs with a given sum|Depends on constraints|
|Input is already sorted|Two Pointers|
|Need to avoid extra hash-map memory|Sorting + Two Pointers|

For example, in **3Sum**, sorting makes it easier to:

- Fix one element.
    
- Apply two pointers to the remaining elements.
    
- Skip duplicate values.
    
- Avoid duplicate triplets.
    

## **4. One important distinction: Time vs Space**

Suppose:

- HashMap: O(N) average time, O(N) extra space.
    
- Sorting: O(N log N) time, potentially O(1) auxiliary space with an in-place sorting algorithm (though actual library sorting may use some stack space).
    

If memory is constrained, sorting might be preferable.

## **My recommendation for your DSA preparation**

Remember this decision-making rule:

**When should I use HashMap?**

- Need fast lookup.
    
- Need original indices.
    
- Need frequency counting.
    
- Need complement searching.
    

**When should I use Sorting + Two Pointers?**

- Need to find triplets or quadruplets.
    
- Need closest pair or minimum difference.
    
- Input is already sorted.
    
- Want to reduce auxiliary space.
    
- Need to skip duplicates systematically.