## Problem

You are given an array of strings `words` and a string `pref`. Return the number of strings in `words` that have `pref` as a prefix.

A prefix of a string `s` is any leading contiguous substring of `s`.

### Example 1

```
Input: words = ["pay","attention","practice","attend"], pref = "at"
Output: 2
Explanation: "attention" and "attend" start with "at".
```

### Example 2

```
Input: words = ["leetcode","win","loops","success"], pref = "code"
Output: 0
Explanation: No word starts with "code".
```

## Logic Explanation

1. Keep a counter, `prefixMatchCount`, starting at 0.
2. For each word, compare its first `pref.size()` characters with `pref`.
3. If they are equal, the word has `pref` as a prefix, so increase the counter.
4. If the word is shorter than `pref`, it cannot match. The function `compare` handles this case correctly, because the shorter piece is not equal to `pref`.
5. After checking all words, return the counter.

## Complexity

- **Time:** O(n × m), where n is the number of words and m is the length of `pref`. Each comparison checks at most m characters.
- **Space:** O(1). Only one counter is used.

## Code (C++)

```cpp
class Solution {
public:
    int prefixCount(vector<string>& words, string pref) {
        int prefixMatchCount = 0;          // number of words that start with pref
        int prefixLength = pref.size();   // how many characters we need to compare

        for (const string& word : words) {
            // Compare the first prefixLength characters of word with pref.
            // Returns 0 when they are equal.
            if (word.compare(0, prefixLength, pref) == 0) {
                prefixMatchCount++;        // this word has pref as a prefix
            }
        }

        return prefixMatchCount;
    }
};
```

## Dry Run

### Input 1

`words = ["pay", "attention", "practice", "attend"]`, `pref = "at"`

At the start: `prefixLength = 2`, `prefixMatchCount = 0`.

|Step|word|First 2 characters|Equal to "at"?|prefixMatchCount|
|---|---|---|---|---|
|1|pay|pa|No|0|
|2|attention|at|Yes|1|
|3|practice|pr|No|1|
|4|attend|at|Yes|2|

**Output:** `2`

### Input 2

`words = ["leetcode", "win", "loops", "success"]`, `pref = "code"`

At the start: `prefixLength = 4`, `prefixMatchCount = 0`.

|Step|word|First 4 characters|Equal to "code"?|prefixMatchCount|
|---|---|---|---|---|
|1|leetcode|leet|No|0|
|2|win|win (only 3 characters)|No|0|
|3|loops|loop|No|0|
|4|success|succ|No|0|

**Output:** `0`

## Key Points

- `word.compare(0, prefixLength, pref)` is safe even when `word` is shorter than `pref`.
- Another way is `word.rfind(pref, 0) == 0`, which also checks only the start of the word.
- In C++20, `word.starts_with(pref)` does the same job and is the clearest option.