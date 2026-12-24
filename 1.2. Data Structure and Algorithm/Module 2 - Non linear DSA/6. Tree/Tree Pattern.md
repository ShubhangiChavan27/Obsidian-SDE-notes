Here is your Tree list arranged by pattern. Inside each pattern, the problems go from easy to hard. Each pattern builds on the one before it.

## Pattern 1: Traversals (the base for everything)

|Order|Problem|Level|Key idea|
|---|---|---|---|
|1|Binary Tree Traversals (Preorder, Inorder, Postorder)|Easy|Same skeleton, move one line|
|2|Inorder Traversal Without Recursion|Easy|Stack: go left, pop, go right|
|3|Binary Tree Level Order Traversal|Medium|Queue plus `levelSize`|

## Pattern 2: Simple Tree Recursion (answer comes from the children)

|Order|Problem|Level|Key idea|
|---|---|---|---|
|4|Maximum Depth of Binary Tree|Easy|1 + max(left depth, right depth)|
|5|Same Tree|Easy|Compare both trees node by node, together|
|6|Balanced Binary Tree|Easy|Depth, plus a check at every node|
|7|Count Complete Tree Nodes|Easy|Simple count first, then the height trick|

Problem 7 is marked Easy, but the best solution needs the trick of comparing the left height and the right height. Learn the simple version first.

## Pattern 3: Binary Search Tree (BST) Rules

Remember: for every node, the left side is smaller and the right side is bigger.

|Order|Problem|Level|Key idea|
|---|---|---|---|
|8|Insert into a Binary Search Tree|Medium|Go left or right until you find a null place|
|9|Lowest Common Ancestor of a BST|Medium|Both values smaller: go left. Both bigger: go right. Otherwise, this node is the answer|
|10|Kth Smallest Element in a BST|Medium|Inorder gives sorted order; stop at the kth|
|11|Validate Binary Search Tree|Medium|Pass a min and max range, or check that inorder is sorted|

Problem 10 uses what you learned in problem 2 (inorder with a stack). Problem 11 is the hardest here because a node must follow the rule for all ancestors, not only its parent.

## Pattern 4: Build a Tree (divide and conquer)

|Order|Problem|Level|Key idea|
|---|---|---|---|
|12|Convert Sorted Array to Height-Balanced BST|Easy|Middle element becomes the root, then repeat on each half|
|13|Construct Binary Tree From Preorder and Inorder Traversal|Medium|Preorder gives the root (from the front); inorder splits left and right|
|14|Construct Binary Tree From Inorder and Postorder Traversal|Medium|Postorder gives the root (from the back); build the right side first|

Do problem 13 before 14. They are the same idea, with the root taken from the other end.

## Short Revision Order

1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14

The difficulty levels are the usual LeetCode ones.

---
# BST Notes: Index and Categories

This is an index note (also called a map of content). The **folders** group notes by **logic** (how the BST rule is used). This index and the **tags** give a second view by **pattern** (what to do when you see a problem).

## Decision: keep BST under Tree

Keep BST as a section inside the Tree folder. Do not make a separate top-level BST folder.

- A BST is a binary tree with one extra rule. Inorder, preorder and postorder traversals are the base for many BST problems, so the notes link to each other all the time.
- Some problems mix both: Largest BST in a Binary Tree, LCA of a Binary Tree compared with a BST, and building a tree from traversals.
- About 25 notes fit well as one section with 4 groups.
- A separate BST folder is worth it only if it grows a lot (for example, AVL tree, red-black tree, segment tree).

Rule for every note: keep it in **one** folder only. Use this index and tags for the second view. Do not copy a note into two folders.

## Proposed structure (logic-wise)

### 3. Binary search tree rules

#### 3.1 Walk down one path using the BST rule (read only)

Idea: compare with the node, go left or right, and never visit both sides. Time is O(h).

1. [[BST Search - While Loop vs Recursion]]
2. [[Ceil in a BST]]
3. [[Floor and Ceil of BST]]
4. [[Inorder Predecessor and Successor in a BST]]
5. [[Lowest Common Ancestor of a BST]]
6. [[Range Sum of BST]] (skip the side that cannot have values in the range)

#### 3.2 Change the tree while walking down

Idea: walk down with the BST rule, then change a link. Assign the returned subtree to `root->left` or `root->right`, and return the root.

1. [[Insert a Node in a BST]]
2. [[Delete a Node in a BST]]

Related habit note: [[Recursion - Return Directly or Assign]]

#### 3.3 Inorder gives sorted order: count, check and fix

Start with the rule note: [[Inorder Traversal - Ascending and Descending Order]]

1. [[Kth Smallest Element in a BST]]
2. [[Kth Largest Element in a BST]]
3. [[Validate Binary Search Tree]]
4. [[Recover a Binary Search Tree]]

#### 3.4 Inorder as sorted streams: iterators, two pointers, merge

Idea: walk the tree one value at a time in sorted order, from one end or from both ends.

1. [[Binary Search Tree Iterator]]
2. [[Two Sum in a BST]]
3. [[All Elements in Two Binary Search Trees]]
4. [[Merge Two BSTs]]

### 4. Build a tree (divide and conquer)

Idea: pick the root, split the data into a left part and a right part, and build each side the same way.

1. [[Construct Binary Tree From Preorder and Inorder Traversal]]
2. [[Construct Binary Tree From Inorder and Postorder Traversal]]
3. [[Construct BST From Preorder Traversal]]
4. [[Convert Sorted Array to a Height-Balanced BST]]

### Move out of the BST section

|Note|Why|Where to put it|
|---|---|---|
|[[9. Largest BST in a Binary Tree]]|It works on a general binary tree. It does not use inorder. Each node needs facts (size, min, max, is BST) from both children first, so it is a **postorder, return info to the parent** problem|A Tree pattern group such as "Bottom-up (postorder): return facts from the children", together with LCA of a Binary Tree, height and diameter. If you do not have this group yet, create it|
|"Dry run"|The name does not say what it belongs to|Move its content into the note it explains, or rename it, or delete it if it is a leftover|
|"Applications of BST"|It has no problems under it|Keep it only for theory notes (where BSTs are used). Do not use it for problems|

## Pattern-wise cheat sheet

Read the problem, find the first sentence that matches, and use that pattern.

|What the problem asks|Pattern|Problems in your notes|
|---|---|---|
|Find, insert or delete one value, or the closest value, or the split point of two nodes|Walk down one path using the BST rule|Search, Ceil, Floor, Predecessor and Successor, LCA of a BST, Insert, Delete|
|Sum or count of values in a range|Walk down, skip the side that cannot help|Range Sum of BST|
|kth smallest or largest, check the order, find swapped nodes|Inorder traversal (ascending or reverse) with a counter or a previous node|Kth Smallest, Kth Largest, Validate BST, Recover BST|
|Pair sum, merge two trees, give values one at a time|Inorder with stacks as iterators, two pointers or merge|BST Iterator, Two Sum, All Elements in Two BSTs, Merge Two BSTs|
|Build a tree from a list or from traversals|Divide and conquer: pick the root, split, build both sides|Construct from traversals, Sorted Array to BST|
|Need information from both children before deciding at a node|Postorder, return facts to the parent|Largest BST in a Binary Tree|

## Quick test for a new note

Ask these questions in order. Stop at the first "yes".

1. Does the answer come from sorted order (kth, neighbors, compare with the previous value)? Put it in **3.3 or 3.4**.
2. Does it find or change one value by going left or right? Put it in **3.1 or 3.2**.
3. Does it build a tree from given data? Put it in **4. Build a tree**.
4. Does a node need facts from both children before it can decide? Put it in the **postorder pattern** group in Tree.

## Tags for the pattern view

Add one tag to the frontmatter of each note. Then the tag search shows all notes with the same pattern, wherever they are.

|Tag|Used for|
|---|---|
|`bst/walk-down`|3.1 notes|
|`bst/modify`|3.2 notes|
|`bst/inorder-count`|3.3 notes|
|`bst/inorder-stream`|3.4 notes|
|`tree/build`|Section 4 notes|
|`tree/postorder-info`|Largest BST in a Binary Tree, and similar notes|

Example:

```
---
tags: [bst/inorder-count]
---
```

## Small clean-up list

- Remove the extra `)` in "Basic Operations - use the BST rule to go left or right)".
- Renumber each group from 1. The group "Inorder gives sorted order" currently goes 1.1, 1.2, 2, 4, 5, 6 (3 is missing), and several notes have no number.
- Move Range Sum of BST out of the inorder group. It does not use inorder. It uses the BST rule to skip a side.
- Move Largest BST in a Binary Tree out of the inorder group (see the table above).
- Put the rule note "Inorder Traversal - Ascending and Descending Order" at the top of its group, so it is read first.
- If a note title is different from the title used in the links above, rename the link to match your note.