## What is a Trie?

A trie (pronounced "try") is a tree that stores a set of strings. Each **edge** is one character, and each **path** from the root is a prefix. Words that share the same beginning share the same path.

Because of this, a trie can answer questions about **prefixes** very fast. It is also called a **prefix tree** or **digital tree**.

### Example

Words stored: `cat`, `car`, `cow`, `dog`

```
root
 +-- c
 |    +-- a
 |    |    +-- t (end)
 |    |    +-- r (end)
 |    +-- o
 |         +-- w (end)
 +-- d
      +-- o
           +-- g (end)
```

- The prefix `c` is stored once, although 3 words use it.
- The prefix `ca` is stored once, although 2 words use it.
- "(end)" means a word finishes at that node.

## Why do we need an end marker?

The path `c -> a` exists in the trie, but `ca` is **not a word** here. Only `cat` and `car` are words. So each node keeps a flag `isEndOfWord`. Without it, we cannot tell a word from a prefix.

## Node structure

Each node has:

1. `children`: one pointer for each possible character (26 for lowercase letters). A pointer is null if that letter does not continue here.
2. `isEndOfWord`: true if a word ends at this node.

The letter itself is not stored in the node. It is the **index** of the pointer. Index 0 is `a`, index 1 is `b`, and so on. The index is found with `letter - 'a'`.



## Basic operations

|Operation|What it does|Time|
|---|---|---|
|insert(word)|Adds a word|O(L)|
|search(word)|Is this exact word stored?|O(L)|
|startsWith(prefix)|Does any word begin with this prefix?|O(L)|
|erase(word)|Removes a word|O(L)|
|autocomplete(prefix)|Lists all words with this prefix|O(L + size of that subtree)|

Here `L` is the length of the word. The time does **not** depend on how many words are stored.

### Logic of each operation

**Insert**

1. Start at the root.
2. For each letter, check if the child exists. If not, create it.
3. Move to the child.
4. After the last letter, mark `isEndOfWord = true`.

**Search**

1. Walk the letters from the root.
2. If a child is missing, return false.
3. At the end, return true only if `isEndOfWord` is true.

**startsWith**

- Same walk as search, but at the end return true if the node exists. No end marker is needed.

The only difference between `search` and `startsWith` is the last check.

## Code: basic Trie

```cpp
class TrieNode {
public:
    TrieNode* children[26];     // one pointer for each letter a to z
    bool isEndOfWord;           // true if a word ends at this node

    TrieNode() {
        isEndOfWord = false;
        for (int i = 0; i < 26; i++) {
            children[i] = nullptr;          // no child at the start
        }
    }
};

class Trie {
private:
    TrieNode* root;

    // walks the text from the root, returns the last node, or null if the path breaks
    TrieNode* findNode(const string& text) {
        TrieNode* current = root;
        for (char letter : text) {
            int index = letter - 'a';
            if (current->children[index] == nullptr) {
                return nullptr;             // path does not exist
            }
            current = current->children[index];
        }
        return current;
    }

public:
    Trie() {
        root = new TrieNode();              // the root holds no letter
    }

    // adds a word to the trie
    void insert(const string& word) {
        TrieNode* current = root;
        for (char letter : word) {
            int index = letter - 'a';
            if (current->children[index] == nullptr) {
                current->children[index] = new TrieNode();   // create the missing node
            }
            current = current->children[index];
        }
        current->isEndOfWord = true;        // a word ends here
    }

    // true only if the exact word is stored
    bool search(const string& word) {
        TrieNode* node = findNode(word);
        return node != nullptr && node->isEndOfWord;
    }

    // true if any stored word starts with this prefix
    bool startsWith(const string& prefix) {
        return findNode(prefix) != nullptr;
    }
};
```

## Dry run

Insert these words in order: `cat`, `car`, `cow`, `dog`.

|Insert|Steps|New nodes created|
|---|---|---|
|cat|root has no `c`, create it. `c` has no `a`, create it. `a` has no `t`, create it. Mark `t` as end.|3|
|car|`c` exists, `a` exists. `a` has no `r`, create it. Mark `r` as end.|1|
|cow|`c` exists. `c` has no `o`, create it. `o` has no `w`, create it. Mark `w` as end.|2|
|dog|root has no `d`, create it. Then create `o` and `g`. Mark `g` as end.|3|

Total nodes (without the root): 9. The words have 12 letters in total, but the shared prefixes saved 3 nodes.

Now the queries:

|Query|Walk|Result|
|---|---|---|
|search("car")|c, a, r all exist. `r` is marked end.|true|
|search("ca")|c, a exist. `a` is **not** marked end.|false|
|startsWith("ca")|c, a exist. The node exists.|true|
|search("cab")|c, a exist. `a` has no child `b`.|false|
|search("cows")|c, o, w exist. `w` has no child `s`.|false|
|startsWith("d")|d exists.|true|

## Extended version: counts and delete

A common version (LeetCode "Implement Trie II") needs these operations:

- count how many times a word is stored,
- count how many words start with a prefix,
- erase a word.

For this, each node keeps two counters.

```cpp
class TrieNode {
public:
    TrieNode* children[26];
    int wordsEndingHere;        // how many words end at this node
    int wordsPassingThrough;    // how many words go through this node

    TrieNode() {
        wordsEndingHere = 0;
        wordsPassingThrough = 0;
        for (int i = 0; i < 26; i++) {
            children[i] = nullptr;
        }
    }
};

class Trie {
private:
    TrieNode* root;

    TrieNode* findNode(const string& text) {
        TrieNode* current = root;
        for (char letter : text) {
            int index = letter - 'a';
            if (current->children[index] == nullptr) { //never been initialised
                return nullptr;                       //means never present
            }
            current = current->children[index];
        }
        return current;
    }

public:
    Trie() {
        root = new TrieNode();
    }

    void insert(const string& word) {
        TrieNode* current = root;
        for (char letter : word) {
            int index = letter - 'a';
            if (current->children[index] == nullptr) {
                current->children[index] = new TrieNode();
            }
            current = current->children[index];
            current->wordsPassingThrough++;     // one more word uses this node
        }
        current->wordsEndingHere++;             // one more word ends here
    }

    // how many times this exact word is stored
    int countWordsEqualTo(const string& word) {
        TrieNode* node = findNode(word);
        return (node == nullptr) ? 0 : node->wordsEndingHere;
    }

    // how many stored words start with this prefix
    int countWordsStartingWith(const string& prefix) {
        TrieNode* node = findNode(prefix);
        return (node == nullptr) ? 0 : node->wordsPassingThrough;
    }

    // removes one copy of the word (the word is assumed to exist)
    void erase(const string& word) {
        TrieNode* current = root;
        for (char letter : word) {
            int index = letter - 'a';
            current = current->children[index];
            current->wordsPassingThrough--;     // one less word uses this node
        }
        current->wordsEndingHere--;             // one less word ends here
    }
};
```

This erase does not free memory. It only changes the counters, and nodes with a count of 0 are treated as absent. This is simple and fast. If memory is important, the unused nodes can be deleted while walking back up.

### Dry run: counters

Insert `cat`, `car`, `cow`.

|Node|wordsPassingThrough|wordsEndingHere|
|---|---|---|
|c|3|0|
|ca|2|0|
|cat (t)|1|1|
|car (r)|1|1|
|co|1|0|
|cow (w)|1|1|

- `countWordsStartingWith("c")` returns 3.
- `countWordsStartingWith("ca")` returns 2.
- `countWordsEqualTo("car")` returns 1.

Now `erase("car")`:

|Step|Node|Change|
|---|---|---|
|1|c|passing 3 becomes 2|
|2|ca|passing 2 becomes 1|
|3|car|passing 1 becomes 0, ending 1 becomes 0|

- `countWordsStartingWith("ca")` now returns 1 (only `cat`).
- `countWordsEqualTo("car")` now returns 0.

## Autocomplete: list all words with a prefix

Go to the node of the prefix, then do a DFS (depth first search) below it. Add these two functions to the basic Trie class.

```cpp
private:
    // DFS: collects every word below this node
    void collectWords(TrieNode* node, string& path, vector<string>& result) {
        if (node->isEndOfWord) {
            result.push_back(path);             // the path so far is a full word
        }
        for (int i = 0; i < 26; i++) {
            if (node->children[i] != nullptr) {
                path.push_back('a' + i);        // add the letter
                collectWords(node->children[i], path, result);
                path.pop_back();                // remove the letter (backtrack)
            }
        }
    }

public:
    vector<string> autocomplete(const string& prefix) {
        vector<string> result;
        TrieNode* node = findNode(prefix);
        if (node == nullptr) {
            return result;                      // no word has this prefix
        }
        string path = prefix;
        collectWords(node, path, result);
        return result;
    }
```

Because the children are visited from `a` to `z`, the words come out in **alphabetical order**.

### Dry run: autocomplete("ca") on {cat, car, cow, dog}

|Step|Node|path|Action|
|---|---|---|---|
|1|node of `ca`|"ca"|not an end, check children|
|2|child `r`|"car"|end of word, add "car"|
|3|back to `ca`, child `t`|"cat"|end of word, add "cat"|

Result: `["car", "cat"]`.

## Complexity

Here `L` is the word length, and `T` is the total number of characters in all stored words.

||Value|
|---|---|
|insert, search, startsWith, erase|O(L) time|
|Space|O(26 * T) in the worst case (the array version)|

Memory is the main weakness. Each node has 26 pointers, which is about 208 bytes on a 64-bit system. Shared prefixes reduce the number of nodes, but a trie can still use much more memory than a hash set.

Ways to reduce memory:

- Use `unordered_map<char, TrieNode*>` for children. Only existing letters take space. It is also needed when the alphabet is large (for example, all ASCII characters).
- Use a **compressed trie** (radix tree), where a chain of single-child nodes is merged into one edge.

## Trie compared with other structures

||Trie|Hash set|Sorted array or BST|
|---|---|---|---|
|Search a word|O(L)|O(L) on average|O(L log N)|
|Prefix search|O(L)|Not supported directly (scan all words)|O(L log N) to find the start|
|Words in sorted order|Yes (DFS)|No|Yes|
|Memory|High|Lower|Lower|

Use a trie when **prefix questions** are the main need. If you only check "is this word present", a hash set is simpler and uses less memory.

## Applications

|Application|How a trie helps|
|---|---|
|Autocomplete and search suggestions|Go to the node of the typed prefix, then list the words below it|
|Spell checker|Check if a word exists, or find close words by walking the trie|
|Longest common prefix of many words|Insert all words, then follow the path while a node has exactly one child and is not a word end|
|Phone directory and contact search|Show the contacts for each typed prefix|
|IP routing (longest prefix match)|Routers store network prefixes as bits, and find the longest matching one|
|Word search in a grid (Word Search II)|Store the dictionary in a trie, and stop a DFS path when no word has that prefix|
|Replace words with roots|For each word, find the shortest stored prefix|
|Maximum XOR of two numbers|Binary trie, explained below|

### Binary trie for maximum XOR

Store each number as bits, from the highest bit to the lowest. Each node has only 2 children: 0 and 1.

To find the number that gives the biggest XOR with `x`, at each bit try to go to the **opposite** bit of `x`. If that child exists, go there, because a different bit gives 1 in the XOR. Otherwise go to the same bit. This takes O(number of bits) for each number.

## Common mistakes

- Returning true in `search` without checking `isEndOfWord`. Then `search("ca")` wrongly returns true.
- Forgetting to mark `isEndOfWord` after the last letter in `insert`.
- Using `letter - 'a'` with uppercase letters or digits. This gives a wrong index and can crash. Use `unordered_map`, or a bigger array, for other characters.
- Using the same function for `search` and `startsWith` without the final end check.
- Not handling the empty prefix. `startsWith("")` returns true, because the root exists.

## Practice problems

|Problem|Idea|
|---|---|
|LeetCode 208: Implement Trie (Prefix Tree)|The basic Trie in this note|
|LeetCode 1804: Implement Trie II|The extended version with counters|
|LeetCode 211: Design Add and Search Words Data Structure|Search with `.` as a wildcard, using DFS|
|LeetCode 14: Longest Common Prefix|Walk while a node has one child|
|LeetCode 648: Replace Words|Find the shortest prefix in the trie|
|LeetCode 1268: Search Suggestions System|Autocomplete for each typed prefix|
|LeetCode 212: Word Search II|Trie with DFS on a grid|
|LeetCode 421: Maximum XOR of Two Numbers in an Array|Binary trie|

## Key points to remember

- A trie stores strings character by character. Shared prefixes share nodes.
- The end marker separates a **word** from a **prefix**.
- `search` and `startsWith` differ only in the last check.
- Insert, search, startsWith and erase all take O(L), which does not depend on the number of words.
- A counter in each node gives prefix counts and easy delete.
- Autocomplete is "go to the prefix node, then DFS".
- The weakness is memory. Use `unordered_map` or a compressed trie to reduce it.