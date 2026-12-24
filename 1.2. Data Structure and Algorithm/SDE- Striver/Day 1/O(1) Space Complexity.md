
Topic: Complexity Analysis, Space Complexity Also called: constant space

## Definition

O(1) space complexity (constant space) means that the ==🟡extra memory used by an algorithm stays fixed. It does not grow when the input becomes larger.==

Whether the input has 10 items or 10 million items, the algorithm needs the same maximum amount of working memory.

## Key points

### 1. Fixed number of variables

Using a fixed number of simple variables (counters, pointers, a `total` sum) takes O(1) space. The same memory slots are reused and overwritten. No new memory is created as the input grows.

### 2. Loops do not add space

Running a loop one million times does not increase the space complexity. ==🟡Space grows only when you create a new data structure (a vector, an array, a hash map) that gets bigger with the input.==

### 3. In-place changes

- Changing the existing array directly (for example, reversing it by swapping elements) uses O(1) extra space.
- Making a new copy of the array uses O(n) extra space.

### 4. Auxiliary space and total space

- ==🟡**Auxiliary space** is the extra memory== your code uses, not counting the input that was given to it.
- **Total space** is the auxiliary space plus the memory of the input itself.
- In interviews and in problem statements, ==🟡"O(1) space" almost always means O(1) auxiliary space.==
- Example: a function receives an array of size n and changes it in-place with 3 variables. The input takes O(n) memory, but the auxiliary space is O(1). So we say the space complexity is O(1).

## Code examples

### Example 1: Sum of an array is O(1) space

```cpp
int arraySum(vector<int>& nums) {
    int total = 0;                      // 1 variable
    for (int i = 0; i < nums.size(); i++) {   // 1 variable
        total += nums[i];               // overwrites the same variable
    }
    return total;
}
```

Dry run (the memory used does not change with the input size):

|Input|Variables used|Extra memory|
|---|---|---|
|`[1, 2, 3]` (3 items)|`total`, `i`|2 variables|
|1,000,000 items|`total`, `i`|2 variables|

Same 2 variables for both inputs, so the space is O(1).

### Example 2: Reverse in-place is O(1) space, copy is O(n) space

In-place (O(1)):

```cpp
void reverseInPlace(vector<int>& nums) {
    int left = 0;                       // pointer from the start
    int right = nums.size() - 1;        // pointer from the end
    while (left < right) {
        swap(nums[left], nums[right]);  // change the existing array
        left++;
        right--;
    }
}
```

With a new array (O(n)):

```cpp
vector<int> reverseWithCopy(vector<int>& nums) {
    vector<int> reversed;               // new array that grows with the input
    for (int i = nums.size() - 1; i >= 0; i--) {
        reversed.push_back(nums[i]);
    }
    return reversed;
}
```

Dry run of `reverseInPlace` with `nums = [1, 2, 3, 4]`:

|Step|left|right|Action|nums|
|---|---|---|---|---|
|1|0|3|swap index 0 and 3|[4, 2, 3, 1]|
|2|1|2|swap index 1 and 2|[4, 3, 2, 1]|

Now `left = 2` and `right = 1`, so the loop stops. Only `left` and `right` were used as extra memory.

## Examples from my Striver sheet problems

| Problem             | O(n) space method       | O(1) space method                                         |
| ------------------- | ----------------------- | --------------------------------------------------------- |
| Majority Element    | hash map of counts      | Boyer-Moore Voting (`candidate` and `votes`)              |
| Sort 0s, 1s and 2s  | extra array             | Counting (3 counters) or Dutch National Flag (3 pointers) |
| Merge Sorted Arrays | new merged array        | Three pointers from the back, inside `nums1`              |
| Next Permutation    | all permutations stored | Pivot, swap, reverse in-place                             |

## Things to remember

- ==🟡O(1) does not mean "uses 1 variable". It means the number of variables does not depend on the input size.== Using 3, 5 or 10 variables is still O(1).
- A hash map, set, vector or any new container that can grow with the input is not O(1). It is usually O(n).
- Recursion uses memory too. Each recursive call is placed on the call stack. A recursion that goes n levels deep uses O(n) space, even if you do not create any array.
- The ==🟡output is usually not counted as extra space==. For example, in 3Sum the answer list can be large, but the algorithm's own working memory (not counting the answer) is O(1).
- Common O(1) space techniques: ==🟡two pointers, swapping in-place, counters, and reusing the input array.==
- In an interview, if you give an O(n) space solution, expect the follow-up: "Can you do it in 
O(1) space?"