
Link: https://leetcode.com/problems/longest-substring-without-repeating-characters/

## Idea

Both versions use the same sliding window. The window is the part of the string from `windowStart` to `windowEnd`, and it never has a repeated character.

The only difference is how we store the last position of each character:

|Version|Storage|"Not seen" check|
|---|---|---|
|Hash map|`unordered_map<char, int>`|`lastSeenIndex.count(currentChar)`|
|Array|`vector<int>` of size 256|value is `-1`|

## Logic (same for both)

1. Move `windowEnd` from left to right.
2. Check if the current character was seen before.
3. If it was seen and its last position is inside the window (`>= windowStart`), move `windowStart` to one position after that last position.
4. Save the current position of the character.
5. Update the largest window length: `windowEnd - windowStart + 1`.

## Dry run: s = "abba"

| windowEnd | char | earlier position | inside window? | windowStart | window length |
| --------- | ---- | ---------------- | -------------- | ----------- | ------------- |
| 0         | a    | none             | no             | 0           | 1             |
| 1         | b    | none             | no             | 0           | 2             |
| 2         | b    | 1                | yes            | 2           | 1             |
| 3         | a    | 0                | no (0 < 2)     | 2           | 2             |

The answer is **2**.

## Version 1: Hash map with count

`count(key)` returns `1` if the key is in the map, and `0` if it is not. It is a simple way to ask "was this character seen before?"

```cpp
#include <string>
#include <unordered_map>
#include <algorithm>
using namespace std;

class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        // Hash map: character -> last position where it appeared
        unordered_map<char, int> lastSeenIndex;

        int windowStart = 0;     // left side of the current window
        int longestLength = 0;   // best answer found so far

        for (int windowEnd = 0; windowEnd < (int)s.size(); windowEnd++) {
            char currentChar = s[windowEnd];

            // count() is 1 if the character was seen before, 0 if not.
            // The second check makes sure the earlier position is inside the window.
            if (lastSeenIndex.count(currentChar) &&
                lastSeenIndex[currentChar] >= windowStart) {
                windowStart = lastSeenIndex[currentChar] + 1;
            }

            // Save the latest position of this character
            lastSeenIndex[currentChar] = windowEnd;

            // Current window length = windowEnd - windowStart + 1
            longestLength = max(longestLength, windowEnd - windowStart + 1);
        }

        return longestLength;
    }
};
```

### Important detail

Always check `count` **first**, then use `lastSeenIndex[currentChar]`. The `[]` operator on a missing key adds a new entry with value `0`. That would wrongly say the character was seen at position 0. The `&&` operator stops early when `count` is 0, so `[]` is never used on a missing key in the `if` condition.

## Version 2: Array of size 256

An array does not need `count` or `find`. We fill it with `-1`, and `-1` means "never seen". Since `-1` is always smaller than `windowStart`, the single check `>= windowStart` handles both cases.

```cpp
#include <string>
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        // lastSeenIndex[c] = last position of character c, -1 if never seen
        vector<int> lastSeenIndex(256, -1);

        int windowStart = 0;     // left side of the current window
        int longestLength = 0;   // best answer found so far

        for (int windowEnd = 0; windowEnd < (int)s.size(); windowEnd++) {
            unsigned char currentChar = s[windowEnd];

            // -1 (never seen) is always less than windowStart,
            // so this check also covers the "not seen" case
            if (lastSeenIndex[currentChar] >= windowStart) {
                windowStart = lastSeenIndex[currentChar] + 1;
            }

            // Save the latest position of this character
            lastSeenIndex[currentChar] = windowEnd;

            // Current window length = windowEnd - windowStart + 1
            longestLength = max(longestLength, windowEnd - windowStart + 1);
        }

        return longestLength;
    }
};
```

`unsigned char` is used so that the character value is never negative. A negative index would go outside the array.

## Complexity

|Version|Time|Space|
|---|---|---|
|Hash map|O(n)|O(min(n, k))|
|Array|O(n)|O(1)|

Here `n` is the length of the string and `k` is the number of different possible characters. For the array, the size 256 is fixed, so space is constant.

## Which one to use

- **Array:** fastest, because there is no hashing. Good when the characters are limited (ASCII).
- **Hash map:** more flexible. It also works for other character types, such as Unicode, without changing the size.

## Common mistake

Do not only check "was seen before". Also check `lastSeenIndex[currentChar] >= windowStart`. A character seen before but outside the window must be ignored. If you skip this, `windowStart` can move backward and the answer is wrong for "abba".