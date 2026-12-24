Six problems in one place: Two Sum II, K Diff Pairs, Find K Closest Elements, Triplet Min Max Difference, Subarray Sum K, K Pairs with Smallest Sum.

## 1. Quick Comparison

|Problem|Input|Pattern|Pointers / tools|Time|Space|
|---|---|---|---|---|---|
|Two Sum II|one sorted array|two pointers, opposite ends|`left`, `right`|O(n)|O(1)|
|K Diff Pairs|any array (sort first)|two pointers, same direction|`left`, `right`|O(n log n)|O(1)|
|Find K Closest Elements|one sorted array|shrinking window|`left`, `right`|O(n - k)|O(1)|
|Triplet Min Max Difference|three sorted arrays|one pointer per array|`pa`, `pb`, `pc`|O(a + b + c)|O(1)|
|Subarray Sum K|any array (negatives allowed)|prefix sum + hash map|`prefixSum`, `prefixCount`|O(n)|O(n)|
|K Pairs with Smallest Sum|two sorted arrays|min-heap, one pointer per row|`minHeap`, `(sum, i, j)`|O(k log k)|O(k)|

## 2. Similarities

- All of them depend on **order or running totals**: sorted order tells us which pointer to move, and prefix sums tell us what we need to look for.
- All of them use **one pass** and never check every pair.
- In every problem, each step **removes something that cannot be part of the answer** (a pointer moves, or a heap entry is used).
- Subarray Sum K with `k = 0` is the same idea as the Zero Sum Subarray notes (prefix sum seen before).
- Both "closest" style problems (Two Sum II, Find K Closest) compare the **left side and the right side** and move the worse one.

## 3. Differences

| Question                    | Answer by problem                                                                                                                                          |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Is sorting required?        | Two Sum II, K Closest, Triplet, K Pairs: already sorted. K Diff Pairs: sort first. Subarray Sum K: no sorting.                                             |
| Where do pointers start?    | Two Sum II: `0` and `n - 1`. K Diff Pairs: `0` and `1`. K Closest: `0` and `n - 1`. Triplet: all at `0`.                                                   |
| Which way do pointers move? | Two Sum II: toward each other. K Diff Pairs: both forward. K Closest: toward each other. Triplet: forward.                                                 |
| What decides the move?      | Two Sum II: sum compared to target. K Diff Pairs: difference compared to `k`. K Closest: which end is farther from `x`. Triplet: the smallest value moves. |
| What does it return?        | Two Sum II: indices. K Diff Pairs: count. K Closest: sub-array. Triplet: smallest difference. Subarray Sum K: count. K Pairs: list of pairs.               |
| Extra data structure?       | Only Subarray Sum K (hash map) and K Pairs (heap).                                                                                                         |

## 4. How to Choose the Pattern

1. Sorted array, find a **pair with a given sum** -> two pointers from both ends.
2. Find a pair with a given **difference** -> sort, then two pointers moving forward.
3. Choose a **window of size k** from a sorted array -> shrink from both ends.
4. **Several sorted arrays**, pick one from each -> one pointer per array, move the smallest.
5. **Subarray with a given sum** and negative numbers possible -> prefix sum with hash map.
6. Need the **k smallest combinations** -> min-heap, one pointer per row.

## 5. Memory Skeletons and Code

### 5.1 Two Sum II (Sorted)

Move rule: **small sum, move the small side; big sum, move the big side.**

```cpp
vector<int> twoSum(vector<int>& numbers, int target) {
    int left = 0;
    int right = numbers.size() - 1;

    while (left < right) {
        int currentSum = numbers[left] + numbers[right];

        if (currentSum == target) {
            return {left + 1, right + 1};   // 1-based indices
        } else if (currentSum < target) {
            left++;                         // need a bigger sum
        } else {
            right--;                        // need a smaller sum
        }
    }
    return {};
}
```

Dry run: `numbers = [2, 7, 11, 15]`, `target = 9`

|left|right|currentSum|Action|
|---|---|---|---|
|0|3|17|bigger, right--|
|0|2|13|bigger, right--|
|0|1|9|equal, return `[1, 2]`|

### 5.2 K Diff Pairs in Array

Count unique pairs whose absolute difference is exactly `k`.

Move rule: **difference too small, move `right`; too big, move `left`; equal, count and skip duplicates of `left`.**

```cpp
int findPairs(vector<int>& nums, int k) {
    sort(nums.begin(), nums.end());
    int size = nums.size();
    int left = 0;
    int right = 1;
    int pairCount = 0;

    while (left < size && right < size) {
        int difference = nums[right] - nums[left];

        if (left == right || difference < k) {
            right++;                        // need a bigger difference
        } else if (difference > k) {
            left++;                         // need a smaller difference
        } else {
            pairCount++;                    // found a unique pair
            left++;
            // skip duplicate values of left so the pair is not counted twice
            while (left < size && nums[left] == nums[left - 1]) {
                left++;
            }
        }
    }
    return pairCount;
}
```

Dry run: `nums = [3, 1, 4, 1, 5]`, `k = 2`, sorted: `[1, 1, 3, 4, 5]`

|left|right|difference|Action|pairCount|
|---|---|---|---|---|
|0|1|0|smaller, right++|0|
|0|2|2|equal, count, left becomes 1, duplicate, left becomes 2|1|
|2|2|0|same index, right++|1|
|2|3|1|smaller, right++|1|
|2|4|2|equal, count, left becomes 3|2|
|3|4|1|smaller, right++ (ends)|2|

Answer: `2` (pairs `(1, 3)` and `(3, 5)`)

### 5.3 Find K Closest Elements

Move rule: **remove the end that is farther from `x`. On a tie, remove the right end** (the smaller value is preferred).

```cpp
vector<int> findClosestElements(vector<int>& arr, int k, int x) {
    int left = 0;
    int right = arr.size() - 1;

    // shrink the window until exactly k elements remain
    while (right - left + 1 > k) {
        int leftDistance = x - arr[left];
        int rightDistance = arr[right] - x;

        if (leftDistance > rightDistance) {
            left++;                         // left end is farther
        } else {
            right--;                        // right end is farther or tie
        }
    }
    return vector<int>(arr.begin() + left, arr.begin() + right + 1);
}
```

Dry run: `arr = [1, 2, 3, 4, 5]`, `k = 4`, `x = 3`

|left|right|window size|leftDistance|rightDistance|Action|
|---|---|---|---|---|---|
|0|4|5|2|2|tie, right--|
|0|3|4|stop|stop|size equals k|

Answer: `[1, 2, 3, 4]`

### 5.4 Triplet Min Max Difference (Three Sorted Arrays)

Pick one element from each array to minimise `max - min`.

Move rule: **always move the pointer that points to the smallest value.**

```cpp
int minTripletDifference(vector<int>& A, vector<int>& B, vector<int>& C) {
    int pa = 0, pb = 0, pc = 0;
    int bestDifference = INT_MAX;

    while (pa < A.size() && pb < B.size() && pc < C.size()) {
        int a = A[pa];
        int b = B[pb];
        int c = C[pc];

        int maxValue = max({a, b, c});
        int minValue = min({a, b, c});

        bestDifference = min(bestDifference, maxValue - minValue);

        // only moving the smallest value can reduce the difference
        if (minValue == a) {
            pa++;
        } else if (minValue == b) {
            pb++;
        } else {
            pc++;
        }
    }
    return bestDifference;
}
```

Dry run: `A = [1, 4, 10]`, `B = [2, 15, 20]`, `C = [10, 12]`

|pa|pb|pc|a, b, c|max - min|bestDifference|Move|
|---|---|---|---|---|---|---|
|0|0|0|1, 2, 10|9|9|pa (1 is smallest)|
|1|0|0|4, 2, 10|8|8|pb (2 is smallest)|
|1|1|0|4, 15, 10|11|8|pa (4 is smallest)|
|2|1|0|10, 15, 10|5|5|pa (10 is smallest), pa reaches end|

Answer: `5`

### 5.5 Subarray Sum K

Count subarrays whose sum is exactly `k`. Negative numbers are allowed.

Move rule: **look for `prefixSum - k` in the map, then store the current `prefixSum`.**

```cpp
int subarraySum(vector<int>& nums, int k) {
    unordered_map<int, int> prefixCount;    // prefix sum -> how many times seen
    prefixCount[0] = 1;         // empty prefix, for subarrays starting at index 0

    int prefixSum = 0;
    int subarrayCount = 0;

    for (int num : nums) {
        prefixSum += num;

        int neededPrefix = prefixSum - k;   // earlier prefix that gives sum k
        if (prefixCount.find(neededPrefix) != prefixCount.end()) {
            subarrayCount += prefixCount[neededPrefix];
        }

        prefixCount[prefixSum]++;           // store AFTER checking
    }
    return subarrayCount;
}
```

Dry run: `nums = [1, 2, 3]`, `k = 3`

|num|prefixSum|neededPrefix|Found in map?|subarrayCount|Map after step|
|---|---|---|---|---|---|
|start|0|-|-|0|`{0:1}`|
|1|1|-2|No|0|`{0:1, 1:1}`|
|2|3|0|Yes (1 time)|1|`{0:1, 1:1, 3:1}`|
|3|6|3|Yes (1 time)|2|`{0:1, 1:1, 3:1, 6:1}`|

Answer: `2` (subarrays `[1, 2]` and `[3]`)

### 5.6 K Pairs with Smallest Sum

Two sorted arrays. Return the `k` pairs `(nums1[i], nums2[j])` with the smallest sums.

Move rule: **pop the smallest, then push the next pair from the same row (`j + 1`).**

```cpp
vector<vector<int>> kSmallestPairs(vector<int>& nums1, vector<int>& nums2, int k) {
    // heap entry: (pairSum, i, j). Smallest pairSum is on top.
    using Entry = tuple<int, int, int>;
    priority_queue<Entry, vector<Entry>, greater<Entry>> minHeap;

    // one pointer per row: start every row at j = 0
    for (int i = 0; i < min((int)nums1.size(), k); i++) {
        minHeap.push({nums1[i] + nums2[0], i, 0});
    }

    vector<vector<int>> result;

    while (k > 0 && !minHeap.empty()) {
        auto [pairSum, i, j] = minHeap.top();
        minHeap.pop();

        result.push_back({nums1[i], nums2[j]});
        k--;

        // move the pointer of this row one step forward
        if (j + 1 < (int)nums2.size()) {
            minHeap.push({nums1[i] + nums2[j + 1], i, j + 1});
        }
    }
    return result;
}
```

Dry run: `nums1 = [1, 7, 11]`, `nums2 = [2, 4, 6]`, `k = 3`

|Step|Heap (pairSum, i, j) before pop|Popped|Pair added|Pushed|
|---|---|---|---|---|
|start|(3,0,0) (9,1,0) (13,2,0)|-|-|-|
|1|(3,0,0) (9,1,0) (13,2,0)|(3,0,0)|`[1, 2]`|(5,0,1)|
|2|(5,0,1) (9,1,0) (13,2,0)|(5,0,1)|`[1, 4]`|(7,0,2)|
|3|(7,0,2) (9,1,0) (13,2,0)|(7,0,2)|`[1, 6]`|nothing, `j + 1` is out of range|

Answer: `[[1, 2], [1, 4], [1, 6]]`

## 6. One-Line Move Rules (learn these first)

| Problem        | Rule                                                       |
| -------------- | ---------------------------------------------------------- |
| Two Sum II     | small sum, move left; big sum, move right                  |
| K Diff Pairs   | small difference, move right; big difference, move left    |
| K Closest      | remove the end that is farther from `x`; tie removes right |
| Triplet        | move the pointer of the smallest value                     |
| Subarray Sum K | check `prefixSum - k`, then store `prefixSum`              |
| K Pairs        | pop smallest, push next `j` of the same row                |

## 7. Variable Names to Remember

- Two pointers: `left`, `right`, `currentSum`
- K Diff Pairs: `difference`, `pairCount`
- K Closest: `leftDistance`, `rightDistance`
- Triplet: `pa`, `pb`, `pc`, `maxValue`, `minValue`, `bestDifference`
- Subarray Sum K: `prefixSum`, `prefixCount`, `neededPrefix`, `subarrayCount`
- K Pairs: `minHeap`, `Entry`, `pairSum`, `i`, `j`, `result`

## 8. Common Mistakes

- Two Sum II: returning 0-based indices. The problem needs 1-based.
- K Diff Pairs: forgetting `left == right` check, or forgetting to skip duplicates (the count becomes too big).
- K Closest: using `>=` instead of `>`, which breaks the tie rule.
- Triplet: moving the largest pointer instead of the smallest.
- Subarray Sum K: storing `prefixSum` in the map **before** checking. This gives wrong results when `k = 0`. Also forgetting `prefixCount[0] = 1`.
- K Pairs: pushing all `n * m` pairs into the heap, instead of one entry per row.

## 9. Self-Test

1. Without looking, write the six one-line move rules.
2. Write Two Sum II and Find K Closest side by side. What is the same in the loop? What is different?
3. Why does the Triplet problem move the smallest pointer and not the largest?
4. Why does Subarray Sum K need a hash map, while Two Sum II does not?
5. In K Pairs, why is it enough to start with only `min(nums1.size(), k)` rows?