## Problem

Return a list of all elements that occur exactly once in the array. The output order does not matter.

**Example:** `[1, 2, -1, 1, 3, 1]` → `[2, -1, 3]`

## Approach 1: HashMap (Optimal)

**Logic:**

1. Count the frequency of every element using `unordered_map`.
    
2. Traverse the array again.
    
3. If the frequency of an element is `1`, add it to the result vector.
    
4. Return the result vector.
    

```c++
vector<int> findNonRepeating(vector<int>& nums) {
    unordered_map<int, int> freq;
    vector<int> result;

    // Pass 1: Count frequencies
    for(int num : nums) {
        freq[num]++;
    }

    // Pass 2: Collect elements occurring once
    for(int num : nums) {
        if(freq[num] == 1)
            result.push_back(num);
    }

    return result;
}
```

### Dry Run

**Input:** `[1, 2, -1, 1, 3, 1]`

|Element|Frequency|Decision|
|---|---|---|
|1|3|Skip|
|2|1|Add|
|-1|1|Add|
|1|3|Skip|
|3|1|Add|
|1|3|Skip|

**Output:** `[2, -1, 3]`

### Example 2

`nums = [1, 2, 3]`

All elements have frequency `1`.

**Output:** `[1, 2, 3]`

## Complexity

- **Time:** `O(n)` average — two traversals + average O(1) hashmap operations.
    
- **Space:** `O(n)` — hashmap and result vector in the worst case.
    

## Approach 2: Brute Force (Without HashMap)

**Logic:**

1. Pick an element at index `i`.
    
2. Traverse the entire array and count how many times it occurs.
    
3. If the count is exactly `1`, add it to the result vector.
    
4. Repeat for all elements.
    
5. Return the result vector.
    

```c++
vector<int> findNonRepeating(vector<int>& nums) {
    int n = nums.size();
    vector<int> result;

    for(int i = 0; i < n; i++) {
        int count = 0;

        for(int j = 0; j < n; j++) {
            if(nums[i] == nums[j])
                count++;
        }

        if(count == 1)
            result.push_back(nums[i]);
    }

    return result;
}
```

### Complexity

- **Time:** `O(n²)` — nested loops.
    
- **Space:** `O(n)` — result vector can store up to n elements. (Auxiliary space excluding output: `O(1)`.)
    

## Interview Comparison

|Approach|Time|Auxiliary Space (excluding output)|
|---|---|---|
|HashMap|O(n) average|O(n)|
|Brute Force|O(n²)|O(1)|

**Key difference from First Non-Repeating Element:**

- First non-repeating → return one element immediately.
    
- All non-repeating → collect every element whose frequency is `1` and return the vector.