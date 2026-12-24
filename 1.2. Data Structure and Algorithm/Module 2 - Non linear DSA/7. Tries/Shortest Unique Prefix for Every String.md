## Problem

Given an array of strings `arr[]`, find the shortest prefix of each string that identifies it uniquely among all strings in the array. A prefix is unique if it is not a prefix of any other string in the array.

Note: No string in the array is a prefix of another string.

### Example 1

```
Input: arr[] = ["zebra", "dog", "duck", "dove"]
Output: ["z", "dog", "du", "dov"]
Explanation: z => zebra, dog => dog, duck => du, dove => dov
```

### Example 2

```
Input: arr[] = ["geeksgeeks", "geeksquiz", "geeksforgeeks"]
Output: ["geeksg", "geeksq", "geeksf"]
Explanation: geeksgeeks => geeksg, geeksquiz => geeksq, geeksforgeeks => geeksf
```

## Logic Explanation

We use a **Trie** (prefix tree). Each node stores a number, `passCount`. It tells us how many words go through that node.

1. **Build the Trie.** Insert every word. While moving down the Trie, increase `passCount` of each node we visit.
2. **Find the prefix for each word.** Walk down the Trie again along the word. Add each character to a prefix string.
3. **Stop at the first node with `passCount == 1`.** This means only one word passes through this node, so the prefix built so far belongs to this word only. It is the shortest unique prefix.
4. Because no word is a prefix of another word, every word is guaranteed to reach a node with `passCount == 1` (at the latest, at its last character).

Why this works: a node with `passCount > 1` is shared by several words, so the prefix up to that node is not unique. The first node with `passCount == 1` is where the word separates from all the others.

## Complexity

- **Time:** O(L), where L is the total number of characters in all words. Each character is visited once when building and once when searching.
- **Space:** O(L) for the Trie nodes in the worst case.

## Code (C++)

```cpp
class Solution {
private:
    // One node of the Trie
    struct TrieNode {
        TrieNode* children[26];   // one child for each letter a-z
        int passCount;            // how many words pass through this node

        TrieNode() {
            passCount = 0;
            for (int i = 0; i < 26; i++) {
                children[i] = nullptr;
            }
        }
    };

    // Insert a word and increase passCount along its path
    void insertWord(TrieNode* root, const string& word) {
        TrieNode* current = root;
        for (char ch : word) {
            int index = ch - 'a';
            if (current->children[index] == nullptr) {
                current->children[index] = new TrieNode();
            }
            current = current->children[index];
            current->passCount++;          // one more word uses this node
        }
    }

    // Find the shortest unique prefix of one word
    string findUniquePrefix(TrieNode* root, const string& word) {
        TrieNode* current = root;
        string prefix = "";
        for (char ch : word) {
            int index = ch - 'a';
            current = current->children[index];
            prefix += ch;                  // extend the prefix by one letter
            if (current->passCount == 1) { // only this word uses this node
                break;                     // prefix is now unique
            }
        }
        return prefix;
    }

    // Free the memory used by the Trie
    void deleteTrie(TrieNode* node) {
        if (node == nullptr) return;
        for (int i = 0; i < 26; i++) {
            deleteTrie(node->children[i]);
        }
        delete node;
    }

public:
    vector<string> findPrefixes(vector<string>& arr) {
        TrieNode* root = new TrieNode();

        // Step 1: build the Trie from all words
        for (const string& word : arr) {
            insertWord(root, word);
        }

        // Step 2: find the unique prefix of each word
        vector<string> result;
        for (const string& word : arr) {
            result.push_back(findUniquePrefix(root, word));
        }

        deleteTrie(root);
        return result;
    }
};
```

## Dry Run

**Input:** `arr = ["zebra", "dog", "duck", "dove"]`

### Step 1: Build the Trie

After inserting all words, the `passCount` values are:

```
root
 ├── z (1)
 │    └── e (1) -> b (1) -> r (1) -> a (1)
 └── d (3)
      ├── o (2)
      │    ├── g (1)
      │    └── v (1) -> e (1)
      └── u (1)
           └── c (1) -> k (1)
```

The number in brackets is `passCount`. For example, `d (3)` means three words (dog, duck, dove) start with `d`.

### Step 2: Find the prefix of each word

|Word|Letter read|prefix so far|passCount of node|Unique?|
|---|---|---|---|---|
|zebra|z|z|1|Yes, stop|
|dog|d|d|3|No|
|dog|o|do|2|No|
|dog|g|dog|1|Yes, stop|
|duck|d|d|3|No|
|duck|u|du|1|Yes, stop|
|dove|d|d|3|No|
|dove|o|do|2|No|
|dove|v|dov|1|Yes, stop|

**Output:** `["z", "dog", "du", "dov"]`

## Key Points

- `passCount == 1` is the signal that the prefix is unique.
- The condition "no word is a prefix of another" guarantees every word finds a unique prefix. Without it, a word like `"do"` next to `"dog"` would never reach `passCount == 1`.
- The code assumes lowercase letters `a-z`. For other characters, use a larger children array or an `unordered_map`.
- A simple alternative is to compare every pair of words, but that takes O(n² × m) time. The Trie is much faster.