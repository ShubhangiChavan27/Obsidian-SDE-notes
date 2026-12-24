
Format of the exam: 7 coding questions and 15 MCQs in 120 minutes. Level is my estimate (Easy, Medium, Hard). A few titles were cut in the screenshots, so for those I wrote "check statement". Read the real problem statement before you use the approach.
## Pattern map (learn the pattern, not the code)

- Two pointers: Two Sum II, Container With Most Water, Valid Triangle Number, Gas Station
- Prefix sum with hash map: Subarray Sum K, Largest Subarray Zero Sum
- Sliding window: Longest Substring, Minimum Window Substring, Anagram String
- Monotonic stack: Daily Temperatures, Largest Rectangle in Histogram, Remove Duplicate Letters
- Monotonic deque: Sliding Window Maximum
- Heap: K Pairs with Smallest Sum, Furthest Building
- Binary search on answer: Koko Eating Bananas, Find K Closest Elements
- Linked list: slow and fast pointers, dummy node, reverse
- Tree: recursion (left, right, combine), BFS with a queue
## Do these first in the exam (Easy and short)

Two Sum II, Anagram String, Evaluate RPN, Min Stack, Middle of Linked List, Merge Two Sorted Lists, Reverse Linked List, Linked List Cycle, Same Tree, Invert Binary Tree, Max Depth, Path Sum, Maximum Units on a Truck.

---

## 1. Arrays and Two Pointers

| #   | Problem                                      | Level          | Approach                                                                                                                                                            |
| --- | -------------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Ugly Number II                               | Medium         | Keep 3 pointers i2, i3, i5 on the list of ugly numbers. Next number = min of ugly[i2]*2, ugly[i3]*3, ugly[i5]*5. Move every pointer that gave the minimum.          |
| 2   | Subarray Sum K                               | Medium         | Prefix sum plus hash map of counts. Start with map {0: 1}. For each element: count += map[prefix - k], then add prefix to the map.                                  |
| 3   | Two Sum II Sorted                            | Easy           | Left and right pointers. If sum is too small, move left. If too big, move right.                                                                                    |
| 4   | K Diff Pairs in Array                        | Medium         | Count frequency of each number. If k is 0, count numbers with frequency above 1. Else count numbers x where x + k is in the map.                                    |
| 5   | Minimize Ai Bj Ck Three... (check statement) | Medium         | Likely three sorted arrays. Use three pointers. At each step compute max minus min of the three values. Then move the pointer of the smallest value.                |
| 6   | Container With Most Water                    | Medium         | Left and right pointers. Area = min height * width. Always move the pointer with the shorter height.                                                                |
| 7   | Valid Triangle Number                        | Medium         | Sort. Fix the largest side at index i. Use left and right pointers before i. If nums[l] + nums[r] > nums[i], then count += r - l and r decreases. Else l increases. |
| 8   | Find K Closest Elements                      | Medium         | Binary search for the start of the window in range 0 to n - k. Compare x - arr[mid] with arr[mid + k] - x to decide the direction.                                  |
| 9   | Find K Pairs With Smallest Sum               | Medium to Hard | Min-heap with (sum, i, j). Push (nums1[i] + nums2[0]) for the first k values of i. Pop the smallest, then push the next pair (i, j + 1). Repeat k times.            |

## 2. Hashing

|#|Problem|Level|Approach|
|---|---|---|---|
|1|Largest Subarray Zero Sum|Medium|Prefix sum. Store the first index of each prefix sum. If the same prefix appears again, length = i - first index.|
|2|Longest Consecutive Sequence|Medium|Put all numbers in a set. Start counting only from numbers x where x - 1 is not in the set. Keep adding 1 while the next number exists.|
|3|Subarray Sum K|Medium|Same as above (prefix sum and map).|
|4|Anagram String (check statement)|Easy|For "are two strings anagrams": count letters in an array of 26 and compare. If it asks for all anagrams inside a string, use a fixed-size window.|
|5|Valid Sudoku|Medium|One set for each row, each column and each 3x3 box. Box index = (row / 3) * 3 + (col / 3). If a number is already in a set, the board is invalid.|

## 3. Sliding Window, Strings and Matrix

|#|Problem|Level|Approach|
|---|---|---|---|
|1|Max Points on a Line|Hard|For each point, make a map of slopes to all other points. Store the slope as a reduced pair (dy / g, dx / g) using gcd. Do not use decimals. Answer = best count + 1.|
|2|Longest Substring With... (check statement)|Medium|Sliding window with left and right pointers and a map. Expand right. When the rule is broken, move left until it is valid again. Update the best length each step.|
|3|Minimum Window Substring|Hard|Count needed letters. Expand right and reduce a "missing" counter. When missing is 0, shrink left as much as possible and save the smallest window.|
|4|Palindrome Pairs|Hard|Map word to index. For each word, try every split into prefix and suffix. If the prefix is a palindrome and the reverse of the suffix is in the map, we have a pair. Do the same for the suffix. Take care of the empty string.|
|5|Set Matrix Zero|Medium|Easy way: store the rows and columns that have a zero in two sets, then fill zeros. Better way (O(1) space): use the first row and first column as markers.|
|6|Find Pairs in Array Whose... (check statement)|Easy to Medium|Likely "sum is K". Use a hash set or map. For each x, check if K - x was seen.|

## 4. Stack

|#|Problem|Level|Approach|
|---|---|---|---|
|1|Evaluate Reverse Polish Notation|Easy|Push numbers. On an operator, pop b, then pop a, push (a operator b). Division must cut towards zero.|
|2|Daily Temperatures|Medium|Stack of indices with decreasing temperatures. When today is warmer than the top, pop and set answer = today index - popped index.|
|3|Min Stack|Easy to Medium|Push pairs (value, minimum so far). The minimum is always the second part of the top pair.|
|4|Expression Redundant Brackets|Medium|Push every character. On a closing bracket, pop until the opening bracket and check if you saw any operator. If no operator was found, the bracket is redundant.|
|5|Largest Rectangle in Histogram|Hard|Stack of indices with increasing heights. When the current bar is shorter, pop. Width = i - (new top) - 1, or i if the stack is empty. Add a bar of height 0 at the end.|
|6|Remove Duplicate Letters|Medium to Hard|Store the last index of each letter. Keep a stack and a "in stack" set. For each letter c, while the top is bigger than c and appears again later, pop it. Then push c.|

## 5. Stack, Queue and Deque

|#|Problem|Level|Approach|
|---|---|---|---|
|1|Sliding Window Maximum|Hard|Deque of indices with decreasing values. Remove from the back while the value is smaller than the new one. Remove from the front if it is outside the window. The front is the maximum.|
|2|Longest Valid Parentheses|Hard|Stack of indices, start with -1. For "(" push the index. For ")" pop. If the stack is empty, push the index. Else length = i - top.|
|3|Gas Station|Medium|If total gas is less than total cost, answer is -1. Else go in one pass with a tank. When the tank is below 0, set start to i + 1 and reset the tank.|
|4|Furthest Building You Can Reach|Medium|Min-heap of climbs. For every climb, push it. If the heap has more climbs than ladders, pop the smallest and pay with bricks. If bricks are below 0, return the current index.|

## 6. Linked List, Binary Search and Greedy (mixed set)

|#|Problem|Level|Approach|
|---|---|---|---|
|1|Middle of Linked List|Easy|Slow moves 1 step, fast moves 2 steps. When fast ends, slow is the middle.|
|2|Merge Two Sorted Lists|Easy|Dummy node. Compare the two heads, attach the smaller one, move forward. Attach the remaining list at the end.|
|3|Remove Nth Node From End|Medium|Dummy node. Move fast n steps ahead. Then move both until fast reaches the end. Slow is just before the node to remove.|
|4|Linked List Cycle|Easy|Slow and fast pointers. If they meet, there is a cycle.|
|5|Linked List Cycle II|Medium|Find the meeting point with slow and fast. Put one pointer at the head. Move both by 1 step. Where they meet is the start of the cycle.|
|6|Sum of Two Integers|Medium|No plus sign. Repeat: carry = (a AND b) shifted left by 1, a = a XOR b, b = carry, until b is 0. In Python use a 32-bit mask.|
|7|Koko Eating Bananas|Medium|Binary search on speed from 1 to the biggest pile. Hours = sum of ceil(pile / speed). Find the smallest speed with hours at most h.|
|8|Letter Combinations of a Phone Number|Medium|Backtracking. For each digit, try each of its letters, go to the next digit, and save the word when the length is complete.|
|9|Maximum Units on a Truck|Easy|Greedy. Sort boxes by units per box, highest first. Take as many boxes as fit.|
|10|Most Profit Assigning Work|Medium|Sort jobs by difficulty. Sort workers by ability. Move through the jobs with a pointer and keep the best profit so far. Add that best profit for each worker.|

## 7. Linked List

|#|Problem|Level|Approach|
|---|---|---|---|
|1|Merge Two Sorted Lists|Easy|See above.|
|2|Delete Node in Linked List|Easy|You only have the node. Copy the next node's value into it, then skip the next node.|
|3|Reverse Linked List|Easy|Three pointers: prev, curr, next. Point curr.next to prev, then move all forward.|
|4|Palindrome Linked List|Easy|Find the middle, reverse the second half, then compare both halves.|
|5|Remove Linked List Elements|Easy|Dummy node. If the next node has the value, skip it. Else move forward.|
|6|Binary to Integer Linked List|Easy|num = num * 2 + node value, for each node from the head.|
|7|Remove Duplicates From Sorted List|Easy|If curr value equals the next value, skip the next node. Else move forward.|
|8|Reverse Linked List II|Medium|Dummy node. Go to the node before position left. Then reverse (right - left + 1) nodes by moving each next node to the front of the group.|

## 8. Trees

|#|Problem|Level|Approach|
|---|---|---|---|
|1|Inorder Traversal|Easy|Recursion: left, node, right.|
|2|Preorder Traversal|Easy|Recursion: node, left, right.|
|3|Maximum Depth of Binary Tree|Easy|1 + max(depth of left, depth of right). A null node gives 0.|
|4|Level Order Traversal|Medium|Queue. For each level, take the current queue size and process exactly that many nodes.|
|5|Balanced Binary Tree|Easy|A height function that returns -1 if any subtree is not balanced. Check the height difference is at most 1.|
|6|Construct Binary Tree From Traversals (check statement)|Medium|If it is preorder and inorder: map each inorder value to its index. The preorder gives the root one by one. Build left first, then right, using inorder bounds.|
|7|Inorder Traversal Without Recursion|Medium|Stack. Go left and push all nodes. Pop one, visit it, then go to its right child.|
|8|Construct Binary Tree From Traversals (second one)|Medium|If it is inorder and postorder: read postorder from the end. The root comes first, so build the right subtree before the left subtree.|
|9|Same Tree|Easy|Both null: true. One null: false. Else values are equal and left and right are the same.|
|10|Path Sum|Easy|Subtract the node value from the target. At a leaf, check if the remaining value is 0.|
|11|Invert Binary Tree|Easy|Swap the left and right child, then do the same for both children.|
|12|Sum of Left Leaves|Easy|If the left child is a leaf, add its value. Then go to both children.|

---

## Exam time plan

- 0 to 5 min: read all 7 coding questions and mark Easy, Medium, Hard.
- 5 to 25 min: do the 15 MCQs.
- 25 to 115 min: solve coding questions from Easy to Hard. Leave a question if there is no progress after 15 minutes.
- 115 to 120 min: check that all answers are submitted.