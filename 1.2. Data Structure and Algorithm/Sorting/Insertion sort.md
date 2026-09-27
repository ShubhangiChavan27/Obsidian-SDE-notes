## Logic Explanation

Insertion sort builds the sorted array one element at a time. It works the same way you would sort playing cards in your hand.

Step-by-step idea:

1. Start from the second element (index 1), because a single element (index 0) is already "sorted" by itself.
2. Take this element and call it the `key`.
3. Compare the `key` with the elements before it (to its left).
4. If an element to the left is bigger than the `key`, shift that element one position to the right. This makes room for the `key`.
5. Keep shifting until you find an element smaller than or equal to the `key`, or you reach the start of the array.
6. Place the `key` in that empty position.
7. Repeat this for every element until the end of the array.

After each pass, the part of the array to the left becomes fully sorted, and it grows by one element each time.

## Code (C++)

```cpp
void insertionSort(int arr[], int n) {
    // Start from the second element, since the first one is already sorted alone
    for (int i = 1; i < n; i++) {
        int key = arr[i];   // element we want to place in the correct position
        int j = i - 1;      // start comparing from the element just before key

        // Shift elements that are greater than key one step to the right
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }

        // Place key in its correct position
        arr[j + 1] = key;
    }
}
```

## Dry Run

Input: `arr = [4, 1, 3, 9, 7]`

| Pass | key | Array after pass |
| ---- | --- | ---------------- |
| i=1  | 1   | [1, 4, 3, 9, 7]  |
| i=2  | 3   | [1, 3, 4, 9, 7]  |
| i=3  | 9   | [1, 3, 4, 9, 7]  |
| i=4  | 7   | [1, 3, 4, 7, 9]  |

Final result: `[1, 3, 4, 7, 9]`

## Complexity

- **Time complexity:** O(n^2) in the worst and average case, because for each element we may need to shift many elements to the left.
- **Space complexity:** O(1), since the sorting is done in place, without using extra arrays.

## Related

- [[Selection Sort]]
- [[Bubble Sort]]
- [[Sorting Algorithms]]