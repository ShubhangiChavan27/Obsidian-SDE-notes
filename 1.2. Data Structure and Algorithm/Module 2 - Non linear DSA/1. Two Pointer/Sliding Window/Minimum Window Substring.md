## Problem

Given two strings `s` and `t` (lengths m and n), return the smallest substring of `s` that contains every character of `t`, including duplicates. If there is no such substring, return "".

The answer is unique.

Example 1:

```
Input: s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
```

Example 2:

```
Input: s = "a", t = "a"
Output: "a"
```

## Logic Explanation

We use a sliding window. The window is the part of `s` between two pointers, `left` and `right`.

1. Count the characters of `t` in a hash map called `need_count`. For "ABC" it is {A: 1, B: 1, C: 1}.
2. Keep another hash map called `window_count` for the characters inside the current window.
3. Keep a number called `matched_unique`. It counts how many different characters have enough copies in the window. The window is valid when `matched_unique` is equal to the number of different characters in `t`.
4. Move `right` to the right one step at a time. This adds one character to the window.
5. When the window becomes valid, try to make it smaller. Move `left` to the right while the window stays valid. Before each move, save the window if it is the smallest so far.
6. When removing the character at `left` makes the window invalid, stop shrinking and go back to step 4.

### When does a character count as matched?

- When we add a character and `window_count[ch]` becomes equal to `need_count[ch]`, one more character is matched, so `matched_unique` goes up by 1.
- When we remove a character and `window_count[ch]` is equal to `need_count[ch]` just before the removal, the window loses a matched character, so `matched_unique` goes down by 1.
- Extra copies do not change `matched_unique`. For example, if we need 1 B and the window has 2 B, removing one B keeps the window valid.

### Important detail

Do not write `need_count[ch]` for a character that is not in `t`. In C++, `operator[]` adds a new key to the map. Use `need_count.count(ch)` to check first.

### Complexity

- Time: O(m + n). Each character of `s` is added to the window once and removed at most once.
- Space: O(k), where k is the number of different characters (at most 52 for English letters).

## Code (C++)

```cpp
#include <string>
#include <unordered_map>
#include <climits>
using namespace std;

class Solution {
public:
    string minWindow(string s, string t) {
        // Count how many of each character we need from t
        unordered_map<char, int> need_count;
        for (char ch : t) {
            need_count[ch]++;
        }

        int required_unique = need_count.size();  // different characters in t
        int matched_unique = 0;              // characters that have enough copies

        // Count of each needed character inside the current window
        unordered_map<char, int> window_count;

        int left = 0;
        int best_start = 0;
        int best_length = INT_MAX;

        for (int right = 0; right < (int)s.size(); right++) {
           // EXPAND: add the new character on the right side
            char right_char = s[right];
            window_count[right_char]++;

           // MATCH: this character is needed and now has enough copies
            if (need_count.count(right_char) &&
                window_count[right_char] == need_count[right_char]) {
                matched_unique++;
            }
		    // SHRINK: while the window is valid, make it smaller
            while (matched_unique == required_unique) {
                int window_length = right - left + 1;

                // SAVE: keep the smallest window so far
                if (window_length < best_length) {
                    best_length = window_length;
                    best_start = left;
                }

                // Remove the character on the left side
                char left_char = s[left];
                
			// Check first: if it had exactly enough copies, we lose a match
                if (need_count.count(left_char) &&
                    window_count[left_char] == need_count[left_char]) {
                    matched_unique--;
                }

                window_count[left_char]--;
                left++;
            }
        }

       // If best_length never changed, no valid window exists
        if (best_length == INT_MAX) {
            return "";
        }
        return s.substr(best_start, best_length);
    }
};
```
## Dry Run

Example 1: `s = "ADOBECODEBANC"`, `t = "ABC"`.

Indexes of s:

|0|1|2|3|4|5|6|7|8|9|10|11|12|
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|A|D|O|B|E|C|O|D|E|B|A|N|C|

Start: `need_count` = {A: 1, B: 1, C: 1}, `required_unique` = 3, `matched_unique` = 0, `left` = 0, `best_length` = infinity.

| right | Char | matched_unique after adding | What happens                                                                                        |
| ----- | ---- | --------------------------- | --------------------------------------------------------------------------------------------------- |
| 0     | A    | 1                           | A is matched. Window not valid yet.                                                                 |
| 1     | D    | 1                           | D is not needed.                                                                                    |
| 2     | O    | 1                           | O is not needed.                                                                                    |
| 3     | B    | 2                           | B is matched.                                                                                       |
| 4     | E    | 2                           | E is not needed.                                                                                    |
| 5     | C    | 3                           | Window is valid: "ADOBEC", length 6. Best = "ADOBEC". Remove A at left 0, so matched = 2, left = 1. |
| 6     | O    | 2                           | Not needed.                                                                                         |
| 7     | D    | 2                           | Not needed.                                                                                         |
| 8     | E    | 2                           | Not needed.                                                                                         |
| 9     | B    | 2                           | B count becomes 2, but A is still missing.                                                          |
| 10    | A    | 3                           | Window is valid (left = 1). See the shrinking steps below.                                          |
| 11    | N    | 2                           | Not needed. Window is not valid.                                                                    |
| 12    | C    | 3                           | Window is valid (left = 6). See the shrinking steps below.                                          |

Shrinking at right = 10 (window starts at left = 1):

| left | Window length | Better than best (6)? | Remove                         | matched_unique after |
| ---- | ------------- | --------------------- | ------------------------------ | -------------------- |
| 1    | 10            | No                    | D (not needed)                 | 3                    |
| 2    | 9             | No                    | O (not needed)                 | 3                    |
| 3    | 8             | No                    | B (count 2 to 1, still enough) | 3                    |
| 4    | 7             | No                    | E (not needed)                 | 3                    |
| 5    | 6             | No (not smaller)      | C (count 1 to 0, not enough)   | 2                    |

Now `left` = 6 and the loop stops.

Shrinking at right = 12 (window starts at left = 6):

| left | Window  | Window length | Better than best (6)? | Remove                       | matched_unique after |
| ---- | ------- | ------------- | --------------------- | ---------------------------- | -------------------- |
| 6    | ODEBANC | 7             | No                    | O (not needed)               | 3                    |
| 7    | DEBANC  | 6             | No (not smaller)      | D (not needed)               | 3                    |
| 8    | EBANC   | 5             | Yes, best = "EBANC"   | E (not needed)               | 3                    |
| 9    | BANC    | 4             | Yes, best = "BANC"    | B (count 1 to 0, not enough) | 2                    |

Now `left` = 10 and the loop stops. The `for` loop ends.

`best_start` = 9 and `best_length` = 4, so the function returns `s.substr(9, 4)` = "BANC". This matches the expected output.

Example 2: `s = "a"`, `t = "a"`.

- `need_count` = {a: 1}, `required_unique` = 1.
- right = 0: add 'a', count becomes 1 and matches the need, so `matched_unique` = 1.
- Window is valid with length 1. Best = "a". Remove 'a', so `matched_unique` = 0, and `left` = 1.
- The loop ends. The function returns "a".

## Key Points to Remember

- Two hash maps: what we need, and what the window has.
- `matched_unique` counts different characters that have enough copies, not the total length.
- Add on the right. Then, while valid, save the best and shrink from the left.
- Increase `matched_unique` when the window count becomes equal to the need.
- Decrease `matched_unique` when the window count is equal to the need just before removing.
- Use `need_count.count(ch)` before reading `need_count[ch]`, so no extra keys are created.
- Save the answer before removing the left character.
- If `best_length` is still INT_MAX at the end, return "".

# Minimum Window Substring: How to Memorise It

## Logic explanation

We need the smallest part of `s` that contains all characters of `t` (with the right counts).
We use two pointers, `left` and `right`, that make a window:

1. **Expand:** move `right` forward to add one character.
2. **Check:** if a needed character now has enough copies, `matched_unique` goes up by 1.
3. **Shrink:** while the window is valid (`matched_unique == required_unique`), save the best answer, then move `left` forward to try a smaller window.
4. **Return:** if no window was found, return an empty string.

## The 5-word memory trick

**COUNT → EXPAND → MATCH → SHRINK → SAVE**

| Word   | What you write                                                         |
| ------ | ---------------------------------------------------------------------- |
| COUNT  | Fill `need_count` from `t`. Set `required_unique = need_count.size()`. |
| EXPAND | `window_count[right_char]++`                                           |
| MATCH  | If `window_count == need_count` for this character, `matched_unique++` |
| SHRINK | `while (matched_unique == required_unique)`                            |
| SAVE   | Update `best_length` and `best_start` inside the while loop            |

## The one rule that mirrors itself

This is the most important part to remember. Adding and removing use the **same check**, but the order is different:

- **Adding (right):** change the count first, **then** check `==`, then `matched_unique++`.
- **Removing (left):** check `==` first, **then** change the count, then `matched_unique--`.

Think of it as: ==🟡_"On the way in, count then check. On the way out, check then count."_==

Why? A character is "matched" exactly when its count equals the needed count. When you remove one copy from that exact count, the character stops being matched. So you must check before you lower the count.

## Dry run

Input: `s = "ABAC"`, `t = "ABC"`

Setup: `need_count = {A:1, B:1, C:1}`, `required_unique = 3`, `matched_unique = 0`, `left = 0`.

|Step|right|Char added|Count of that char|Matched?|matched_unique|
|---|---|---|---|---|---|
|1|0|A|A = 1|yes, 1 == 1|1|
|2|1|B|B = 1|yes|2|
|3|2|A|A = 2|no, 2 ≠ 1|2|
|4|3|C|C = 1|yes|3|

Now `matched_unique == 3`, so the while loop starts.

|Shrink|left|Window|Length|Best so far|Remove char|Was it exactly enough?|matched_unique after|left after|
|---|---|---|---|---|---|---|---|---|
|1|0|"ABAC"|4|4, start 0|A|no (A = 2, need 1)|3 (still valid)|1|
|2|1|"BAC"|3|3, start 1|B|yes (B = 1, need 1)|2 (invalid)|2|

After shrink 2, `matched_unique` is 2, so the while loop stops. The for loop also ends.

Result: `s.substr(1, 3)` = **"BAC"**.

This example shows both cases of removal:

- Removing an **extra** copy (the first `A`) keeps the window valid, so we keep shrinking.
- Removing the **only** copy (`B`) breaks the window, so we stop.

## Common mistakes to avoid

- Forgetting `(int)` in `right < (int)s.size()`. Comparing signed and unsigned numbers can cause problems.
- Using `>=` instead of `==` in the MATCH check. With `==`, each character is counted as matched only once.
- Lowering `window_count` before the check on the left side. This makes `matched_unique` wrong.
- Forgetting to return `""` when `best_length` is still `INT_MAX`.

## Quick self-test

Cover the code and write these from memory, in order:

1. The two maps and the three integers (`required_unique`, `matched_unique`, `left`).
2. The if-condition for MATCH.
3. The if-condition for losing a match (remember: check, then lower).

If you can write these three, you can write the whole solution.