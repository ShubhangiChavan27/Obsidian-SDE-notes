LC 17
## Problem Statement

Given a string containing digits from `2` to `9`, return all the letter combinations that the number could represent, based on the old phone keypad mapping (like the one used for texting).

The mapping is:

|Digit|Letters|
|---|---|
|2|a, b, c|
|3|d, e, f|
|4|g, h, i|
|5|j, k, l|
|6|m, n, o|
|7|p, q, r, s|
|8|t, u, v|
|9|w, x, y, z|

Example: input `"23"` gives `ad, ae, af, bd, be, bf, cd, ce, cf`.

## Logic Explanation

This is a backtracking problem. Backtracking means we build a solution one step at a time, and when we reach a complete solution, we save it and go back to try other choices.

Here is the idea, step by step:

1. Each digit in the input string maps to a set of letters (for example, digit `2` maps to `a`, `b`, `c`).
2. We build one combination at a time by picking one letter for the first digit, then one letter for the second digit, and so on.
3. We use a helper function that keeps track of:
    - The current position in the digit string (which digit we are working on).
    - The combination built so far.
4. If the current position reaches the end of the digit string, it means we have picked one letter for every digit, so the combination is complete. We save it to our answer list.
5. If the combination is not complete, we look at the letters for the current digit. For each letter, we add it to our combination, then call the helper function again for the next digit. After that call returns, we remove the letter we added (this step is called "backtracking") so we can try the next letter in the same position.
6. This process explores every possible combination, similar to trying every branch of a tree.

A simple way to picture it: think of a tree where each level represents one digit, and each branch at that level represents one possible letter for that digit. We are visiting every path from the root to a leaf of this tree.

## Dry Run

Let us dry run with input `digits = "23"`.

Mapping used: `2 -> "abc"`, `3 -> "def"`

```
helper(digits, answer, temp, start=0)
temp = ""

start = 0, digit = '2', letters = "abc"
  pick 'a' -> temp = "a"
    helper(start=1)
      digit = '3', letters = "def"
      pick 'd' -> temp = "ad"
        helper(start=2) -> start == digits.size() -> save "ad"
      remove 'd' -> temp = "a"
      pick 'e' -> temp = "ae"
        helper(start=2) -> save "ae"
      remove 'e' -> temp = "a"
      pick 'f' -> temp = "af"
        helper(start=2) -> save "af"
      remove 'f' -> temp = "a"
  remove 'a' -> temp = ""
  pick 'b' -> temp = "b"
    helper(start=1)
      pick 'd' -> save "bd"
      pick 'e' -> save "be"
      pick 'f' -> save "bf"
  remove 'b' -> temp = ""
  pick 'c' -> temp = "c"
    helper(start=1)
      pick 'd' -> save "cd"
      pick 'e' -> save "ce"
      pick 'f' -> save "cf"
```

Final answer: `["ad", "ae", "af", "bd", "be", "bf", "cd", "ce", "cf"]`

Notice the pattern: for every letter of the first digit, we try every letter of the second digit before moving to the next letter of the first digit.

## C++ Code

This version uses a `vector<string>` for the keypad mapping instead of a map, indexed directly by digit value.

```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

class Solution {
public:
    // helper function: builds combinations one digit at a time
    void helper(const string& digits,
                vector<string>& answer,
                string& temp,
                int start,
                vector<string>& keypad) {

        // base case: we have picked a letter for every digit
        if (start == digits.size()) {
            answer.push_back(temp);
            return;
        }

        // convert the current digit character to an index (0-9)
        int digitIndex = digits[start] - '0';

        // get the letters available for the current digit
        string letters = keypad[digitIndex];

        // try each letter one by one
        for (int i = 0; i < letters.size(); i++) {
            temp.push_back(letters[i]);           // choose this letter
            helper(digits, answer, temp, start + 1, keypad); // move to next digit
            temp.pop_back();                      // undo the choice (backtrack)
        }
    }

    vector<string> letterCombinations(string digits) {
        vector<string> answer;

        // empty input means no combinations
        if (digits.empty()) {
            return answer;
        }

        // phone keypad mapping, indexed by digit (0 to 9)
        // index 0 and 1 are left empty since they map to no letters
        vector<string> keypad = {
            "",     // 0
            "",     // 1
            "abc",  // 2
            "def",  // 3
            "ghi",  // 4
            "jkl",  // 5
            "mno",  // 6
            "pqrs", // 7
            "tuv",  // 8
            "wxyz"  // 9
        };

        string temp = "";
        helper(digits, answer, temp, 0, keypad);
        return answer;
    }
};

int main() {
    Solution solution;
    string digits = "23";

    vector<string> result = solution.letterCombinations(digits);

    cout << "Combinations for \"" << digits << "\":" << endl;
    for (const string& combination : result) {
        cout << combination << endl;
    }

    return 0;
}
```

### Notes on the code

- `keypad` is a `vector<string>` of size 10, one slot per digit `0` to `9`. This matches the `mappy` array style shown in the whiteboard photo, rather than using a hash map.
- `digitIndex = digits[start] - '0'` converts a digit character (like `'2'`) into its integer value (`2`), which is then used to look up `keypad[digitIndex]` directly.
- Slots `0` and `1` are left as empty strings since those digits have no letters on a standard phone keypad; the loop over an empty string simply does nothing, so it is safe.
- `temp` is the combination being built right now. It is passed by reference so the same string is shared across all recursive calls, and changed in place.
- `start` tracks which digit we are currently working on. When `start` equals `digits.size()`, every digit has a letter assigned, so the combination is complete.
- The `push_back` / `pop_back` pair on `temp` is the core of backtracking: add a letter, explore further, then remove it before trying the next option.

## Complexity

- **Time Complexity:** O(4^n × n), where `n` is the number of digits. In the worst case, digits `7` and `9` each have 4 letters, and building each string takes O(n) time.
- **Space Complexity:** O(n) for the recursion depth and the `temp` string, not counting the space used to store the answer.