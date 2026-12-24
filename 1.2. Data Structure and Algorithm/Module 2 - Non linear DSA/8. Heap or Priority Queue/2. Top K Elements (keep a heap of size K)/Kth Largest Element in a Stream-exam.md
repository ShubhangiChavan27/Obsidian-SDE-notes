tags: [dsa, heap, priority-queue, bosscoder] difficulty: medium

## Problem

Given an input stream `arr[]` of `n` integers, find the Kth largest element for each element in the stream. If the Kth largest element does not exist, return `-1`.

**Example 1**

- Input: `k = 4`, `n = 6`,             `arr[] = {1, 2, 3, 4, 5, 6}`
- Output: `-1 -1 -1 1 2 3`

**Example 2**

- Input: `k = 1`, `n = 2`,             `arr[] = {3, 4}`
- Output: `3 4`

The output is `3` for the first element because **k = 1**, not k = 2.
The answer is `-1` only when the stream has **fewer than k elements**. 
Here is how it works for `k = 1`:
1. **First element is 3.** The stream so far is `{3}`. It has 1 element, and we need the 1st largest. The 1st largest of `{3}` is `3`, so the answer is `3`.
2. **Second element is 4.** The stream so far is `{3, 4}`. The 1st largest (the maximum) is `4`, so the answer is `4`.

Result: `3 4`
## Logic Explanation

We need the Kth largest number after each new element arrives.

**Main idea:** keep a **min-heap** that holds only the `k` largest numbers seen so far.

- A min-heap keeps the smallest number at the top.
- If the heap has `k` numbers, and they are the `k` largest, then the smallest of them (the top) is exactly the Kth largest.

**Steps for each new number:**

1. Push the number into the min-heap.
2. If the heap size becomes more than `k`, remove the top (the smallest). Now the heap again holds only the `k` largest numbers.
3. If the heap size is less than `k`, the Kth largest does not exist yet, so add `-1` to the answer.
4. Otherwise, add the top of the heap to the answer.

**Why a min-heap and not a max-heap?** We only care about the smallest number among the top `k`. The min-heap gives this number in O(1) time, and it lets us remove the smallest extra number in O(log k) time.

## **1. First understand the core logic**

We use a **Min Heap of size K**.
Why a Min Heap?
We want to maintain the K largest elements seen so far. Among those K elements, we need the smallest one because that is the Kth largest.
Remember these three operations:

1  **PUSH** – Insert the current element into the heap.

2  **POP** – If heap size exceeds K, remove the smallest element.

3  **ANSWER** – If heap size is less than K, return -1; otherwise return heap.top().

Your memory sequence:

**PUSH → TRIM → CHECK → ANSWER**

## **2. Divide the code into 4 blocks**

**Block 1: Initialization** : **Result + MinHeap**
**Block 2: Traverse and insert** : Every incoming element enters the heap.
**Block 3: Maintain heap size** 
Why `size() > k`?
Because we want to ==🟡retain exactly K largest elements,== not K+1.
Why `pop()`?
Because the min-heap top is the smallest element, which we don't need.
**Block 4: Generate answer**
Memory hint:
- Not enough elements → `-1`
- Enough elements → `minHeap.top()`
Finally: return the result

**When do we remove an element from the heap?**  
When size > k
We retain at most K elements, so remove one when size exceeds K.

**Which element represents the Kth largest when heap size is K?**
minHeap.top() The ==🟡smallest among the K largest elements is the Kth largest.==

## Complexity

|Type|Value|Reason|
|---|---|---|
|Time|O(n log k)|Each of n numbers needs a push/pop on a heap of size at most k+1|
|Space|O(k)|The heap stores at most k+1 numbers|

## Code (C++)

```cpp
class KthLargestElement {
public:
    vector<int> solve(vector<int> input, int k) {
        vector<int> result;  // stores the answer for each position in the stream

        // min-heap: the smallest number is always at the top
        priority_queue<int, vector<int>, greater<int>> minHeap;

        for (int currentValue : input) {
            // Step 1: add the new number
            minHeap.push(currentValue);

            // Step 2: keep only the k largest numbers
            if ((int)minHeap.size() > k) {
                minHeap.pop();  // remove the smallest number
            }

            // Step 3 and 4: decide the answer for this position
            if ((int)minHeap.size() < k) {
                result.push_back(-1);  // fewer than k numbers so far
            } else {
                result.push_back(minHeap.top());  // top = kth largest
            }
        }

        return result;
    }
};
```

## Dry Run

Sample input: `k = 4`, `input = {1, 2, 3, 4, 5, 6}`

|Step|currentValue|Heap after push|Heap after pop (if size > 4)|Heap size|Value added to result|
|---|---|---|---|---|---|
|1|1|{1}|no pop|1|-1 (size < 4)|
|2|2|{1, 2}|no pop|2|-1 (size < 4)|
|3|3|{1, 2, 3}|no pop|3|-1 (size < 4)|
|4|4|{1, 2, 3, 4}|no pop|4|1 (top)|
|5|5|{1, 2, 3, 4, 5}|remove 1, heap = {2, 3, 4, 5}|4|2 (top)|
|6|6|{2, 3, 4, 5, 6}|remove 2, heap = {3, 4, 5, 6}|4|3 (top)|

Final result: `-1 -1 -1 1 2 3`, which matches the expected output.

**Second check:** `k = 1`, `input = {3, 4}`

1. Push 3, heap = {3}, size 1 is not less than 1, so add top `3`.
2. Push 4, heap = {3, 4}, size 2 is more than 1, so remove 3, heap = {4}. Add top `4`.

Result: `3 4`, which matches.

## Key Points to Remember

- "Kth largest" problems usually use a **min-heap of size k**.
- The heap top is the answer only when the heap has exactly `k` numbers.
- Cast `minHeap.size()` to `int` when comparing with `k`, to avoid a signed/unsigned comparison warning.