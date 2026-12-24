## Problem

Return the first element that occurs exactly once in the array. If no such element exists, return `0`.

**Example:** `[-1, 2, -1, 3, 2]` → `3`

## Approach 1: HashMap (Optimal)

**Logic:**

1. Store the frequency of every element in an `unordered_map`.
    
2. Traverse the array again (in original order).
    
3. Return the first element whose frequency is `1`.
    
4. If no such element exists, return `0`.
    
**Remember these two distinctions:**

- `freq[n]` → accesses the frequency (the mapped value).
    
- `freq.find(n)` → searches for the key and returns an iterator.

```c++
int firstNonRepeating(vector<int>& arr) {
    unordered_map<int, int> freq;

    for(int num : arr) {
        freq[num]++;
    }

    for(int num : arr) {
        if(freq[num] == 1)
            return num;
    }

    return 0;
}
```

```c++
class Solution {
  public:
    int firstNonRepeating(vector<int>& arr) {
        // code here
        unordered_map<int,int> freq;
               vector<int> once;
               for(int num:arr){
                freq[num]++;
               }
               for(int n:arr){
                if(freq[n]==1) once.push_back(n);
               }
               return once.empty()?0:once[0];
    }
};
```
**Dry Run:** `[-1, 2, -1, 3, 2]`

|Element|Frequency|Decision|
|---|---|---|
|-1|2|Skip|
|2|2|Skip|
|-1|2|Skip|
|3|1|Return 3|

**Complexity:**

- Time: `O(n)` average — two traversals; hashmap operations are O(1) average.
    
- Space: `O(n)` — hashmap stores frequencies of distinct elements.
    

## Approach 2: Brute Force (Without HashMap)

**Logic:**

1. Pick an element `arr[i]`.
    
2. Traverse the entire array and count its occurrences.
    
3. If its count is `1`, return `arr[i]`.
    
4. If no element occurs once, return `0`.
    

```c++
int firstNonRepeating(vector<int>& arr) {
    int n = arr.size();

    for(int i = 0; i < n; i++) {
        int count = 0;

        for(int j = 0; j < n; j++) {
            if(arr[i] == arr[j])
                count++;
        }

        if(count == 1)
            return arr[i];
    }

    return 0;
}
```


**Complexity:**

- Time: `O(n²)` — for every element, traverse the entire array.
    
- Space: `O(1)` — only a counter and loop variables.
    

## Interview Comparison

|Approach|Time|Auxiliary Space|
|---|---|---|
|HashMap|O(n) average|O(n)|
|Brute Force|O(n²)|O(1)|

**Why brute force is useful:** When the interviewer prohibits extra data structures such as a hashmap, brute force trades time for space.

**Key distinction:** This problem asks for the _first_ non-repeating element, so the second traversal of the hashmap approach must follow the original array order, not the map's order.