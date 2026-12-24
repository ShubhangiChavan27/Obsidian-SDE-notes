 ==Binary search moves over positions in the array, so `low` and `high` must be `int` indexes==: `low = 0`, `high = n - 1`. not character [[Next Greatest Letter (Upper Bound)]]

For UB and LB default answer is size of array (default answer, used when no valid index is found).

Rule to remember: when a ==special case== gives the final answer, write ==`return` on the same lin==e. Do not store the answer and continue. [[4. Find Peak Element]]  [[5. Single Element -Index Parity]]
```
        //Edge cases
    
        if(n==1) return 0;                 // Not peak = 0
        if(nums[0]>nums[1]) return 0;       // Not peak = 0
        if(nums[n-1]>nums[n-2]) return  n-1;

```

In binary search on answer,  mid is the answer and not index
```
         // Lowest possible capacity
        int low = *max_element(arr.begin(),arr.end()) ;
        // Highest possible capacity
        int high = accumulate(arr.begin(),arr.end(),0) ;
```
        