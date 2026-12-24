## Question

You are given an array of characters `letters` that is sorted in non-decreasing order, and a character `target`. There are at least two different characters in `letters`. Return the smallest character in `letters` that is lexicographically greater than `target`. If such a character does not exist, return the first character in `letters`.

Example 1:

```
Input: letters = ["c","f","j"], target = "a"
Output: "c"
Explanation: The smallest character that is lexicographically greater than 'a' in letters is 'c'.
```

Example 2:

```
Input: letters = ["c","f","j"], target = "c"
Output: "f"
Explanation: The smallest character that is lexicographically greater than 'c' in letters is 'f'.
```

My first attempt:

```cpp
class Solution {
public:
    char nextGreatestLetter(vector<char>& letters, char target) {
        char answer;
        int n = letters.size();
        char low= letters[0];
        char high= letters[n-1];

        while(low<=high){
            char mid = low + (high-low)/2;
            if(mid>=target) answer=mid;
            else if()
            else low= mid + 1;
        }

        return answer;
    }
};
```

---

## Mistakes in my first attempt

1. **`low` and `high` were characters, not indexes.** ==Binary search moves over positions in the array, so `low` and `high` must be `int` indexes==: `low = 0`, `high = n - 1`.
2. **Empty `else if()` is a syntax error.** A condition cannot be empty. Only one `if` and one `else` are needed.
3. **Used `>=` instead of `>`.** The question asks for a letter _strictly greater_ than `target`. An equal letter is not allowed.
4. **`answer` had no starting value.** If no letter is greater than `target`, we must return `letters[0]`. So the starting answer is index 0.

---
## Logic

- The array is sorted, so we can use binary search. This gives O(log n) time.
- We are looking for the **first position** where `letters[mid] > target`.
- Keep an `answerIndex`, starting at 0. This handles the wrap-around case (no letter is greater than `target`).
- At each step:
    - If `letters[mid] > target`: `mid` is a possible answer. Save it, then search the left half for a smaller valid letter (`high = mid - 1`).
    - Otherwise (`letters[mid] <= target`): the answer must be on the right side (`low = mid + 1`).
- When the loop ends, `answerIndex` holds the answer.

---
## Code

```cpp
class Solution {
public:
    char nextGreatestLetter(vector<char>& letters, char target) {
        int n = letters.size();
        int low = 0;            // start index of the search range
        int high = n - 1;       // end index of the search range
        int answerIndex = 0;    // default: first letter (wrap-around case)

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (letters[mid] > target) {
            // mid is a valid answer, but a smaller valid one may be on the left
                answerIndex = mid;
                high = mid - 1;
            } else {
                // letters[mid] is smaller than or equal to target, so go right
                low = mid + 1;
            }
        }

        return letters[answerIndex];
    }
};
```

---

## Dry run 1

Input: `letters = ["c","f","j"]`, `target = 'c'`

|Step|low|high|mid|letters[mid]|letters[mid] > 'c' ?|Action|answerIndex|
|---|---|---|---|---|---|---|---|
|1|0|2|1|f|Yes|answerIndex = 1, high = 0|1|
|2|0|0|0|c|No (equal)|low = 1|1|
|3|1|0|-|-|loop stops|-|1|

Return `letters[1]` = `"f"`. Correct.

## Dry run 2 (wrap-around case)

Input: `letters = ["c","f","j"]`, `target = 'j'`

|Step|low|high|mid|letters[mid]|letters[mid] > 'j' ?|Action|answerIndex|
|---|---|---|---|---|---|---|---|
|1|0|2|1|f|No|low = 2|0|
|2|2|2|2|j|No|low = 3|0|
|3|3|2|-|-|loop stops|-|0|

No letter is greater than `j`, so `answerIndex` stays 0. Return `letters[0]` = `"c"`. Correct.

---

## Complexity

- Time: O(log n), because the search range is halved at each step.
- Space: O(1).

## Key takeaway

For "first element greater than X" in a sorted array: save `mid` when the condition is true and move left; otherwise move right. Always use **indexes** for `low` and `high`.