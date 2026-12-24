## Problem

Given a sorted array `arr[]` and a number `target`, find how many times `target` appears in the array.

> [!example] Example Input: `arr = [1, 1, 2, 2, 2, 2, 3]`, `target = 2` Output: `4`

## Logic

1. Create a hash map. The **key** is a number from the array. The **value** is how many times that number appears.
2. Go through the array one time. For each number, add 1 to its count in the map.
3. Look up `target` in the map.
    - If it is found, return its count.
    - If it is not found, return `0`.

> [!info] Why it is fast Looking up a key in `unordered_map` takes constant time on average. So after the counting step, the answer is found quickly.

## Code

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>
using namespace std;

// Returns how many times target appears in arr
int countOccurrences(const vector<int>& arr, int target) {
    // key = number, value = how many times it appears
    unordered_map<int, int> frequencyMap;

    // Step 1: count every number in the array
    for (int currentNumber : arr) {
        frequencyMap[currentNumber]++;
    }

    // Step 2: look for the target in the map
    auto foundIterator = frequencyMap.find(target);

    // Target is not in the array
    if (foundIterator == frequencyMap.end()) {
        return 0;
    }

    // Target is in the array, return its count
    return foundIterator->second;
}

int main() {
    vector<int> arr = {1, 1, 2, 2, 2, 2, 3};
    int target = 2;

    int result = countOccurrences(arr, target);
    cout << "Occurrences of " << target << " = " << result << endl;

    return 0;
}
```

## Dry Run

For `arr = [1, 1, 2, 2, 2, 2, 3]`:

|Step|Number read|Map after step|
|---|---|---|
|1|1|{1: 1}|
|2|1|{1: 2}|
|3|2|{1: 2, 2: 1}|
|4|2|{1: 2, 2: 2}|
|5|2|{1: 2, 2: 3}|
|6|2|{1: 2, 2: 4}|
|7|3|{1: 2, 2: 4, 3: 1}|

Look up `2` in the map. The result is `4`.

## Complexity

- **Time:** O(n), because each element is read one time.
- **Space:** O(k), where k is the number of different values in the array.

## Better Method for Sorted Arrays

The HashMap method works for any array, but it does not use the fact that the array is **sorted**. For a sorted array, binary search is better. Find the first position and the last position of `target`. The count is the difference between them.

```cpp
#include <vector>
#include <algorithm>
using namespace std;

// Uses binary search on a sorted array
int countOccurrencesSorted(const vector<int>& arr, int target) {
    // first position where value is >= target
    auto firstPosition = lower_bound(arr.begin(), arr.end(), target);

    // first position where value is > target
    auto afterLastPosition = upper_bound(arr.begin(), arr.end(), target);

    // distance between the two positions is the count
    return afterLastPosition - firstPosition;
}
```

|Method|Time|Extra space|
|---|---|---|
|HashMap|O(n)|O(k)|
|Binary search|O(log n)|O(1)|

## Key Points

- A HashMap counts frequency for any array, sorted or not.
- If the array is sorted, use `lower_bound` and `upper_bound` for a faster answer.
- Always handle the case where `target` is not present (return `0`).

## Related

- [[Binary Search]] 
- [[1. Find First and Last Position of Element in Sorted Array]]
- [[Frequency Count Using HashMap]]