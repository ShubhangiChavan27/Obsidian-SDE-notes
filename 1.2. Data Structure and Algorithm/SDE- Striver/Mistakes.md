1. For the first three problems, the code you wrote had one repeated pattern: ==🟡using the loop index as if it were the array value==. Check for it first when you review your code.
2. To get min and max use min({}),max({}). [[4. Maximum Product Subarray]]

```
minProduct = min({nums[i], currentMin, currentMax});
maxProduct = max({nums[i], currentMin, currentMax});
```

3. **Key rule to remember**

If a function has return type `void`, writing `return;` is optional at the end of the function. It is needed only when you want to exit the function early.

| Return statement   | Purpose                                                                              |
| ------------------ | ------------------------------------------------------------------------------------ |
| `return value;`    | Returns a value from a function (e.g., `int`, `bool`, `vector<int>`)                 |
| `return;`          | Exits the function immediately, without returning a value                            |
| No `return` at all | Automatically exits when the function reaches its closing `}` (for `void` functions) |


4. You have stored **index as the key** and **value as the mapped value**, but when searching, you are looking for the number (`needed`) as a key.
   Your `unordered_map` should store:  **number → index**

|Key|Value|
|---|---|
|`nums[i]`|`i`|

But your current code stores:

|Key|Value|
|---|---|
|`i`|`nums[i]`|

**You reversed the key and value.**  For this **Two Sum using Sorting + Two Pointers**, let's break it down.


Your gap is not knowledge. It is recalling the pattern alone and testing your own code. These two habits will help most:

1. **Test with your own cases.** Always try a negative number, a zero, an array with one element, and equal values before you submit.
2. **Re-solve without looking.** After a day, then after 3 days, then after a week, write the solution again from an empty screen. Reading a note feels like learning, but only writing from memory shows if you know it.

**Function order in the C++ code.** `mergeSort()` calls `merge()` before `merge()` is written. In a real C++ file, `merge()` must come first, or you must add a declaration at the top: `void merge(vector<int>& arr, int low, int mid, int high);`