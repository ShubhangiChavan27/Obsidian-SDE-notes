# What the drawing shows

The teacher is drawing how a trie is stored in memory. The words are Dog, Dock, Duck, Dove. This is the same trie from my note. Only the names are different.

|In the drawing|In my note|
|---|---|
|`Node arr[26]`|`TrieNode* children[26]`|
|`boolean endOfWord` or `eow`|`isEndOfWord`|

## 1. What is one box?

Each box is **one node**. It has two parts:

- The long rectangle of small cells is the **array of 26 slots**, one slot for each letter a to z.
- The `eow = false` part is the **flag** that says if a word ends at this node.

## 2. What do the numbers `0 1 2 3` and `a b c d` mean?

They show which slot belongs to which letter:

|Letter|a|b|c|d|...|g|...|k|o|
|---|---|---|---|---|---|---|---|---|---|
|Slot|0|1|2|3|...|6|...|10|14|

The formula is `letter - 'a'`. So `d` uses slot 3. That is why the red arrow and the number 3 are at the 4th cell of the root.

## 3. The root

At the start, the root has all 26 slots as NULL, and `eow = false`. The root does not store any letter.

## 4. Inserting "dog", step by step

1. The first letter is `d`, which is slot 3 of the root. It is NULL, so we **create a new node** and put its address in slot 3. This is the arrow going down from slot 3. We move to the new node.
2. This new node means "d". Its `eow` is false, because `d` alone is not a word.
3. The next letter is `o`. In this node, slot 14 is NULL, so we create another node and move to it.
4. The last letter is `g`. We create a node and move to it. Now the word is finished, so we set `isEndOfWord = true`. This is the circled `g` in the drawing.

```
root --(d)--> node --(o)--> node --(g)--> node (isEndOfWord = true)
```

## 5. The most important idea

**The letter is not stored inside the node.** The letter is the slot that you used to reach the node. The circled letters in the drawing (`o`, `g`) are these slot labels.

## 6. The green box on the second page

I think this is the start of the next word, DOCK. After `d` and `o`, we use slot `c`, and then slot `k`. I cannot read this part of the picture clearly, so tell me if it is something else.

## 7. Why the other words are easy now

When we insert Dock after Dog:

- `d` already exists, so we reuse that node.
- `o` already exists, so we reuse that node.
- Slot `c` of the `o` node is NULL, so we create new nodes for `c` and `k`.

So the prefix "do" is stored only once. After all four words, the trie looks like this:

```
root
 +-- d
      +-- o
      |    +-- g (end)
      |    +-- c -- k (end)
      |    +-- v -- e (end)
      +-- u
           +-- c -- k (end)
```

## Quick summary

- One box is one node: 26 slots and one end flag.
- A slot is non-NULL only if some word continues with that letter.
- Insert means: for each letter, use the slot, create the node if the slot is NULL, then move down. At the last letter, set the end flag to true.

# No, a node does not hold a word

A node is **one step in a path**. A **word is the whole path** from the root to a node where `isEndOfWord` is true.

## What a node really is

|Question|Answer|
|---|---|
|Does a node store a word?|No|
|Does a node store a letter?|Not directly. The letter is the slot (index) used to reach the node.|
|Can one node belong to many words?|Yes|
|Can a node be the end of a word?|Yes, if `isEndOfWord` is true|

## Example: dog, dock, duck, dove

```
root
 +-- d
      +-- o
      |    +-- g (end)
      |    +-- c -- k (end)
      |    +-- v -- e (end)
      +-- u
           +-- c -- k (end)
```

- The node for `d` is used by **all 4 words**.
- The node for `o` is used by **3 words**: dog, dock, dove.
- The node for `g` is used by **only 1 word**: dog.

If each node held one word, we could not share the prefixes. Sharing is the whole purpose of a trie. It saves memory and makes prefix search fast.

## How is a word found then?

A word is not saved anywhere as text. To get it, you **walk down from the root** and join the letters on the way.

For `dock`: root, then `d`, then `o`, then `c`, then `k`. The node for `k` has `isEndOfWord = true`, so `dock` is a stored word.

## One important case

A node can be the end of a word and also continue to other words.

Store `do` and `dog`:

```
root -- d -- o (end) -- g (end)
```

The node `o` is the end of the word `do`, and it also has a child `g` for the word `dog`. This is why the flag is needed. Without it, we could not tell that `do` is a word.

## Summary

- Node = one position in a path.
- Word = a full path from the root to a node marked as end.
- Many words can share the same nodes at the beginning.

