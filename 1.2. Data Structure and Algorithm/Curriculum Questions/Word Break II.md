## 1. Problem Statement

- You get a string `s` and a dictionary `wordDict`.
- Insert spaces into `s` so that **every word in the sentence is in the dictionary**.
- A dictionary word can be **reused** any number of times.
- Return **all** valid sentences, in any order. If none exist, return an empty list.
- Constraints: `s.length ≤ 20`, each word length ≤ 10, and the answer has at most 10 sentences.

## 2. Input

- `s`: the string to split.
- `wordDict`: the list of allowed words.

Example: `s = "catsanddog"`, `wordDict = ["cat","cats","and","sand","dog"]`

## 3. Output

- A `vector<string>` of sentences with single spaces between the words.

Example output: `["cats and dog", "cat sand dog"]`

## 4. Pattern

**Backtracking + Memoization (top-down DP on the starting index).**

- We make a choice at each position: which word starts here?
- The remaining problem, "all sentences for `s[start..]`", is the same shape as the original but smaller.
- The same suffix gets reached through different paths (`cat`+`sand` and `cats`+`and` both land at index 7), so we cache the result.
- **Related patterns:** Word Break I (DP), Palindrome Partitioning (backtracking on cuts), Trie (to speed up the dictionary lookup).

## 5. Logic

**Key observation:** the answer for a suffix of `s` does not depend on how we reached it.

- Whenever you read "split a string into valid pieces and list all ways", think: _"At index `start`, try every prefix that is a word, then solve the rest."_
- Once you define `solve(start)` = all sentences for `s[start..n-1]`, the problem becomes easy.
- If `solve(start)` is called twice, the second call can reuse the first answer.

## 6. Data Structures

|Structure|Why|
|---|---|
|`unordered_set<string> dict`|O(1) average check of "is this substring a word?"|
|`unordered_map<int, vector<string>> memo`|Stores all sentences for each start index so they are never recomputed|
|`vector<string> result`|Collects sentences at each level|
|Recursion stack|Depth at most `n`|

STL functions used:

- `s.substr(pos, len)` returns the substring starting at `pos` with length `len`.
- `set.count(x)` returns 1 if `x` exists, else 0.
- `map.count(key)` checks whether the key is already stored.

## 7. Hints to Solve

- **Hint 1 (observe):** Any valid sentence starts with some dictionary word that is a prefix of `s`.
- **Hint 2 (direction):** Pick that first word, then you are left with the same problem on a shorter string.
- **Hint 3 (pattern or data structure):** Use recursion on the start index. A hash set makes the word check fast.
- **Hint 4 (key observation):** Different first-word choices can lead to the same remaining suffix. Cache the answer per start index.

## 8. Approach on Paper

1. Write `s = "catsanddog"` with indices under each letter.
2. At index 0, which prefixes are words? `cat` and `cats`.
3. Draw a tree: each branch is a word, and each node is the index where the next word starts.
4. A path that reaches index `n` (the end) is a full valid sentence.
5. Notice that two branches can reach the same node. The sub-tree below that node would be rebuilt identically, which is wasted work. Store it.
6. **Why optimised:** plain backtracking may recompute the same suffix many times, and memoization computes each suffix only once.

## 9. Logic – Step by Step

`solve(start)` returns all sentences made from `s[start..]`.

1. **Memo check:** if `start` is already in `memo`, return it.
2. **Base case:** if `start == n`, return `[""]`. This is a list holding one empty sentence, meaning "we successfully used up the whole string".
3. **Try every end:** for `end` from `start+1` to `n`, take `word = s.substr(start, end-start)`.
4. **If `word` is in the dictionary:**
    - Get `rest = solve(end)`.
    - For each sentence in `rest`: if it is empty, the sentence is just `word`. Otherwise it is `word + " " + sentence`.
5. **Save and return:** `memo[start] = result`.

**Why the empty-string trick?** It avoids a trailing space. If `rest` is `[""]`, we append only `word`.

**Why it works (invariant):** `memo[i]` always holds exactly _all_ valid sentences of the suffix starting at `i`. An empty list means "this suffix cannot be broken", which is also cached so dead ends are never explored twice.

## 10. Memorisation Steps

1. **Observation:** the first word must be a prefix. Try all prefixes.
2. **Function:** `solve(start)` returns a list of sentences for the suffix.
3. **Base:** `start == n` returns `[""]`.
4. **Loop:** grow `end`, check the word in the set, recurse on `end`.
5. **Join:** `word` if the rest is empty, else `word + " " + rest`.
6. **Cache:** `memo[start] = result` (cache even empty results).

## 11. Common Mistakes

|Mistake|How to avoid it|
|---|---|
|Returning `{}` instead of `{""}` in the base case|`{}` means "no way", `{""}` means "one way: nothing left". Mixing them kills every answer.|
|Trailing or leading space in sentences|Use the `if (sentence.empty())` check|
|Loop `end < n` instead of `end <= n`|The last word must be able to end at index `n`, so use `end <= n`|
|`substr(start, end)` instead of `substr(start, end - start)`|The second argument is **length**, not end index|
|Not memoizing failed suffixes|Store empty vectors as well, otherwise dead ends are recomputed|
|Forgetting words can be reused|The recursion naturally allows it, so don't remove words from the set|

## 12. Code (C++)

### Optimised: Memoized Backtracking

```cpp
class Solution {
    unordered_set<string> dict;
    unordered_map<int, vector<string>> memo;
    int n, maxLen = 0;

    vector<string> solve(const string& s, int start) {
        if (memo.count(start)) return memo[start];

        vector<string> result;
        if (start == n) {
            result.push_back("");          // one valid way: nothing left
            return result;
        }

        // words are at most maxLen long, so no need to look further
        for (int end = start + 1; end <= min(n, start + maxLen); end++) {
            string word = s.substr(start, end - start);
            if (!dict.count(word)) continue;

            vector<string> rest = solve(s, end);
            for (const string& sentence : rest) {
                if (sentence.empty()) result.push_back(word);
                else result.push_back(word + " " + sentence);
            }
        }
        return memo[start] = result;
    }

public:
    vector<string> wordBreak(string s, vector<string>& wordDict) {
        n = s.size();
        for (const string& w : wordDict) {
            dict.insert(w);
            maxLen = max(maxLen, (int)w.size());
        }
        return solve(s, 0);
    }
};
```

### Simpler: Plain Backtracking (no memo)

```cpp
class Solution {
    unordered_set<string> dict;
    vector<string> result;

    void backtrack(const string& s, int start, vector<string>& path) {
        int n = s.size();
        if (start == n) {
            string sentence;
            for (int i = 0; i < (int)path.size(); i++) {
                if (i) sentence += " ";
                sentence += path[i];
            }
            result.push_back(sentence);
            return;
        }
        for (int end = start + 1; end <= n; end++) {
            string word = s.substr(start, end - start);
            if (dict.count(word)) {
                path.push_back(word);
                backtrack(s, end, path);
                path.pop_back();           // undo the choice
            }
        }
    }

public:
    vector<string> wordBreak(string s, vector<string>& wordDict) {
        dict = unordered_set<string>(wordDict.begin(), wordDict.end());
        vector<string> path;
        backtrack(s, 0, path);
        return result;
    }
};
```

## 13. Complexity Analysis

|Approach|Time|Space|
|---|---|---|
|Memoized|O(n · L² + total output size), where L = max word length|O(n · total sentences) for the memo, O(n) stack|
|Plain backtracking|Exponential in the worst case (e.g. `"aaaa..."` with `a, aa, aaa...`)|O(n) stack plus output|

- **Memoized:** there are `n+1` states. Each tries up to `L` ends, and each `substr` plus hash costs O(L). Building the sentences adds the cost of the output size.
- **Plain:** every possible split path is explored, even ones that lead nowhere.

For this problem's small constraints (`n ≤ 20`, ≤ 10 answers), both pass, but the memoized version is what interviewers want.

## 14. Dry Run

`s = "catsanddog"`, `dict = {cat, cats, and, sand, dog}`, `maxLen = 4`

Indices: `c0 a1 t2 s3 a4 n5 d6 d7 o8 g9`, `n = 10`

|Call|Prefix tried|Word?|Action|Result stored|
|---|---|---|---|---|
|solve(0)|`c`, `ca`|No|skip||
|solve(0)|`cat`|Yes|call solve(3)||
|solve(3)|`s`, `sa`, `san`|No|skip||
|solve(3)|`sand`|Yes|call solve(7)||
|solve(7)|`d`, `do`|No|skip||
|solve(7)|`dog`|Yes|call solve(10) → `[""]`|memo[7] = `["dog"]`|
|solve(3)|back: `sand` + `dog`||add `"sand dog"`|memo[3] = `["sand dog"]`|
|solve(0)|back: `cat` + `sand dog`||add `"cat sand dog"`||
|solve(0)|`cats`|Yes|call solve(4)||
|solve(4)|`a`, `an`|No|skip||
|solve(4)|`and`|Yes|call solve(7), **memo hit** `["dog"]`|memo[4] = `["and dog"]`|
|solve(0)|back: `cats` + `and dog`||add `"cats and dog"`||
|solve(0)|`catsa`... (beyond maxLen)||stop|memo[0] done|

**Final result:** `["cat sand dog", "cats and dog"]`

Notice that `solve(7)` was computed once and reused. Without the memo, `"dog"` would be solved twice.

**Dead-end example (Example 3, `"catsandog"`):** `solve(7)` is for `"og"`. Nothing matches, so it returns `[]` and caches it. Every path through it fails, and the final answer is `[]`.

## 15. Possible Interview Questions

|Question|Short answer|
|---|---|
|Another approach?|Bottom-up DP storing sentences per index, or plain backtracking (slower).|
|How to optimise further?|First run Word Break I (boolean DP). If `s` can't be broken, return `[]` immediately, which avoids exponential work on impossible inputs.|
|Why an `unordered_set`?|O(1) average lookup instead of scanning 1000 words.|
|Could a Trie help?|Yes. Walk the trie character by character from `start` and stop as soon as no word has that prefix.|
|Empty input?|Constraints say length ≥ 1. If empty, the base case returns `[""]`.|
|Duplicates in the dictionary?|A set removes them. The problem says words are unique anyway.|
|Why `maxLen` in the loop?|No word is longer than `maxLen`, so longer substrings can never match.|
|What if the number of answers were huge?|Output size itself is exponential, so no algorithm can beat that. Memo helps only with repeated work.|

## 16. What Is the Interviewer Testing?

- Whether you can spot that **"return all ways" is a backtracking problem, and overlapping sub-problems make it a memoization problem**.
- Whether you can **evolve** plain recursion into memoized recursion.
- Whether you handle **base cases and string building** cleanly (the `""` trick, no extra spaces).
- Beyond working code, they expect you to:
    - Explain _why_ the memo is correct (suffix answers are independent of the path).
    - Discuss the worst-case complexity honestly.
    - Mention the Word Break I pruning or the Trie as improvements.

## 17. Pattern Recognition & Related Problems

**Clues in the statement:**

- "Split / partition a string into valid pieces"
- "Return **all** possible ways"
- "Words can be reused" suggests the same set of choices at every step
- Small `n` suggests backtracking is acceptable

**Use this approach when:** the answer at a position depends only on the remaining part of the input, and you must list all combinations.

**Related LeetCode problems:**

1. **139. Word Break**: the yes/no version (pure DP).
2. **131. Palindrome Partitioning**: backtracking on cut positions.
3. **93. Restore IP Addresses**: partition a string with validity checks.
4. **472. Concatenated Words**: word break plus a dictionary built from the same list.
5. **282. Expression Add Operators**: backtracking on split points with operator choices.

If you'd like, send the next problem and I'll write it up in this same format.