## Subsets - Returning the Actual Subsets (Not Just Sums)

The examples above return **sums** of subsets. Sometimes the problem instead asks for the **subsets themselves** (a list of lists). The logic is the same include/exclude idea — the only difference is that instead of adding a number to a running sum, we add it to a growing list called `newSubset`.

### Recursive (Backtracking) Version — C++

cpp

```cpp
void Helper(vector<int>& nums, vector<vector<int>>& ans, vector<int>& newSubset, int start) {
    // Every state of newSubset is a valid subset, so save it
    ans.push_back(newSubset);

    for (int i = start; i < nums.size(); i++) {
        // Choose: add nums[i] to the current subset
        newSubset.push_back(nums[i]);

        // Explore: move to the next index so we don't reuse nums[i]
        Helper(nums, ans, newSubset, i + 1);

        // Un-choose: remove nums[i] so we can try the next number
        newSubset.pop_back();
    }
}
```

This works exactly like the `Subset`/`findSums` functions earlier: `start` plays the same role as `index` or `l` (it stops us from reusing an earlier number), and `newSubset` plays the same role as `sum`, except it collects actual numbers instead of adding them together.

### Iterative Version — C++

cpp

```cpp
vector<vector<int>> Helper(vector<int>& nums) {
    vector<vector<int>> ans;
    ans.push_back({});  // start with the empty subset

    for (int num : nums) {
        int currentSize = ans.size();  // remember how many subsets exist before this number

        // for every subset already in ans, make a new copy that includes "num"
        for (int i = 0; i < currentSize; i++) {
            vector<int> newSubset = ans[i];  // copy an existing subset
            newSubset.push_back(num);        // add the current number to the copy
            ans.push_back(newSubset);        // save this new subset
        }
    }

    return ans;
}
```

### Dry Run (Iterative Version)

For `nums = [1, 2, 3]`:

|Step|Number|ans before|New subsets added|ans after|
|---|---|---|---|---|
|Start|—|—|—|`[[]]`|
|1|1|`[[]]`|`[1]`|`[[], [1]]`|
|2|2|`[[], [1]]`|`[2], [1,2]`|`[[], [1], [2], [1,2]]`|
|3|3|`[[], [1], [2], [1,2]]`|`[3], [1,3], [2,3], [1,2,3]`|`[[], [1], [2], [1,2], [3], [1,3], [2,3], [1,2,3]]`|

Final answer has all 8 subsets, matching the expected output.

### Why the Iterative Version Works

Each time we look at a new number, we take a "snapshot" of the answer list as it stood before this number (`currentSize`), then make a copy of every subset in that snapshot with the new number added. This is why the answer list doubles in size after every number — matching the `2^n` total subsets we expect.

### Complexity (Both Versions)

||Value|
|---|---|
|Time|O(n · 2^n) — 2^n subsets, and copying each one takes up to O(n) time|
|Space|O(n) extra for recursion depth (recursive version only), plus O(n · 2^n) for the output in both versions|

---

## When to Use Backtracking

Backtracking is a good fit when a problem asks for:

- All subsets, combinations, or permutations of something.
- All valid arrangements that satisfy some rule (like N-Queens, Sudoku, or word search).
- A path or sequence of decisions where some paths might need to be abandoned partway through (this is where "pruning" comes in — skipping a choice early if we can already tell it will not lead to a valid answer, which saves time).