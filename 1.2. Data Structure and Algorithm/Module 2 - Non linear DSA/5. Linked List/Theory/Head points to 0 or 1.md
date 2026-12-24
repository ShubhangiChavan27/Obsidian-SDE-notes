# Does `head` Point to Position 1 or Position 0?

## Short answer

`head` is not an index. It is a pointer to the first node of the list. A linked list has no index numbers stored anywhere. So there is no "0" or "1" in the list itself.

The numbering comes from how we count, and that is our choice:

- **0-based:** the first node is position 0 (like an array).
- **1-based:** the first node is position 1 (how people usually count in words).

## In this problem

The problem says "1-based indexing". So the first node is the 1st node. This is why the first example says the answer is "the 3rd element", which has value 3.

For `1->2->3->4->5->6`, `k = 2`:

|Node value|1-based position|0-based index|
|---|---|---|
|1 (head)|1|0|
|2|2|1|
|3|3|2|

The answer is the 3rd node (1-based), which is index 2 (0-based). Both describe the same node.

## Why this matters for the code

Because the position is 1-based, we move `position - 1` times from `head`:

- Position 1: move 0 times. We stay at `head`.
- Position 3: move 2 times. We go `head -> 2 -> 3`.

That is why the loop in the code starts with `step = 1` and runs while `step < position`.

If you used 0-based counting instead, you would move exactly `index` times, and the loop would start at `step = 0`.

## Remember

- `head` points to the first node. It is not a number.
- Arrays have real indexes, starting at 0 in C++ and Java.
- Linked lists have no indexes. We create the counting ourselves, so always read the problem to see if it is 0-based or 1-based.

[[3. Find n by kth Node in Linked List GFG]]