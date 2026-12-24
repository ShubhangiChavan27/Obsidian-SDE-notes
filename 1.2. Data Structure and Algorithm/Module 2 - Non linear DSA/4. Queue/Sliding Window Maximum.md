---

tags:

- dsa
- cpp
- sliding-window
- deque
- monotonic-deque aliases:
- max sliding window
- sliding window maximum

---
## Problem

You are given an array `nums` and a window size `k`. The window starts at the left end of the array and moves right by one position each time. You can only see the `k` numbers inside the window. Return the maximum of every window.

Example 1:

```
Input:  nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]
```

Example 2:

```
Input:  nums = [1], k = 1
Output: [1]
```

## Simple Approach (Brute Force)

- For every window, loop over its `k` elements and find the maximum.
- There are `n - k + 1` windows, so the time is **O(n * k)**.
- This is too slow when `n` and `k` are large, so we need a better method.

## Better Approach: Monotonic Deque

### Idea

Use a **deque** (double-ended queue) that stores **indexes** of the array, not values. We keep the deque so that the values at those indexes are in **decreasing order** from front to back.

Because of this rule, the **front of the deque always holds the index of the maximum of the current window**.

### Logic Explanation

For each index `i`, do three steps:

1. **Remove old indexes from the front.** If the front index is `i - k` or smaller, it is outside the window now, so remove it.
2. **Remove smaller values from the back.** While the value at the back index is **less than or equal to** `nums[i]`, remove it. These elements can never be a maximum again, because `nums[i]` is larger and will stay in the window longer than they will.
3. **Add the current index `i` at the back.**

After this, if `i >= k - 1`, the first window is complete. Save `nums[front]` as the answer for this window.

### Why store indexes and not values?

We need the index to know when an element has left the window (step 1). With the index we can also read the value from `nums`.

### Complexity

- **Time: O(n).** Each index is added to the deque once and removed once.
- **Space: O(k).** The deque never holds more than `k` indexes.

## Code

```cpp
#include <iostream>
#include <vector>
#include <deque>
using namespace std;

vector<int> maxSlidingWindow(vector<int>& nums, int k) {
    vector<int> result;          // maximum of each window
    deque<int> indexes;          // indexes of useful elements, values in decreasing order

    for (int i = 0; i < (int)nums.size(); i++) {
        // Step 1: remove the front index if it is outside the window
        if (!indexes.empty() && indexes.front() <= i - k) {
            indexes.pop_front();
        }

        // Step 2: remove indexes whose values are not larger than the new value
        while (!indexes.empty() && nums[indexes.back()] <= nums[i]) {
            indexes.pop_back();
        }

        // Step 3: add the current index
        indexes.push_back(i);

        // The first full window is complete when i reaches k - 1
        if (i >= k - 1) {
            result.push_back(nums[indexes.front()]);
        }
    }
    return result;
}

int main() {
    vector<int> nums = {1, 3, -1, -3, 5, 3, 6, 7};
    int k = 3;

    vector<int> answer = maxSlidingWindow(nums, k);

    for (int value : answer) {
        cout << value << " ";
    }
    cout << endl;
    return 0;
}
```

## Dry Run

Sample input: `nums = [1, 3, -1, -3, 5, 3, 6, 7]`, `k = 3`

The deque shows **indexes** from front to back. The value of each index is in brackets.

|i|nums[i]|Step 1: remove front?|Step 2: remove from back|Deque after (indexes)|Output|
|---|---|---|---|---|---|
|0|1|deque is empty|nothing|[0] (values 1)|none (i < 2)|
|1|3|front 0 <= -2? no|nums[0]=1 <= 3, remove 0|[1] (values 3)|none (i < 2)|
|2|-1|front 1 <= -1? no|nums[1]=3 > -1, stop|[1, 2] (values 3, -1)|**3**|
|3|-3|front 1 <= 0? no|nums[2]=-1 > -3, stop|[1, 2, 3] (values 3, -1, -3)|**3**|
|4|5|front 1 <= 1? yes, remove 1|nums[3]=-3 <= 5, remove 3; nums[2]=-1 <= 5, remove 2|[4] (values 5)|**5**|
|5|3|front 4 <= 2? no|nums[4]=5 > 3, stop|[4, 5] (values 5, 3)|**5**|
|6|6|front 4 <= 3? no|nums[5]=3 <= 6, remove 5; nums[4]=5 <= 6, remove 4|[6] (values 6)|**6**|
|7|7|front 6 <= 4? no|nums[6]=6 <= 7, remove 6|[7] (values 7)|**7**|

**Output:**

```
3 3 5 5 6 7
```

This matches the expected answer `[3,3,5,5,6,7]`.

Check with Example 2: `nums = [1]`, `k = 1`.

- i = 0: the deque is empty, so add index 0. Since `i >= k - 1` (0 >= 0), output `nums[0] = 1`.
- Result: `[1]`.

## Edge Cases

- `k = 1`: every element is its own window, so the answer is the array itself.
- `k = n`: only one window, so the answer is a single value, the maximum of the whole array.
- Equal values: we remove values that are **less than or equal to** the new one, so the newer index is kept. It stays in the window longer, so this is safe.
- Negative numbers: the logic only compares values, so negative numbers work in the same way.

## Key Points

- The deque stores **indexes**, with values in decreasing order.
- The **front** is always the maximum of the current window.
- Remove from the **front** when the index leaves the window; remove from the **back** when a larger value arrives.
- Every index enters and leaves the deque at most once, so the total time is O(n).