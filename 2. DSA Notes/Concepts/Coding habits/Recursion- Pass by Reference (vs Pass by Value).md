
Related: see [[What is Backtracking]] and [[Subsets II (With Duplicates)]] for the code this habit applies to.

## The Habit

> **Whenever a recursive helper function needs to build up or modify a shared data structure across many calls (like an answer list, or a "current path" being built), pass it by reference (`&`) — not by value.**

This single habit prevents one of the most common and confusing bugs in backtracking code: writing a function that looks completely correct, compiles fine, runs without crashing, but silently returns an empty or wrong result.

## What "Pass by Value" vs "Pass by Reference" Actually Means

```cpp
void byValue(vector<int> v);    // v is a brand-new COPY of whatever was passed in
void byReference(vector<int>& v); // v refers to the SAME object that was passed in
```

- **By value** (no `&`): C++ copies the entire object into a new variable for that function call. Any changes made inside the function happen to the _copy_ — the original, sitting back wherever the function was called from, is completely untouched.
- **By reference** (`&`): no copy is made. The parameter is just another name for the _same_ object. Changes made inside the function are changes to the original.

## The Bug This Caused (Worked Example)

This came directly from a real subsets implementation:

```cpp
// BUGGY VERSION
class Subsets {
public:
    vector<vector<int>> solve(vector<int> input) {
        vector<vector<int>> output;
        vector<int> currentSubset;
        findSubset(input, output, currentSubset, 0);
        // output is still empty here!
    }

private:
    void findSubset(vector<int> input, vector<vector<int>> output, vector<int> currentSubset, int index) {
        output.push_back(currentSubset);
        for (int i = index; i < input.size(); i++) {
            currentSubset.push_back(input[i]);
            findSubset(input, output, currentSubset, i + 1);
            currentSubset.pop_back();
        }
    }
};
```

**Why this fails, step by step:**

1. `solve` creates `output` (empty) and `currentSubset` (empty).
2. `solve` calls `findSubset`, which makes **fresh copies** of `output` and `currentSubset` because neither parameter has `&`.
3. Inside `findSubset`, every `push_back` happens to these local copies — not to the `output`/`currentSubset` living in `solve`.
4. Worse: **every single recursive call also makes its own new copies.** So when the call for `currentSubset=[1]` calls itself again to try `currentSubset=[1,2]`, that inner call gets its own private copy too. Changes made deep in the recursion never propagate back up, even between recursive calls themselves — not just back to `solve`.
5. When `findSubset` finally returns all the way back to `solve`, the original `output` in `solve` was never touched. It is still empty.
6. On top of that, `solve` doesn't even have a `return output;` line — but even if it did, it would return an empty list.

**The fix — add `&` to every parameter that needs to accumulate changes:**

```cpp
// FIXED VERSION
void findSubset(vector<int>& input, vector<vector<int>>& output, vector<int>& currentSubset, int index) {
    output.push_back(currentSubset);
    for (int i = index; i < input.size(); i++) {
        currentSubset.push_back(input[i]);
        findSubset(input, output, currentSubset, i + 1);
        currentSubset.pop_back();
    }
}
```

Now every recursive call — no matter how deep — is working on the _exact same_ `output` and `currentSubset` that `solve` created. Pushes and pops made anywhere in the recursion tree are visible everywhere else, which is exactly what backtracking depends on (the whole "choose, explore, un-choose" pattern only works if everyone shares the same variable).

## Simple Checklist to Avoid This Bug

Ask this for every parameter in a recursive helper function:

|Question|If yes →|
|---|---|
|Does this function need to add/remove/modify this variable, and should that change be visible to the caller and to other recursive calls?|Pass by reference: `vector<int>& v`|
|Is this a large object (vector, string, map) that the function only reads and never changes?|Pass by `const` reference: `const vector<int>& v` — avoids copying without risking accidental changes|
|Is this a small, simple value (`int`, `char`, `bool`, `double`) that doesn't need to change for the caller?|Pass by value is fine — copying a single number is cheap and safe|

For backtracking specifically: the **answer list** (like `output`/`ans`) and the **current path being built** (like `currentSubset`/`temp`) should almost always be passed by reference. The **starting index** (`start`/`index`) is usually a plain `int`, so passing it by value is correct and normal — each call is _supposed_ to have its own independent copy of the index.

## Quick Way to Catch This While Coding

If a recursive helper builds up a result but the outer function returns something empty or wrong, check the function signature first, before checking the logic. Missing `&` on the shared containers is one of the fastest things to check and one of the easiest things to miss, because the code still compiles and runs without any errors — it just silently produces the wrong answer.