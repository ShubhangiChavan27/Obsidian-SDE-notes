## Why Duplicates Are a Problem

If the same number appears many times, the same pair can be added many times.

Example: `arr1 = [1, 1, 2, 4]`, `arr2 = [5, 7, 8, 8]`, `target = 9`.

The pair `(1, 8)` can be found twice, once for each `1`. But the answer should show `(1, 8)` only once.
https://www.geeksforgeeks.org/problems/find-all-pairs-whose-sum-is-x5808/1
## What the Failed Test Shows

**Input:** `target = 9`, `arr1 = [1, 2, 4, 5, 7, 4]`, `arr2 = [5, 6, 3, 4, 8, 4]`

||Output|
|---|---|
|Your code|`1 8, 4 5, 5 4`|
|Expected|`1 8, 4 5, 4 5, 5 4, 5 4`|

The expected answer has **repeated pairs**. The problem wants one pair for **every combination of positions** whose sum is the target:

- `4` appears 2 times in `arr1`, and `5` appears 1 time in `arr2`. So `(4, 5)` appears 2 × 1 = **2 times**.
- `5` appears 1 time in `arr1`, and `4` appears 2 times in `arr2`. So `(5, 4)` appears 1 × 2 = **2 times**.
- `(1, 8)` appears 1 × 1 = **1 time**.

So the "skip all copies" step was wrong for this problem. Earlier I assumed each pair should be saved once. The test shows that is not what the problem asks.

## Logic Explanation

Sort both arrays and use two pointers as before. The only change is what we do after a match.

1. Sort both arrays.
2. Put `left` at the start of `arr1` and `right` at the end of `arr2`.
3. When `sum == target`: follow point 3.1
4. When `sum > target`, move `right` back. When `sum < target`, move `left` forward.

3.1. When `sum == target`:
1. Let `u = arr1[left]` and `v = arr2[right]`.
2. Count how many copies of `u` are in `arr1` from `left` forward. Call it `countU`. Move `left` past all of them.
3. Count how many copies of `v` are in `arr2` from `right` backward. Call it `countV`. Move `right` past all of them.
4. Save the pair `(u, v)` exactly `countU * countV` times.

Why multiply: 
Every copy of `u` can pair with every copy of `v`, and all of these pairs have the sum `target`.  
The other cases stay the same: if `sum > target`, do `right--`. If `sum < target`, do `left++`.
The pairs are in increasing order of `u` because `left` only moves forward.

## Complexity

|Part|Cost|
|---|---|
|Sort both arrays|O(n log n + m log m)|
|Two pointer scan|O(n + m)|
|Writing the answer|O(k), where k is the number of pairs|

## Code (C++)

```cpp
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    vector<pair<int, int>> allPairs(int target, vector<int>& arr1, vector<int>& arr2) {
        // Sort both arrays
        sort(arr1.begin(), arr1.end());
        sort(arr2.begin(), arr2.end());

        vector<pair<int, int>> answer;

        int left = 0;
        int right = (int)arr2.size() - 1;

        while (left < (int)arr1.size() && right >= 0) {
            int sum = arr1[left] + arr2[right];

            if (sum == target) {
                int u = arr1[left];
                int v = arr2[right];

                // Count the copies of u in arr1, and move left past them
                int countU = 0;
                while (left < (int)arr1.size() && arr1[left] == u) {
                    countU++;
                    left++;
                }

                // Count the copies of v in arr2, and move right past them
                int countV = 0;
                while (right >= 0 && arr2[right] == v) {
                    countV++;
                    right--;
                }

                // Every copy of u pairs with every copy of v
                for (int i = 0; i < countU * countV; i++) {
                    answer.push_back({u, v});
                }
            } else if (sum > target) {
                right--;   // sum too big, need a smaller number from arr2
            } else {
                left++;    // sum too small, need a bigger number from arr1
            }
        }

        return answer;
    }
};
```

## Another Way: Count with a Hash Map

```cpp
#include <vector>
#include <algorithm>
#include <unordered_map>
using namespace std;

class Solution {
public:
    vector<pair<int, int>> allPairs(int target, vector<int>& arr1, vector<int>& arr2) {
        // Count how many times each number appears in arr2
        unordered_map<int, int> countInArr2;
        for (int value : arr2) {
            countInArr2[value]++;
        }

        // Sort arr1, so the pairs come in increasing order of u
        sort(arr1.begin(), arr1.end());

        vector<pair<int, int>> answer;
        for (int u : arr1) {
            int needed = target - u;
            auto found = countInArr2.find(needed);
            if (found != countInArr2.end()) {
                // Save the pair once for each copy of needed in arr2
                for (int i = 0; i < found->second; i++) {
                    answer.push_back({u, needed});
                }
            }
        }
        return answer;
    }
};
```

Here, each copy of `u` in `arr1` is visited one by one, so the copies of `u` are counted by the loop itself. The number of copies of `needed` comes from the map.

## Dry Run (Two Pointers)

**Input:** `target = 9`, `arr1 = [1, 2, 4, 5, 7, 4]`, `arr2 = [5, 6, 3, 4, 8, 4]`

**After sorting:**

- `arr1 = [1, 2, 4, 4, 5, 7]`
- `arr2 = [3, 4, 4, 5, 6, 8]`

|Round|left|right|arr1[left]|arr2[right]|sum|Compare with 9|Action|
|---|---|---|---|---|---|---|---|
|1|0|5|1|8|9|equal|countU = 1, countV = 1. Add (1, 8) once. left = 1, right = 4|
|2|1|4|2|6|8|smaller|left = 2|
|3|2|4|4|6|10|bigger|right = 3|
|4|2|3|4|5|9|equal|countU = 2 (two 4s), countV = 1. Add (4, 5) 2 times. left = 4, right = 2|
|5|4|2|5|4|9|equal|countU = 1, countV = 2 (two 4s). Add (5, 4) 2 times. left = 5, right = 0|
|6|5|0|7|3|10|bigger|right = -1. Stop|

**Output:** `(1, 8), (4, 5), (4, 5), (5, 4), (5, 4)`.

This is the same as the expected output: `1 8, 4 5, 4 5, 5 4, 5 4`.

## Dry Run (Hash Map)

**Count map of `arr2`:** `{5: 1, 6: 1, 3: 1, 4: 2, 8: 1}`

**Sorted `arr1`:** `[1, 2, 4, 4, 5, 7]`

|u|needed = 9 - u|Times needed appears in arr2|Pairs added|
|---|---|---|---|
|1|8|1|(1, 8)|
|2|7|0|none|
|4|5|1|(4, 5)|
|4|5|1|(4, 5)|
|5|4|2|(5, 4), (5, 4)|
|7|2|0|none|

**Output:** `(1, 8), (4, 5), (4, 5), (5, 4), (5, 4)`. This is also correct.

## About the GeeksforGeeks Suggestion

The suggestion says to save only unique pairs. That advice does not match this problem. Your failing test showed that the expected output has repeated pairs (`4 5, 4 5` and `5 4, 5 4`). So `countU * countV` is the correct number of times to save a pair. Sorting is also needed, because the two pointer method works only on sorted arrays and gives the pairs in increasing order of `u`.

## Logic Explanation

1. Sort both arrays.
2. Put `left` at the start of `arr1` and `right` at the end of `arr2`.
3. If `sum == target`: count the copies of `u` in `arr1` (`countU`) and the copies of `v` in `arr2` (`countV`), move both pointers past the copies, and save `(u, v)` exactly `countU * countV` times.
4. If `sum > target`: `right--`. If `sum < target`: `left++`.


## Dry Run

**Input:** `target = 9`, `arr1 = [1, 2, 4, 5, 7, 4]`, `arr2 = [5, 6, 3, 4, 8, 4]`

**After sorting:** `arr1 = [1, 2, 4, 4, 5, 7]`, `arr2 = [3, 4, 4, 5, 6, 8]`

The three matches in the run are the same in both versions. The difference is how many times each pair is saved.

|Match|u|v|countU|countV|Saved by extra line|Saved by for loop|Total with extra line|Total after fix|
|---|---|---|---|---|---|---|---|---|
|1|1|8|1|1|1|1|2|1|
|2|4|5|2|1|1|2|3|2|
|3|5|4|1|2|1|2|3|2|

**Your code with the extra line:** `(1,8), (1,8), (4,5), (4,5), (4,5), (5,4), (5,4), (5,4)` (8 pairs, wrong)

**After removing the extra line:** `(1,8), (4,5), (4,5), (5,4), (5,4)` (5 pairs, correct)

## Key Idea to Remember

When you change the way pairs are saved, check that the old `push_back` line is removed. Each pair should be saved in only one place.