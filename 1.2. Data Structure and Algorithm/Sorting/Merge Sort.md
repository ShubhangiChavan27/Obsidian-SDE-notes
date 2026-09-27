## Logic Explanation

Merge sort is a "divide and conquer" algorithm. Instead of sorting the whole array directly, it breaks the array into smaller pieces, sorts those pieces, and then joins them back together in sorted order.

Step-by-step idea:

1. If the array (or part of the array) has one element or less, it is already sorted. This is the stopping condition.
2. Otherwise, find the middle point and split the array into two halves.
3. Recursively sort the left half.
4. Recursively sort the right half.
5. Merge the two sorted halves into a single sorted array.

The real work happens in the merge step, where we combine two already-sorted halves into one sorted sequence, by repeatedly picking the smaller of the two front elements.

## Code (C++)

```cpp
void mergeSort(vector<int>& arr, int l, int r) {
    // Base case: a single element (or empty range) is already sorted
    if (l >= r) return;

    int mid = (l + r) / 2;

    // Sort the left half
    mergeSort(arr, l, mid);
    // Sort the right half
    mergeSort(arr, mid + 1, r);
    // Merge the two sorted halves
    merge(arr, l, mid, r);
}

void merge(vector<int>& arr, int l, int mid, int r) {
    vector<int> temp;          // temporary array to hold merged result
    int left = l;              // pointer for left half
    int right = mid + 1;       // pointer for right half

    // Compare elements from both halves and add the smaller one to temp
    while (left <= mid && right <= r) {
        if (arr[left] <= arr[right]) {
            temp.push_back(arr[left]);
            left++;
        } else {
            temp.push_back(arr[right]);
            right++;
        }
    }

    // Copy any remaining elements from the left half
    while (left <= mid) {
        temp.push_back(arr[left]);
        left++;
    }

    // Copy any remaining elements from the right half
    while (right <= r) {
        temp.push_back(arr[right]);
        right++;
    }

    // Copy the merged (sorted) elements back into the original array
    for (int i = l; i <= r; i++) {
        arr[i] = temp[i - l];
    }
}
```

## Dry Run

Input: `arr = [4, 1, 3, 9, 7]`

**Splitting phase:**

|Step|Range split into|
|---|---|
|1|[4, 1, 3] and [9, 7]|
|2|[4, 1] and [3]|
|3|[4] and [1]|
|4|[9] and [7]|

**Merging phase (bottom to top):**

|Step|Merge|Result|
|---|---|---|
|1|[4] + [1]|[1, 4]|
|2|[1, 4] + [3]|[1, 3, 4]|
|3|[9] + [7]|[7, 9]|
|4|[1, 3, 4] + [7, 9]|[1, 3, 4, 7, 9]|

Final result: `[1, 3, 4, 7, 9]`

## Complexity

- **Time complexity:** O(n log n) in all cases (best, average, worst), because the array is always split into halves (log n splits) and each merge step takes O(n).
- **Space complexity:** O(n), since a temporary array is used to hold elements during merging.

## Related

- [[Insertion Sort]]
- [[Quick Sort]]
- [[Sorting Algorithms]]