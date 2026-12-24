The confusion comes from mixing up **where the outer loop starts** and **which side of the array becomes sorted first**.

Let's make this very simple. Remember these three rules:

- **Selection Sort:** Minimum comes to the beginning → sorted portion grows from LEFT.
- **Insertion Sort:** Take an element and insert it into the sorted left portion → sorted portion grows from LEFT.
- **Bubble Sort:** Maximum moves to the end → sorted portion grows from RIGHT.
## **1. The most important comparison**

**Selection Sort — LEFT to RIGHT**
Find minimum in unsorted portion and swap it with arr[i].

**Insertion Sort — LEFT to RIGHT**
Pick arr[i] and insert it into its correct position on the left.

**Bubble Sort — RIGHT to LEFT**
Compare adjacent elements; largest bubbles to the right.

## **2. Why do i and j start differently?**

This is the key to memorising your code.

|Algorithm|Outer loop `i`|Inner loop `j`|
|---|---|---|
|Selection|`0`|`i + 1`|
|Insertion|`1`|`i - 1`|
|Bubble|`0`|`0`|

Let's understand WHY.

### **A. Selection Sort**

```
for(int i=0; i<n-1; i++){
    int minIndex=i;
    for(int j=i+1; j<n; j++){
        if(arr[j]<arr[minIndex])
            minIndex=j;
    }
    swap(arr[i],arr[minIndex]);
}
```

- `i = 0`: First position needs the smallest element.
- `j = i + 1`: Search the elements to the RIGHT of i.
- `minIndex = i`: Assume current position has minimum.
- Swap minimum into position i.
==🟡**Memory trick:** Selection = Select minimum from RIGHT.==

### **B. Insertion Sort**

```
for(int i=1; i<n; i++){
    int key=arr[i];
    int j=i-1;
    while(j>=0 && arr[j]>key){
        arr[j+1]=arr[j];
        j--;
    }
    arr[j+1]=key;
}
```

- `i = 1`: First element is already sorted.
- `key = arr[i]`: Pick the next element.
- `j = i - 1`: Compare with elements to the LEFT.
- Shift bigger elements right and insert key.
==🟡**Memory trick:** Insertion = Pick from RIGHT, insert into LEFT.==

### **C. Bubble Sort**

```
for(int i=0; i<n-1; i++){
    bool swapFlag=false;
    for(int j=0; j<n-1-i; j++){
        if(arr[j]>arr[j+1]){
            swap(arr[j],arr[j+1]);
            swapFlag=true;
        }
    }
    if(!swapFlag) break;
}
```

- `i = 0`: First pass.
- `j = 0`: Start comparing adjacent elements from the beginning.
- `j < n-1-i`: Ignore the already sorted elements at the end.
- Larger element moves right through adjacent swaps.

==🟡**Memory trick:** Bubble = Compare neighbours, largest goes RIGHT.==

## **3. Quick revision table — save this in your mind**

| Feature          | Selection    | Insertion        | Bubble        |
| ---------------- | ------------ | ---------------- | ------------- |
| Outer `i` starts | 0            | 1                | 0             |
| Inner `j` starts | i+1          | i-1              | 0             |
| Inner direction  | Forward      | Backward         | Forward       |
| Main operation   | Find minimum | Shift and insert | Adjacent swap |
| Sorted side      | Left         | Left             | Right         |

**My favourite memory trick:**

- Selection: `i` stays, `j` searches right.
- Insertion: `i` picks, `j` searches left.
- Bubble: `i` counts passes, `j` walks right.

## **4. Test your understanding**

**1****.** **Which sorting algorithm starts i at 1?**

- [ ] Selection
- [ ] Insertion
- [ ] Bubble

INSERTION sort. The first element alone is already sorted.

**2****.** **In which algorithm does j = i + 1?**

- [ ] Selection
- [ ] Insertion
- [ ] Bubble

Selection searches for the minimum in the remaining right portion.

**3****.** **Which algorithm has j = i - 1?**

- [ ] Selection
- [ ] Insertion
- [ ] Bubble

Insertion compares the key with elements to its left.

**4****.** **Which algorithm sorts from the RIGHT side first?**

- [ ] Selection
- [ ] Insertion
- [ ] Bubble

Bubble sort. The largest element reaches the last unsorted position after each pass.

**5****.** **In Bubble Sort, why does the inner loop use n - 1 - i?**

- [ ] To move left
- [ ] To skip the sorted suffix
- [ ] To find minimum

Each pass places one more largest element at the end.

My suggestion: Before solving another sorting problem, practise writing just the outer and inner loop headers for all three algorithms from memory. That will eliminate most of this confusion.