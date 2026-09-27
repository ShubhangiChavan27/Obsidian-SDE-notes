### The problem in simple words

You get a string `s`. You need to cut it into pieces (substrings) in every possible way, such that **every single piece is a palindrome** (reads the same forward and backward). Return all such ways of cutting.

Example: `s = "aab"` Answer: `[["a","a","b"], ["aa","b"]]`

Here, `"aab"` can be cut as `a | a | b` (all three pieces are palindromes), or as `aa | b` (both pieces are palindromes). It cannot be cut as `a | ab` because `"ab"` is not a palindrome.

### Why this is the same shape as Combination Sum

Just like Combination Sum, at every step you are making a choice: "How much of the remaining string should I take as my next piece?" You try one choice, go deeper, and come back to try a different length. This is backtracking again, just applied to a string instead of a list of numbers.

The three-part backtracking template is still the same:

1. Check if we are done (base case)
2. Save the answer if valid
3. Loop through choices, pick one, go deeper, then undo the choice

### The two functions

**Function 1 (the main function)**

This starts everything. It creates:

- `ans` - empty list, stores all valid ways of partitioning
- `currentPartition` - empty list, holds the pieces of the partition we are currently building

Then it calls the helper function once, starting at index 0, and returns `ans`.

**Function 2 (the helper function)**

It takes:

- `s` - the original string
- `ans` - the list where we save correct partitions
- `currentPartition` - the pieces we have chosen so far
- `start` - the index in `s` from which we still need to cut pieces

### Step by step logic of the helper function

**Step 1: Check if we reached the end of the string**

```
if (start == s.length()) {
    ans.add(new list from currentPartition);
    return;
}
```

If `start` has reached the end of the string, it means we successfully cut the whole string into palindrome pieces. So we save a copy of `currentPartition` into `ans`.

This is different from Combination Sum, where we checked `remain == 0`. Here, instead of a number reaching zero, we check that we have used up the whole string.

**Step 2: Try every possible next piece**

```
for (int end = start; end < s.length(); end++) {
    String piece = s.substring(start, end + 1);

    if (isPalindrome(piece)) {
        currentPartition.add(piece);
        helper(s, ans, currentPartition, end + 1);
        currentPartition.remove(currentPartition.size() - 1);
    }
}
```

Let's go through this slowly:

1. `end` moves from `start` to the last index of the string. Each value of `end` gives us a candidate piece: `s.substring(start, end + 1)`, which is the piece starting at `start` and ending at `end`.
2. `isPalindrome(piece)` checks if this piece reads the same forward and backward. If it is not a palindrome, we simply skip it (there's no `continue` needed here, we just don't enter the `if` block).
3. If it **is** a palindrome, we add it to `currentPartition`, then call the helper again, but now starting from `end + 1` (right after the piece we just took).
4. After that recursive call finishes exploring everything from that choice, we remove the last piece we added. This is the same "undo" idea from Combination Sum - `currentPartition` is shared across all calls, so we must clean up before trying a different piece length.

### Why do we only check "is this piece a palindrome" instead of checking `remain < 0` like before?

In Combination Sum, a wrong choice showed up as `remain` going negative, which we detected **after** making the choice. Here, we can check whether a choice is valid **before** making it, using `isPalindrome()`. This is why there is no separate "invalid path" case like `remain < 0` - we simply never step into a bad path at all, because we test the piece first.

### A small trace to see it in action

`s = "aab"`

```
helper(currentPartition=[], start=0)
  end=0: piece = "a" (indices 0 to 0), isPalindrome("a") = true
    currentPartition = ["a"]
    helper(currentPartition=["a"], start=1)
      end=1: piece = "a" (indices 1 to 1), isPalindrome("a") = true
        currentPartition = ["a","a"]
        helper(currentPartition=["a","a"], start=2)
          end=2: piece = "b" (indices 2 to 2), isPalindrome("b") = true
            currentPartition = ["a","a","b"]
            helper(currentPartition=["a","a","b"], start=3)
              start == s.length() (3 == 3) -> ans.add(["a","a","b"])   FOUND!
            currentPartition.remove last -> back to ["a","a"]
        (loop ends, this call returns)
      currentPartition.remove last -> back to ["a"]
      end=2: piece = "ab" (indices 1 to 2), isPalindrome("ab") = false -> skip
    (loop ends, this call returns)
  currentPartition.remove last -> back to []
  end=1: piece = "aa" (indices 0 to 1), isPalindrome("aa") = true
    currentPartition = ["aa"]
    helper(currentPartition=["aa"], start=2)
      end=2: piece = "b" (indices 2 to 2), isPalindrome("b") = true
        currentPartition = ["aa","b"]
        helper(currentPartition=["aa","b"], start=3)
          start == s.length() (3 == 3) -> ans.add(["aa","b"])   FOUND!
        currentPartition.remove last -> back to ["aa"]
    (loop ends, this call returns)
  currentPartition.remove last -> back to []
  end=2: piece = "aab" (indices 0 to 2), isPalindrome("aab") = false -> skip

Final ans = [["a","a","b"], ["aa","b"]]
```

This matches the expected output exactly.

### Full code with comments

```cpp
class Solution {
public:
    vector<vector<string>> partition(string s) {
        vector<vector<string>> ans;          // stores all valid palindrome partitions
        vector<string> currentPartition;     // the pieces we have chosen so far
        helper(s, ans, currentPartition, 0);
        return ans;
    }

private:
    // checks if a string reads the same forward and backward
    bool isPalindrome(const string& piece) {
        int left = 0, right = piece.length() - 1;
        while (left < right) {
            if (piece[left] != piece[right]) {
                return false;
            }
            left++;
            right--;
        }
        return true;
    }

    void helper(string& s, vector<vector<string>>& ans,
                vector<string>& currentPartition, int start) {

        // base case: we have used up the entire string,
        // so the pieces collected so far form one valid partition
        if (start == s.length()) {
            ans.push_back(currentPartition);
            return;
        }

        // try every possible next piece, starting right after "start"
        for (int end = start; end < s.length(); end++) {
            string piece = s.substr(start, end - start + 1); // piece from start to end

            // only go deeper if this piece is a valid palindrome
            if (isPalindrome(piece)) {
                currentPartition.push_back(piece);          // choose this piece
                helper(s, ans, currentPartition, end + 1);       // continue cutting after this piece
                currentPartition.pop_back();                     // undo the choice before trying a longer piece
            }
        }
    }
};
```

### Comparing this to Combination Sum, side by side

|Combination Sum (39/40)|Palindrome Partitioning (131)|
|---|---|
|Choices are numbers from a list|Choices are pieces cut from a string|
|Base case: `remain == 0`|Base case: `start == s.length()`|
|Invalid path detected after the fact: `remain < 0`|Invalid choice detected before the fact: `isPalindrome()` check|
|`currentCombination.pop_back()` undoes a chosen number|`currentPartition.pop_back()` undoes a chosen piece|

### Key things to remember

- `start` tells us where the next piece must begin
- The base case is reached when `start` reaches the end of the string, meaning the whole string has been cut up
- We only step into a recursive call when the current piece is already confirmed to be a palindrome
- `pop_back()` after the recursive call removes the piece we tried, so the next piece length can be tried cleanly

If any part of the trace or the `isPalindrome` check is still unclear, tell me which part and I will go deeper into just that.