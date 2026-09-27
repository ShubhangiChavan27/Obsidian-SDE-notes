
**sort() Does Not Return a Value**

## The Problem

```cpp vector<int> expected(n); expected = sort(heights.begin(), heights.end()); // WRONG ```

`std::sort` sorts a range **in place** and returns `void`. It cannot be assigned to a vector. This line will not compile.

## The Fix

Copy the vector first, then sort the copy:

```cpp vector<int> expected = heights; //copy                                 sort(expected.begin(), expected.end()); // sort in place, no assignment ```

Or equivalently:

```cpp vector<int> expected(heights); sort(expected.begin(), expected.end()); ```

## Related Logic Error (Same Problem: LeetCode 1051 - Height Checker)

The task asks for the count of indices where `heights[i]` does **not** match the expected sorted order — i.e., how many people are out of place.

 ```// Wrong: counts matches instead of mismatches if (expected[i] == heights[i]) count++; ```

```// Correct: counts mismatches if (expected[i] != heights[i]) count++; ```

## Full Corrected Solution

```cpp class Solution { 
public: int heightChecker(vector<int>& heights) { 
int n = heights.size(); 
vector<int> expected = heights; 
sort(expected.begin(), expected.end());
```
    int count = 0;
    for (int i = 0; i < n; i++) {
        if (expected[i] != heights[i])
            count++;
    }

    return count;
}
};
## Trace Example

Input: `[1,1,4,2,1,3]` Sorted `expected`: `[1,1,1,2,3,4]`

|i|heights[i]|expected[i]|mismatch?|
|---|---|---|---|
|0|1|1|no|
|1|1|1|no|
|2|4|1|yes|
|3|2|2|no|
|4|1|3|yes|
|5|3|4|yes|

Answer: `3`

## Variant: Return the Indices Instead of the Count

Same setup (copy + sort), but instead of incrementing a counter, push the mismatched index into a result vector.

```cpp class Solution { 
public: 
vector<int> heightChecker(vector<int>& heights) { 
int n = heights.size(); 
vector<int> expected = heights; 
sort(expected.begin(), expected.end());

```
    vector<int> result;
    for (int i = 0; i < n; i++) {
        if (expected[i] != heights[i])
            result.push_back(i);
    }

    return result;
}
};

Changes from the count version:

- Return type becomes `vector<int>` instead of `int`
- `count++` becomes `result.push_back(i)` to record the actual index, not just tally it

Trace with `[1,1,4,2,1,3]`: mismatches at indices 2, 4, 5 → returns `[2, 4, 5]`


## Key Takeaway

Any STL algorithm ending in a sorting/rearranging action (`sort`, `reverse`, `rotate`, `unique`) modifies the range ==**in place**== and ==returns either `void` or an iterator== — never a container. Never assign its result directly to a vector.