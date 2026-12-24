tags: [dsa, exam, mcq, revision] exam: Advance DSA Exam 1

Topics of that exam (from the portal): 2 Pointers, Hashing, Stacks, Queues, Linked List. The MCQs also asked about sorting (Q1 to Q3), which is not in that topic list. So MCQs can come from nearby topics. Learn the facts in the cheat sheets at the end.

Four answers (Q1, Q2, Q7, Q9) need a check with "Show Solution" on the portal. I explain why in each one.

## Answer key

|Q|Topic|Answer|
|---|---|---|
|1|Sorting (stable)|MergeSort (Counting Sort, stable version, is also stable. See note)|
|2|Sorting (space)|Selection Sort (HeapSort is also O(1) space. See note)|
|3|Sorting (parallel)|MergeSort|
|4|Hashing|O(n)|
|5|Hashing|Avalanche Effect|
|6|Hashing|Insertions may trigger full table rehash|
|7|Hashing|Hash-based salting of domain names (best fit among the options)|
|8|Stack|Two Stacks|
|9|Stack|My calculation is 45, which is not in the options. See note|
|10|Stack|Stack-based monotonic approach|
|11|Stack|Recursion uses stack frames internally|
|12|Queue|Priority Queue with aging|
|13|Queue|O(n)|
|14|Queue|Monotonic Deque|
|15|Queue|They manage thread synchronization|

---

## Q1. Leaderboard: sort by score, keep registration order for equal scores

**Answer: MergeSort**

Why: This needs a **stable** sort. A stable sort keeps the original order of items that have equal keys. MergeSort is stable and takes O(n log n) time for any kind of score.

Why not the others:

- QuickSort is not stable (the swaps can change the order of equal items).
- HeapSort is not stable.
- Counting Sort (stable version) also keeps the order, but it works only when the scores are whole numbers in a small range. For a general leaderboard, MergeSort is the safest choice.

Check: Two options are stable. If the portal shows Counting Sort as the answer, remember this: "stable version" in the option text is a clue.

## Q2. Which sort needs no extra space (in-place, O(1))

**Answer: Selection Sort**

Why: Selection Sort only swaps items inside the array and keeps a few variables, so extra space is O(1).

Why not the others:

- MergeSort needs an extra array, O(n) space.
- QuickSort is in-place, but the recursion uses O(log n) stack space on average.
- HeapSort is also O(1) extra space if it is written without recursion.

Check: Selection Sort and HeapSort both fit. If your portal gives HeapSort, the reason is that it is in-place with O(1) space and O(n log n) time. Learn both.

## Q3. Which sort benefits most from parallel processing

**Answer: MergeSort**

Why: MergeSort splits the array into two halves, and the two halves can be sorted at the same time by different processors. Then the results are merged. This is called divide and conquer.

Why not the others: Bubble, Insertion and Selection Sort compare and swap items one after another, so the steps depend on each other.

## Q4. Linear probing, load factor close to 1: worst-case time of get()

**Answer: O(n)**

Why: When the table is almost full, many keys are in one long cluster. A search may have to check almost every slot before it finds the key (or an empty slot). So the worst case is O(n).

Remember: Average case is O(1) when the load factor is low (below about 0.7).

## Q5. Hash function property: one bit of change gives a very different output

**Answer: Avalanche Effect**

Meaning of the other options:

- Determinism: the same input always gives the same output.
- Pre-image resistance: from a hash, you cannot find the input (one-way).
- Uniform distribution: outputs are spread evenly.

## Q6. Cuckoo Hashing has O(1) lookup. What is a downside

**Answer: Insertions may trigger full table rehash**

Why: Each key has two possible places. When an insert pushes keys out in a loop (a cycle), the table must be rebuilt with new hash functions, which is expensive.

Why not the others: Deletes are supported. Memory use is moderate (the table must stay about half full, which is a cost, but the rehash is the main downside the question wants). Worst-case lookup is O(1), so it is not poor.

## Q7. DNS caching: technique to reduce cache poisoning

**Answer: Hash-based salting of domain names (best fit among the options)**

Why: Salting adds a secret random value, so an attacker cannot predict the hash or force collisions in the cache.

Why not the others:

- Hash chaining is a way to handle collisions, not a security method.
- Balanced BSTs are about speed, not security.
- TTL optimization is about how long records stay in the cache.

Check: In real systems, DNS poisoning is reduced by random query IDs, random source ports and DNSSEC. These are not in the options, so "salting" is the closest. Confirm with the portal solution.

## Q8. Undo and redo in a text editor

**Answer: Two Stacks**

Why: Keep an undo stack and a redo stack. When you do an action, push it on the undo stack. On undo, pop from the undo stack and push to the redo stack. On redo, do the opposite. Both need last-in, first-out order.

## Q9. Evaluate: 3 + ((5 + 9) * (2 + 1))

Calculation:

- 5 + 9 = 14
- 2 + 1 = 3
- 14 * 3 = 42
- 3 + 42 = **45**

The options are 42, 36, 24, 48. The correct value, 45, is not in the list. 42 is the value of the bracket part only ((5 + 9) * (2 + 1)).

What to do: Look at "Show Solution". If it says 42, the question probably has a mistake (or the "3 +" was missing in the original). In the exam, if no option matches, pick the closest and move on without spending time.

## Q10. Next greater element to the right for each item

**Answer: Stack-based monotonic approach**

Why: Keep a stack of values (or indices) in decreasing order. When a bigger value comes, pop all smaller values from the stack. The new value is their next greater element. Each item is pushed and popped once, so time is O(n).

Why not the others: A nested loop is O(n squared). A HashMap and a BST do not fit this "next in position" problem.

## Q11. Why backtracking uses stack-based recursion

**Answer: Recursion uses stack frames internally**

Why: Every recursive call gets a stack frame in the call stack. When a path fails, the program returns (pops) to the earlier frame and tries another choice. This is exactly how backtracking goes back.

## Q12. Job scheduling: high priority first, but low priority tasks must run eventually

**Answer: Priority Queue with aging**

Why: A priority queue always gives the highest priority task. "Aging" slowly increases the priority of tasks that wait for a long time, so low-priority tasks do not wait forever (this problem is called starvation).

## Q13. Stack using two queues, costly-pop version: time of pop()

**Answer: O(n)**

Why: In the costly-pop version, push is O(1) (add to a queue). For pop, move n - 1 items to the second queue, then remove the last one. That is O(n) work.

Remember: The other version (costly push) makes push O(n) and pop O(1).

## Q14. Maximum in every sliding window of size k, in O(n)

**Answer: Monotonic Deque**

Why: Keep a deque of indices with decreasing values. Remove from the back the values that are smaller than the new one, and remove from the front the index that is outside the window. The front is the maximum. Each index enters and leaves once, so time is O(n).

Why not the others: A Max Heap gives O(n log k). A BST also gives O(n log k).

## Q15. Why blocking queues are used in producer-consumer systems

**Answer: They manage thread synchronization**

Why: If the queue is empty, the consumer thread waits (blocks) until a producer adds an item. If the queue is full, the producer waits. So the threads are coordinated safely without extra locks in your code.

---

## Cheat sheet 1: Sorting

|Sort|Stable?|Extra space|Time (average)|Worst time|
|---|---|---|---|---|
|Bubble|yes|O(1)|O(n squared)|O(n squared)|
|Selection|no|O(1)|O(n squared)|O(n squared)|
|Insertion|yes|O(1)|O(n squared)|O(n squared)|
|Merge|yes|O(n)|O(n log n)|O(n log n)|
|Quick|no|O(log n)|O(n log n)|O(n squared)|
|Heap|no|O(1)|O(n log n)|O(n log n)|
|Counting|yes (stable version)|O(n + range)|O(n + range)|O(n + range)|

## Cheat sheet 2: Hashing

- Load factor = number of items / table size.
- Chaining: each slot holds a list. Open addressing: probe to another slot (linear, quadratic, double hashing).
- Worst case for get, put, delete is O(n) when many keys collide. Average is O(1).
- Linear probing causes clusters (long runs of full slots).
- Cuckoo hashing: two hash functions, O(1) lookup, insert may need a rehash.
- Cryptographic hash properties: deterministic, avalanche effect, pre-image resistance, second pre-image resistance, collision resistance.

## Cheat sheet 3: Stack and Queue

- Stack is last-in, first-out. Queue is first-in, first-out.
- Undo and redo use two stacks. Function calls use the call stack, so recursion uses stack frames.
- Monotonic stack: next greater or smaller element, O(n).
- Monotonic deque: sliding window maximum, O(n).
- Stack from two queues: one operation costs O(n), the other O(1).
- Queue from two stacks: amortized O(1) for each operation.
- Priority queue: highest priority first. Aging prevents starvation.
- Blocking queue: waits when empty or full, used for thread synchronization.
- Expression evaluation: use the correct order of operations, brackets first, then multiplication and division, then addition and subtraction.