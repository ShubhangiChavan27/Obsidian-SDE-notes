tags: [dsa, exam, mcq, revision] exam: Advance DSA Exam 2 date: 2026-11-22

Topics: Linked List, Trees, BST, BBST, Tries, Heaps, Greedy.

How to use this note:

1. Read one topic (about 10 minutes) each day.
2. Close the note and try the practice questions for that topic.
3. Check the answer key at the end of the note.

In Exam 1 the MCQs asked about complexity, which data structure to use, and short facts. So learn the numbers and the reason behind each fact.

---
## 1. Linked List

- Access by index: O(n). Search: O(n). There is no random access.
- Insert or delete at the head: O(1).
- Insert at the tail: O(n) for a singly list with only a head pointer, O(1) if a tail pointer is kept.
- Delete a node when you have only a pointer to that node: O(1) in a doubly list, and O(n) in a singly list (you need the previous node).
- Reverse a list: O(n) time, O(1) space (prev, curr, next pointers).
- Middle of the list: slow pointer moves 1 step, fast pointer moves 2 steps.
- Cycle detection (Floyd): slow and fast pointers meet if there is a cycle. O(n) time, O(1) space.
- Start of the cycle: after they meet, put one pointer at the head and move both 1 step at a time. They meet at the cycle start.
- Merge two sorted lists: O(m + n).
- Best sort for a linked list: Merge Sort, O(n log n). Binary search is not useful on a linked list, because reaching the middle costs O(n).
- Remove the nth node from the end: move a fast pointer n steps ahead, then move both.
- Palindrome check: find the middle, reverse the second half, compare.
- A dummy node at the start removes special cases for the head.
- Doubly list: extra memory for the second pointer, but it can go in both directions.

---
## 2. Trees

- A tree with n nodes has n - 1 edges.
- Maximum nodes at level l (root is level 0): 2^l.
- Maximum nodes in a binary tree of height h (counted in edges): 2^(h + 1) - 1.
- Minimum height of a binary tree with n nodes: floor(log2 n). Maximum height (a skewed tree): n - 1.
- Full binary tree: every node has 0 or 2 children.
- Complete binary tree: all levels are full except maybe the last, which is filled from left to right.
- Perfect binary tree: all leaves are on the same level.
- In any binary tree: leaves = (nodes with two children) + 1.
- A binary tree with n nodes has n + 1 null pointers.
- Traversals (all O(n) time):
    - Inorder: left, node, right
    - Preorder: node, left, right
    - Postorder: left, right, node
    - Level order: queue (BFS)
- Space: recursion uses O(h) stack. Level order uses O(width) for the queue.
- Which traversals give a unique tree: inorder with preorder, or inorder with postorder. Preorder with postorder is not enough for a general tree (it works for a full binary tree).
- Number of different binary tree shapes with n nodes: Catalan number (n = 3 gives 5).
- Diameter: the longest path between any two nodes. Compute with height in one DFS.
- Lowest Common Ancestor: the lowest node that has both nodes in its subtree.

---

## 3. BST (Binary Search Tree)

- Rule: all values in the left subtree are smaller, all values in the right subtree are larger.
- Inorder traversal of a BST gives sorted order (ascending).
- Search, insert, delete: O(h). Average O(log n). Worst case O(n) for a skewed tree (for example, inserting 10, 20, 30, 40, 50 in this order).
- Minimum: go left until the end. Maximum: go right until the end.
- Delete a node:
    - Leaf: remove it.
    - One child: replace the node by its child.
    - Two children: replace its value with the inorder successor (smallest value in the right subtree) or the inorder predecessor, then delete that node.
- Inorder successor: smallest node in the right subtree, or the first ancestor for which the node is in the left subtree.
- Validate a BST: pass a (minimum, maximum) range down the tree. Checking only the parent and the child is wrong.
- Kth smallest: inorder traversal and stop at the kth node.
- A sorted array becomes a balanced BST if you take the middle as the root and repeat on each half.
- Different insertion orders of the same keys can give different tree shapes.
- Number of different BSTs with n keys: ==🟡Catalan number== (n = 3 gives 5).
- Preorder alone is enough to rebuild a BST (the inorder is known because it is sorted).

---
## 4. BBST (Balanced BST: AVL and Red-Black)

**AVL tree**

- Balance factor = height(left) - height(right). It must be -1, 0 or +1 for every node.
- Four cases:
    - LL (left child's left subtree is heavy): single right rotation.
    - RR (right child's right subtree is heavy): single left rotation.
    - LR: left rotation on the left child, then a right rotation on the node.
    - RL: right rotation on the right child, then a left rotation on the node.
- Insert: at most one rotation (single or double) is needed to fix the tree.
- Delete: may need up to O(log n) rotations.
- Height is O(log n), at most about 1.44 log2(n).
- AVL is more strictly balanced, so search is faster.

**Red-Black tree**

- Every node is red or black. The root is black.
- A red node cannot have a red child (no two red nodes in a row).
- Every path from a node to its null leaves has the same number of black nodes.
- Height is at most 2 log2(n + 1).
- Fewer rotations on insert and delete than AVL, so it is better when there are many inserts and deletes.
- Used in C++ `map` and `set`, and Java `TreeMap`.

**Common facts**

- Search, insert and delete are all O(log n) in the worst case.
- Rotations keep the BST order (the inorder stays the same).
- Other balanced trees: B-tree (used in databases and disks), splay tree (amortized O(log n)), treap.

---

## 5. Tries (prefix tree)

- Each node has links to child nodes for each character (26 for lowercase letters) and a flag that marks the end of a word.
- Insert, search and prefix search (startsWith): O(L), where L is the length of the word. The time does not depend on how many words are stored.
- Space can be large: up to (total characters + 1) nodes, each with a child array. A compressed trie (radix tree) saves space by joining single-child chains.
- Uses: autocomplete, spell check, prefix search, longest common prefix, IP routing (binary trie), dictionary of words.
- Trie vs hash map: a trie supports prefix search and gives words in alphabetical order. A hash map cannot do prefix search easily.
- Delete a word: unmark the end flag, then remove nodes that have no children, going upward.
- Binary trie (bits as characters) is used to find the maximum XOR of two numbers.

---

## 6. Heaps

- A heap is a complete binary tree stored in an array.
- ==🟡Max-heap==: parent is ==🟡greater than or equal== to its children (==🟡root== is the ==🟡largest==). 
- Min-heap: parent is less than or equal to its children (root is the smallest).
- Index formulas (0-based): parent = (i - 1) / 2, left child = 2i + 1, right child = 2i + 2.
- Index formulas (1-based): parent = i / 2, left child = 2i, right child = 2i + 1.
- Peek (top): O(1).
- Insert: add at the end and move up. O(log n).
- Extract top: swap the root with the last item, remove the last, and move down. O(log n).
- Build heap from an array: O(n) (not O(n log n)).
- Heap sort: O(n log n) time, O(1) space, not stable.
- Searching for an arbitrary value: O(n). Finding the minimum in a max-heap: O(n) (it is one of the leaves).
- Height of a heap with n nodes: floor(log2 n). About half of the nodes are leaves.
- Kth largest element: keep a min-heap of size k. O(n log k).
- Merge k sorted lists: a min-heap of size k, O(N log k) for N total items.
- Median of a data stream: a max-heap for the lower half and a min-heap for the upper half.
- C++ ==🟡`priority_queue` is a max-heap by default. For a min-heap use `priority_queue<int, vector<int>, greater<int>>`.==
- Heap vs BST: a heap does not keep full sorted order, so the inorder of a heap is not sorted.

---

## 7. Greedy

- Greedy makes the best local choice at each step and never changes it.
- It works only if the problem has the greedy-choice property and optimal substructure. Proof is often by an exchange argument.
- Problems solved by greedy:
    - Activity selection / interval scheduling: sort by finish time.
    - Fractional knapsack: sort by value per weight.
    - Huffman coding: use a min-heap.
    - Dijkstra (non-negative edge weights), Prim, Kruskal.
    - Job sequencing with deadlines, minimum platforms, Jump Game, Gas Station, Assign Cookies.
- Problems where greedy fails in general:
    - 0/1 knapsack (needs dynamic programming).
    - Coin change with any coin set. Example: coins 1, 3, 4 and amount 6. Greedy gives 4 + 1 + 1 (3 coins), but the best is 3 + 3 (2 coins). Greedy works for coin sets like 1, 5, 10, 25.
    - Longest path, travelling salesman.
- Time is usually O(n log n), because of sorting or a heap.
- Common mistake in activity selection: sorting by start time or by duration is wrong. Sort by finish time.

---

## Practice questions (try first, then check the key)

**Linked List**

1. Which technique finds the middle of a singly linked list in one pass?
2. What is the time to insert a node at the head of a singly linked list?
3. What is the space used by Floyd's cycle detection?
4. Why is binary search not efficient on a linked list?
5. Which sorting algorithm is best for a linked list?

**Trees** 
6. What is the maximum number of nodes at level 4 of a binary tree (root is level 0)? 
7. A binary tree has 7 nodes. How many edges does it have? 
8. A binary tree has 5 nodes with two children. ==🟡How many leaves== does it have? 
9. Which pair of traversals does NOT identify a general binary tree uniquely? 
10. Which traversal uses a queue? 
11. A tree has root 1, left child 2 and right child 3. What is the postorder? 
12. How many null pointers does a binary tree with n nodes have?

**BST** 
13. What does the inorder traversal of a BST give? 
14. You insert 10, 20, 30, 40, 50 in this order into an empty BST. What is the search time now? 
15. A node with two children is deleted from a BST. What replaces it? 
16. ==🟡How many different BSTs can be made with 3 keys?== 
17. What is the correct way to validate a BST?

**BBST** 
18. Which balance factors are allowed in an AVL tree? 
19. You insert 30, 20, 10 into an AVL tree. Which rotation fixes it? 
20. Which Red-Black tree rule is correct: "no two red nodes in a row" or "no two black nodes in a row"? 
21. Which tree is more strictly balanced, AVL or Red-Black? 
22. What is the height of a balanced BST with n nodes?

**Tries** 
23. What is the time to search a word of length L in a trie? 
24. Which data structure suits autocomplete best? 
25. How many children can a trie node have for lowercase English letters? 
26. Which version of a trie saves space?

**Heaps** 
27. In a 0-based array heap, what is the parent index of index 5? 
28. What is the time to build a heap from n items? 
29. What is the time to find the kth largest using a min-heap of size k? 
30. In a 0-based array heap, what are the children of index 3? 
31. How long does it take to find the minimum in a max-heap? 
32. Which structure finds the median of a stream?

**Greedy** 
33. In activity selection, what do you sort by? 
34. Which problem is NOT solved correctly by a greedy method in general: fractional knapsack or 0/1 knapsack? 
35. Coins 1, 3, 4 and amount 6. How many coins does greedy use, and what is the best answer? 
36. In fractional knapsack, what do you sort by? 
37. Which data structure does Huffman coding use?

---

## Answer key

|Q|Answer|Reason|
|---|---|---|
|1|Slow and fast pointers|When fast reaches the end, slow is at the middle|
|2|O(1)|Only the head pointer changes|
|3|O(1)|Only two pointers are used|
|4|No random access|Reaching the middle costs O(n) each time|
|5|Merge Sort|It needs no random access and gives O(n log n)|
|6|16|2^4|
|7|6|n - 1|
|8|6|Leaves = nodes with two children + 1|
|9|Preorder and postorder|The left and right parts cannot be separated|
|10|Level order|BFS uses a queue|
|11|2, 3, 1|Left, right, root|
|12|n + 1|Each node has 2 child slots, n - 1 are used by edges, so 2n - (n - 1) = n + 1|
|13|Sorted ascending order|Left, node, right|
|14|O(n)|The tree becomes a straight line (skewed)|
|15|Inorder successor (or predecessor)|It keeps the BST order|
|16|5|Catalan number|
|17|Check a (minimum, maximum) range for each node|Checking only the parent is not enough|
|18|-1, 0, +1|Height difference at most 1|
|19|Single right rotation (LL case)|20 becomes the root, with 10 and 30 as children|
|20|No two red nodes in a row|Black nodes can be next to each other|
|21|AVL|It allows a height difference of only 1|
|22|O(log n)|Balanced means the height is logarithmic|
|23|O(L)|One step for each character|
|24|Trie|It supports prefix search|
|25|26|One for each letter|
|26|Compressed trie (radix tree)|It joins chains of single-child nodes|
|27|2|(5 - 1) / 2|
|28|O(n)|Bottom-up heapify|
|29|O(n log k)|Each item causes at most a push and a pop on a heap of size k|
|30|7 and 8|2i + 1 and 2i + 2|
|31|O(n)|The minimum is one of the leaves, so check them all|
|32|Two heaps (max-heap and min-heap)|The tops give the middle values|
|33|Finish time|Leaves the most room for the next activities|
|34|0/1 knapsack|It needs dynamic programming|
|35|Greedy uses 3 coins (4 + 1 + 1). The best is 2 coins (3 + 3)|Greedy fails for this coin set|
|36|Value per weight (highest first)|Take the best ratio first|
|37|Min-heap|Take the two smallest frequencies each time|

---

## Tips for the MCQ part of the exam

- Do the MCQs first. They are the fastest marks. Spend about 1 to 1.5 minutes on each.
- Remove the two clearly wrong options first, then choose between the other two.
- For complexity questions, ask: "Is it the average case or the worst case?" The two can be different (BST: O(log n) average, O(n) worst).
- For "which data structure" questions, find the key word: prefix means trie, priority means heap, undo means stack, balanced means AVL or Red-Black, next greater means monotonic stack.
- If no option matches your calculation, check your arithmetic once, then choose the closest option and move on.