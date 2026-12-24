## Problem

Given an array `nums` and an integer `target`, return the indices of the two numbers that add up to `target`.

- Exactly one solution exists.
- The same element cannot be used twice.
- The answer can be in any order.
## Logic Explanation

The idea is the same as the Java version.

1. Sorting loses the original positions, but the problem needs **indices**.
2. So we store each number together with its original index. In C++ we use `pair<int, int>`: `first` is the value and `second` is the original index.
3. We sort the pairs by value. `sort` on pairs compares `first` first, which is what we want. Two-pointer technique requires the values to be **sorted**. So you need:
```
sort(pairs.begin(), pairs.end());
```
4. We use two pointers, `left` at the smallest value and `right` at the largest value:
    - `sum == target`: return the original indices.
    - `sum > target`: move `right` one step left (smaller sum).
    - `sum < target`: move `left` one step right (bigger sum).
5. We repeat while `left < right`.

## Complexity

| Part             | Cost           |
| ---------------- | -------------- |
| Sorting          | O(n log n)     |
| Two pointer scan | O(n)           |
| **Total time**   | **O(n log n)** |
| Extra space      | O(n)           |

## Code

```cpp
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        int n = nums.size();

        // Step 1: store (value, original index) for each number
        vector<pair<int, int>> pairs;   //Two pointer
        for (int i = 0; i < n; i++) {
            pairs.push_back({nums[i], i});
        }

        // Step 2: sort by value (pairs compare by first, then by second)
        sort(pairs.begin(), pairs.end());

        // Step 3: two pointers
        int left = 0;
        int right = n - 1;

        while (left < right) {
            int firstNum = pairs[left].first;
            int secondNum = pairs[right].first;
            int sum = firstNum + secondNum;

            if (sum == target) {
                // return the ORIGINAL indices
                return {pairs[left].second, pairs[right].second};
            } else if (sum > target) {
                right--;   // sum too big, need a smaller number
            } else {
                left++;    // sum too small, need a bigger number
            }
        }

  // The problem promises one answer, but we return an empty vector for safety
        return {};
    }
};
```

## Same Code with a Struct (closer to the teacher's Java)

Use this if you want a `Pair` class like in Java.

```cpp
struct Pair {
    int num;     // the value of the number
    int index;   // the original position in nums

    // Sort in increasing order of num (like compareTo in Java)
    bool operator<(const Pair& other) const {
        return num < other.num;
    }
};
```

Then build a `vector<Pair>`, call `sort(pairs.begin(), pairs.end())`, and use `.num` and `.index` instead of `.first` and `.second`.

## Dry Run

**Input:** `nums = [3, 2, 4]`, `target = 6`

**Step 1: build pairs** (value, index)

|i|nums[i]|pair|
|---|---|---|
|0|3|(3, 0)|
|1|2|(2, 1)|
|2|4|(4, 2)|

**Step 2: sort by value**

`[(2, 1), (3, 0), (4, 2)]`

**Step 3: two pointers**

|Round|left|right|firstNum|secondNum|sum|Compare with 6|Action|
|---|---|---|---|---|---|---|---|
|1|0|2|2|4|6|equal|return `{1, 2}`|

**Output:** `[1, 2]`. Check: `nums[1] + nums[2] = 2 + 4 = 6`.

**Second example:** `nums = [2, 7, 11, 15]`, `target = 9`

Sorted pairs: `[(2,0), (7,1), (11,2), (15,3)]`

| Round | left | right | sum         | Action                 |
| ----- | ---- | ----- | ----------- | ---------------------- |
| 1     | 0    | 3     | 2 + 15 = 17 | 17 > 9, so `right--`   |
| 2     | 0    | 2     | 2 + 11 = 13 | 13 > 9, so `right--`   |
| 3     | 0    | 1     | 2 + 7 = 9   | equal, return `{0, 1}` |

## Logic Explanation

1. If we sort the array, we lose the original positions of the numbers. But the problem needs **indices**, not values.
2. So we make a small class `Pair` that keeps two things together: the number (`num`) and its original index (`index`).
3. We sort the array of `Pair` objects by `num`.
4. Now we use two pointers on the sorted array:
    - `left` starts at the smallest number.
    - `right` starts at the largest number.
5. We add the two numbers:
    - If `sum == target`, we found the answer. We return the **original indices** stored in the pairs.
    - If `sum > target`, the sum is too big. We move `right` one step left to get a smaller number.
    - If `sum < target`, the sum is too small. We move `left` one step right to get a bigger number.
6. We repeat until `left` meets `right`.

Why it works: the array is sorted, so moving `right` left always makes the sum smaller, and moving `left` right always makes the sum bigger. We never skip a correct pair.

## Complexity

|Part|Cost|
|---|---|
|Sorting|O(n log n)|
|Two pointer scan|O(n)|
|**Total time**|**O(n log n)**|
|Extra space (Pair array)|O(n)|

A HashMap solution does the same job in O(n) time. The sorting method is still a good way to learn the two pointer idea.

## Code (as written by teacher, with the compile errors fixed)

```java
import java.util.*;

class Pair implements Comparable<Pair> {
    int num;    // the value of the number
    int index;  // the original position of the number in nums

    Pair(int first, int second) {
        this.num = first;
        this.index = second;
    }

    // Sort pairs in increasing order of num
    @Override
    public int compareTo(Pair other) {
        return Integer.compare(this.num, other.num);
    }
}

class Solution {
    public int[] twoSum(int[] nums, int target) {
        // Step 1: build the array of pairs (value + original index)
        Pair[] pairs = new Pair[nums.length];
        for (int i = 0; i < nums.length; i++) {
            pairs[i] = new Pair(nums[i], i);
        }

        // Step 2: sort by value
        Arrays.sort(pairs);

        // Step 3: two pointers
        int left = 0;
        int right = nums.length - 1;

        while (left < right) {
            int firstNum = pairs[left].num;
            int secondNum = pairs[right].num;
            int sum = firstNum + secondNum;

            if (sum == target) {
                // return the ORIGINAL indices
                return new int[] { pairs[left].index, pairs[right].index };
            } else if (sum > target) {
                right--;   // sum too big, need a smaller number
            } else {
                left++;    // sum too small, need a bigger number
            }
        }

        // The problem promises one answer, but Java needs a return here
        return new int[] {};
    }
}
```

## Dry Run

**Input:** `nums = [3, 2, 4]`, `target = 6`

**Step 1: build pairs** (value, index)

|i|nums[i]|pair|
|---|---|---|
|0|3|(3, 0)|
|1|2|(2, 1)|
|2|4|(4, 2)|

**Step 2: sort by value**

`[(2, 1), (3, 0), (4, 2)]`

**Step 3: two pointers**

|Round|left|right|firstNum|secondNum|sum|Compare with target 6|Action|
|---|---|---|---|---|---|---|---|
|1|0|2|2|4|6|equal|return `[1, 2]`|

**Output:** `[1, 2]`. Check: `nums[1] + nums[2] = 2 + 4 = 6`.

**A second example with more rounds:** `nums = [2, 7, 11, 15]`, `target = 9`

Sorted pairs: `[(2,0), (7,1), (11,2), (15,3)]`

|Round|left|right|sum|Action|
|---|---|---|---|---|
|1|0|3|2 + 15 = 17|17 > 9, so `right--`|
|2|0|2|2 + 11 = 13|13 > 9, so `right--`|
|3|0|1|2 + 7 = 9|equal, return `[0, 1]`|

## Problems in the Original Code

1. **Missing return type:** `public compareTo(Pair p)` must be `public int compareTo(Pair p)`. This is a compile error.
2. **Missing final return:** after the `while` loop, the method has no return statement. Java gives a compile error, even though the problem promises an answer.
3. **Missing import:** `Arrays` needs `import java.util.*;` (LeetCode adds this for you, but a normal Java file does not).
4. **compareTo never returns 0:** when two numbers are equal (for example `[3, 3]`), the code returns -1. This breaks the rule of `Comparable`. It is better to use `Integer.compare(a, b)`.
5. **Subtraction can overflow:** `this.num - p.num` can go outside the int range for very large or very small values. `Integer.compare` avoids this.

## Key Idea to Remember

When sorting loses the original positions, **store the index together with the value** before sorting.




## Java and C++ Differences

|Topic|Java|C++|
|---|---|---|
|Pair type|Custom `Pair` class with `Comparable`|`pair<int, int>` (already comparable)|
|Sorting|`Arrays.sort(arr)`|`sort(v.begin(), v.end())`|
|Return array|`new int[]{a, b}`|`{a, b}` for `vector<int>`|
|Empty result|`new int[]{}`|`{}`|