## Problem Idea

We need the `k`th largest score after every new score is added.

Sorting all scores after each `add` is slow. We only care about the **top k scores**, and among those, the smallest one is the answer.

So we keep a **min-heap of size k**:

- The heap holds only the k largest scores seen so far.
- The top of a min-heap is its smallest element.
- That smallest element of the top k scores is the `k`th largest score.

---

## Logic Explanation

1. Create a min-heap (smallest value on top).
2. For every score, push it into the heap.
3. If the heap size becomes more than `k`, remove the top. This removes the smallest score, which can never be the `k`th largest again.
4. After this, the heap has at most `k` scores. The top of the heap is the `k`th largest score.
5. The constructor does the same work for each number in `nums`.
6. `add(val)` pushes `val`, trims the heap to size `k`, and returns the top.

This problem guarantees that at least `k` scores exist when `add` is called, so the heap always has `k` elements at that time.

---

## Code

```cpp
class KthLargest {
private:
    int k;   // member variable: remembered by the object after the constructor ends
    // Min-heap: the smallest score is always on top
    priority_queue<int, vector<int>, greater<int>> minHeap;

    // Push a score and keep only the k largest scores
    void addToHeap(int score) {
        minHeap.push(score);

        if ((int)minHeap.size() > k) {   // here k is the member variable
            minHeap.pop();               // remove the smallest score
        }
    }

public:
    KthLargest(int k, vector<int>& nums) {   // here k is the parameter
        this->k = k;   // copy the parameter into the member variable

        // Build the heap from the starting scores
        for (int score : nums) {
            addToHeap(score);
        }
    }

    int add(int val) {
        addToHeap(val);
        return minHeap.top();   // smallest of the top k = kth largest
    }
};
```

---

## Understanding `this->k = k;`

### The problem

There are **two different variables named `k`**:

- The **member variable** `k` (in `private:`). It belongs to the object and lives as long as the object lives. `addToHeap` uses it later.
- The **parameter** `k` (in the constructor brackets). It exists only while the constructor runs.

Inside the constructor, the name `k` means the parameter, because the parameter hides the member variable with the same name.

### What `this` is

`this` is a **pointer to the current object**.

- `this->k` means the `k` that belongs to this object (the member variable).
- `k` alone means the nearest `k` in scope (the constructor parameter).

```cpp
this->k = k;
//  ^         ^
//  member    parameter
//  (left)    (right)
```

It copies the value from the parameter into the member variable, so the object remembers `k` after the constructor ends.

### Example with `KthLargest obj(3, {4, 5, 8, 2});`

|Step|Parameter `k`|Member `this->k`|
|---|---|---|
|Constructor starts|3|not set yet (garbage value)|
|After `this->k = k;`|3|3|
|Constructor ends|gone|3 (kept in the object)|

### What happens without `this->`

```cpp
KthLargest(int k, vector<int>& nums) {
    k = k;   // wrong: assigns the parameter to itself
}
```

The member variable is never set, so `addToHeap` would use an uninitialized value and give wrong results.

### Two other ways to write it

**1. Use different names:**

```cpp
int maxSize;                      // member variable

KthLargest(int k, vector<int>& nums) {
    maxSize = k;                  // no confusion
}
```

**2. Use a member initializer list:**

```cpp
KthLargest(int k, vector<int>& nums) : k(k) {
    // k(k): the outside k is the member, the inside k is the parameter
}
```

All three ways give the same result.

---

## Dry Run 1

Input: `k = 3`, `nums = [4, 5, 8, 2]`

**Constructor:**

|Score|Heap after push|Size > 3?|Heap after trim|
|---|---|---|---|
|4|{4}|No|{4}|
|5|{4, 5}|No|{4, 5}|
|8|{4, 5, 8}|No|{4, 5, 8}|
|2|{2, 4, 5, 8}|Yes, remove 2|{4, 5, 8}|

**Calls to `add`:**

|Call|Heap after push|Removed (size > 3)|Heap after trim|Return (top)|
|---|---|---|---|---|
|add(3)|{3, 4, 5, 8}|3|{4, 5, 8}|**4**|
|add(5)|{4, 5, 5, 8}|4|{5, 5, 8}|**5**|
|add(10)|{5, 5, 8, 10}|5|{5, 8, 10}|**5**|
|add(9)|{5, 8, 9, 10}|5|{8, 9, 10}|**8**|
|add(4)|{4, 8, 9, 10}|4|{8, 9, 10}|**8**|

Output: `[null, 4, 5, 5, 8, 8]`

## Dry Run 2 (with duplicates)

Input: `k = 4`, `nums = [7, 7, 7, 7, 8, 3]`

**Constructor:** the first four 7s fill the heap: {7, 7, 7, 7}. Then 8 is pushed and the smallest 7 is removed: {7, 7, 7, 8}. Then 3 is pushed and removed at once: {7, 7, 7, 8}.

|Call|Heap after push|Removed|Heap after trim|Return (top)|
|---|---|---|---|---|
|add(2)|{2, 7, 7, 7, 8}|2|{7, 7, 7, 8}|**7**|
|add(10)|{7, 7, 7, 8, 10}|7|{7, 7, 8, 10}|**7**|
|add(9)|{7, 7, 8, 9, 10}|7|{7, 8, 9, 10}|**7**|
|add(9)|{7, 8, 9, 9, 10}|7|{8, 9, 9, 10}|**8**|

Output: `[null, 7, 7, 7, 8]`

Duplicates are handled correctly because the heap keeps every copy of a score. Each copy counts as its own position in the sorted list.

---

## Complexity

Let `n` = length of `nums`.

|Part|Time|Reason|
|---|---|---|
|Constructor|O(n log k)|`n` pushes, each push or pop costs O(log k) because the heap never grows beyond k + 1|
|`add`|O(log k)|one push and at most one pop|
|Space|O(k)|the heap stores at most k scores|

---

## Key Points to Remember

- "kth largest" means use a **min-heap of size k**. For "kth smallest", use a max-heap of size k.
- The heap size stays at `k`, so operations cost O(log k), not O(log n).
- The top of the heap is the answer, so reading it is O(1).
- When a constructor parameter has the same name as a member variable, use `this->k = k;` (or an initializer list) to set the member variable.