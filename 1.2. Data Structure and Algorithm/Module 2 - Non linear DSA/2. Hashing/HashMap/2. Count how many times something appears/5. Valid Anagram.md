## Problem

Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`. Otherwise, return `false`.

An anagram uses the same letters with the same counts, in any order.

**Example 1**

- Input: `s = "anagram"`, `t = "nagaram"`
- Output: `true`

**Example 2**

- Input: `s = "rat"`, `t = "car"`
- Output: `false`

## Logic Explanation

1. If the two strings have ==different lengths, they cannot== be anagrams. Return `false` at once.
2. Go through `s` and count how many times each character appears. Store the counts in an `unordered_map`.
3. Go through `t`. For each character, reduce its count by 1.
4. If a count becomes less than 0, then `t` has that character more times than `s` has it. Return `false`.
5. If the loop finishes without this problem, return `true`. Both strings have the same length, so all counts end at exactly 0.

> [!tip] Why the length check matters The length check at the start lets us skip a final loop that checks "are all counts zero?".

## Code

```cpp
#include <string>
#include <unordered_map>
using namespace std;

class Solution {
public:
    bool isAnagram(string s, string t) {
        // Strings with different lengths can never be anagrams
        if (s.size() != t.size()) {
            return false;
        }

        // Stores how many times each character appears
        unordered_map<char, int> charCount;

        // Step 1: count every character of s
        for (char currentChar : s) {
            charCount[currentChar]++;
        }

        // Step 2: remove every character of t from the count
        for (char currentChar : t) {
            charCount[currentChar]--;

            // t has this character more times than s has it
            if (charCount[currentChar] < 0) {
                return false;
            }
        }

        // All counts matched, so t is an anagram of s
        return true;
    }
};
```

## Dry Run

**Input:** `s = "rat"`, `t = "car"`

- Count of `s`: `{r:1, a:1, t:1}`
- Read `c` from `t`: the count of `c` becomes `-1`, which is below 0, so return `false`.

**Input:** `s = "anagram"`, `t = "nagaram"`

- Count of `s`: `{a:3, n:1, g:1, r:1, m:1}`
- After reading all of `t`, every count is 0 and none went below 0, so return `true`.

## Complexity

|Type|Value|Reason|
|---|---|---|
|Time|O(n)|We read each string one time, where n is the string length|
|Space|O(k)|k is the number of different characters. For lowercase English letters, k is at most 26, so this is O(1)|

## Notes

- If the input can contain Unicode characters, this approach still works, but you must handle the string encoding correctly.
- Related idea: the same counting method works for problems like group anagrams and ransom note.