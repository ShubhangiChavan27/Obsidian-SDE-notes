## Problem

Two sorted arrays `nums1` and `nums2`, and an integer `k`. Return the `k` pairs `(u, v)` with the smallest sums, where `u` is from `nums1` and `v` is from `nums2`.

## Can We Use Hash Map or Two Pointers?

- **Hash map: no.** A hash map is good when we look for one exact value (for example, "does `target - x` exist?"). Here we do not look for a value. We need the pairs in **order of sum**, and a hash map has no order.
- **Two pointers: no.** The pairs form a grid. After `(1, 2)`, the next smallest pair can be `(1, 4)` or `(7, 2)`. One pair of pointers moves along one path and cannot compare both.

But there are two simpler approaches that need no heap.

---
## Approach 1: Brute Force (Generate All, Sort, Take k)

### Logic Explanation

1. Make every possible pair, and store it with its sum as `{sum, value1, value2}`.
2. Sort all pairs. A vector of vectors is sorted by the first number (the sum) first.
3. Take the first `k` pairs.

### Code (C++)

```cpp
class Solution {
public:
    vector<vector<int>> kSmallestPairs(vector<int>& nums1, vector<int>& nums2, int k) {
        // Each entry: {sum, value from nums1, value from nums2}
        vector<vector<int>> allPairs;

        for (int value1 : nums1) {
            for (int value2 : nums2) {
                allPairs.push_back({value1 + value2, value1, value2});
            }
        }

        // Sorts by sum first (then by value1, then by value2)
        sort(allPairs.begin(), allPairs.end());

        vector<vector<int>> result;
        int pairsToTake = min(k, (int)allPairs.size());

        for (int i = 0; i < pairsToTake; i++) {
            result.push_back({allPairs[i][1], allPairs[i][2]});
        }

        return result;
    }
};
```

### Dry Run

Input: `nums1 = [1, 7, 11]`, `nums2 = [2, 4, 6]`, `k = 3`

**Step 1: all pairs as {sum, value1, value2}**

`{3,1,2}`, `{5,1,4}`, `{7,1,6}`, `{9,7,2}`, `{11,7,4}`, `{13,7,6}`, `{13,11,2}`, `{15,11,4}`, `{17,11,6}`

**Step 2: after sorting by sum** (the list above is already in order here)

**Step 3: take the first 3**

|i|allPairs[i]|Added to result|
|---|---|---|
|0|{3, 1, 2}|[1, 2]|
|1|{5, 1, 4}|[1, 4]|
|2|{7, 1, 6}|[1, 6]|

Result: `[[1, 2], [1, 4], [1, 6]]`

### Complexity

- Time: O(n * m * log(n * m)), where `n` and `m` are the sizes of the two arrays.
- Space: O(n * m).
- This is correct but too slow when the arrays are large (if both have 100000 elements, there are 10 billion pairs). Good for learning and for small inputs.

---
## Approach 2: One Pointer per Row (No Heap)

### Logic Explanation

Think of each element `nums1[i]` as a row. The row has the sums `nums1[i] + nums2[0]`, `nums1[i] + nums2[1]`, and so on. Each row is sorted.

1. Keep an array `nextIndex`. `nextIndex[i]` tells which element of `nums2` is the next one to use for row `i`. At the start, all are `0`.
2. Repeat `k` times:
    - Look at the current sum of every row: `nums1[i] + nums2[nextIndex[i]]`.
    - Choose the row with the smallest sum (skip a row if it has used all of `nums2`).
    - Add that pair to the result.
    - Move that row forward: `nextIndex[row]++`.
3. We need only the first `min(k, size of nums1)` rows.

This is the same idea as the heap solution. The only difference is that we find the smallest by **scanning** all rows, and the heap finds it faster.

### Code (C++)

```cpp
class Solution {
public:
    vector<vector<int>> kSmallestPairs(vector<int>& nums1, vector<int>& nums2, int k) {
        vector<vector<int>> result;
        int size1 = nums1.size();
        int size2 = nums2.size();
        if (size1 == 0 || size2 == 0 || k == 0) return result;

        int rowCount = min(k, size1);

        // nextIndex[row] = index in nums2 to use next for this row
        vector<int> nextIndex(rowCount, 0);

        for (int round = 0; round < k; round++) {
            int bestRow = -1;
            long long bestSum = LLONG_MAX;

            // Find the row whose current pair has the smallest sum
            for (int row = 0; row < rowCount; row++) {
                if (nextIndex[row] >= size2) continue;   // this row is finished

                long long currentSum = (long long)nums1[row] + nums2[nextIndex[row]];
                if (currentSum < bestSum) {
                    bestSum = currentSum;
                    bestRow = row;
                }
            }

            // No row has pairs left, so there are fewer than k pairs in total
            if (bestRow == -1) break;

            result.push_back({nums1[bestRow], nums2[nextIndex[bestRow]]});
            nextIndex[bestRow]++;   // move this row to its next pair
        }

        return result;
    }
};
```

### Dry Run

Input: `nums1 = [1, 7, 11]`, `nums2 = [2, 4, 6]`, `k = 3`

`rowCount = min(3, 3) = 3`, `nextIndex = [0, 0, 0]`

|Round|Current sums (row 0, row 1, row 2)|Best row|Pair added|nextIndex after|
|---|---|---|---|---|
|0|1+2=3, 7+2=9, 11+2=13|0 (sum 3)|[1, 2]|[1, 0, 0]|
|1|1+4=5, 7+2=9, 11+2=13|0 (sum 5)|[1, 4]|[2, 0, 0]|
|2|1+6=7, 7+2=9, 11+2=13|0 (sum 7)|[1, 6]|[3, 0, 0]|

`round = 3` is not less than `k = 3`, so the loop ends.

Result: `[[1, 2], [1, 4], [1, 6]]`

If `k` were 4, round 3 would skip row 0 (`nextIndex[0] = 3` is not less than `size2 = 3`), compare 9 and 13, and add `[7, 2]`.

### Complexity

- Time: O(k * min(k, n)), because each of the `k` rounds scans up to `min(k, n)` rows.
- Space: O(min(k, n)) for `nextIndex`, plus the result.

---

## Comparison

|Approach|Time|Space|Idea|Good for|
|---|---|---|---|---|
|Brute force|O(n * m * log(n * m))|O(n * m)|Make all, sort, take k|Learning, small input|
|Pointer per row|O(k * min(k, n))|O(min(k, n))|Scan rows for smallest|Medium input|
|Min heap|O(k * log(min(k, n)))|O(min(k, n))|Heap gives the smallest fast|Large input, interviews|

## Key Takeaways

- Not every problem fits hash map or two pointers. ==🟡Hash map is for exact lookups, and two pointers need one clear direction to move.==
- When a simple solution is too slow, look for the slow part. In Approach 2, it is the scan to find the smallest, and a heap replaces that scan.
- Use `long long` for sums when values can be large, to avoid overflow.
- Always move an index or pointer inside the loop (`nextIndex[bestRow]++`).

---
#### Memorise: 373. Find K Pairs with Smallest Sums (Array Approach, No Heap)

#### One Sentence to Remember

> Each element of `nums1` is a **row** of sorted sums. Keep one pointer per row in an array called `nextIndex`. Each round, **scan** all rows, pick the smallest sum, and move that row's pointer.

#### Memory Trick: R - S - M

Say it as "**R**ows, **S**can, **M**ove".

|Letter|Meaning|What to do|
|---|---|---|
|R|Rows|Make `nextIndex` with `min(k, size1)` rows, all set to `0`|
|S|Scan|In each round, check every row. Find the row with the smallest `nums1[row] + nums2[nextIndex[row]]`|
|M|Move|Add that pair to the result, then do `nextIndex[bestRow]++`|

Repeat for `k` rounds.

#### Picture to Remember

Grid for `nums1 = [1, 7, 11]` and `nums2 = [2, 4, 6]`. Each row is sorted from left to right. The pointer in each row is the **current front** of that row.

```
row 0 (1):   [3]    5    7        nextIndex[0] = 0
row 1 (7):   [9]   11   13        nextIndex[1] = 0
row 2 (11): [13]   15   17        nextIndex[2] = 0
```

- Scan the three fronts: 3, 9, 13. The smallest is 3 (row 0).
- Take it, and the front of row 0 moves right to 5.

## Why These Details? (so you do not need to memorise them)

- **Why one pointer per row?** Each row is sorted, so the next smallest sum in a row is always the one to the right of the current front.
- **Why only `min(k, size1)` rows?** Rows after the first `k` rows cannot give any of the first `k` answers.
- **Why scan all rows?** The smallest pair overall is always the smallest of the row fronts.
- **Why `long long` for the sum?** Two large `int` values can overflow when added.
- **Why check `nextIndex[row] >= size2`?** A row that has used all of `nums2` is finished, and we must skip it.

## Five Details People Forget (Checklist)

- [ ] Number of rows is `min(k, size1)`, not `size1`.
- [ ] `nextIndex` starts with all zeros.
- [ ] Skip a row when `nextIndex[row] >= size2`.
- [ ] If `bestRow == -1`, `break` (there are fewer than `k` pairs in total).
- [ ] Do `nextIndex[bestRow]++` **after** adding the pair to the result.

## Mini Dry Run

Input: `nums1 = [1, 7, 11]`, `nums2 = [2, 4, 6]`, `k = 3`

Start (R): `rowCount = 3`, `nextIndex = [0, 0, 0]`

| Round | Row fronts (S)        | Best row | Pair added | nextIndex after (M) |
| ----- | --------------------- | -------- | ---------- | ------------------- |
| 0     | 1+2=3, 7+2=9, 11+2=13 | 0        | [1, 2]     | [1, 0, 0]           |
| 1     | 1+4=5, 7+2=9, 11+2=13 | 0        | [1, 4]     | [2, 0, 0]           |
| 2     | 1+6=7, 7+2=9, 11+2=13 | 0        | [1, 6]     | [3, 0, 0]           |

Result: `[[1, 2], [1, 4], [1, 6]]`

## Self-Test (cover the answers and try)

1. What does `nextIndex[row]` mean? Answer: the index in `nums2` that row `row` will use next.
2. How many rows do we use? Answer: `min(k, size1)`.
3. How do we find the next pair? Answer: scan all unfinished rows and take the smallest `nums1[row] + nums2[nextIndex[row]]`.
4. What do we do after taking a pair? Answer: `nextIndex[bestRow]++`.
5. What is the time complexity? Answer: O(k * min(k, n)), because each of `k` rounds scans up to `min(k, n)` rows.

## How to Revise

- Day 1: read this note, then write the skeleton without looking.
- Day 3: draw the grid and do the dry run on paper.
- Day 7: write the full solution from the sentence "Rows, Scan, Move".
- Day 14: solve it again without any note, then check the checklist.

## Link to the Heap Solution

The heap solution is the same idea. The only change is that the scan step (finding the smallest front) is done by a min heap, which is faster. When you learn heaps, replace "Scan" with "Pop and Push".     

#### This gives TIME LIMIT EXCEEDED ERROR

Your code is correct, but it is too slow for the largest test cases.

**Why it is slow:** In each of the `k` rounds, the inner loop scans up to `min(k, size1)` rows. So the time is O(k * min(k, n)). On LeetCode, `k` can be 10,000 and `nums1` can have 100,000 elements. That means about 10,000 × 10,000 = 100 million steps, plus the cost of building a small vector for each pair. This is too much for the time limit.

I could not find a simple array trick that fixes the worst case. For example, the work stays high when `nums2` is `[0, 1000000000, ...]` and `nums1` is `[0, 1, 2, 3, ...]`, because all the rows stay active. As I said in the earlier note, this approach is good for learning and medium inputs, and the heap is needed here.

**What the heap changes:** Only the Scan step. Your approach finds the smallest row front by checking every row, which costs O(rows). A min heap keeps the smallest front on top, so finding it costs O(1), and updating it costs O(log rows). That makes the total O(k log min(k, n)), which is about 10,000 × 14 steps.

| Your code                       | Heap version                                          |
| ------------------------------- | ----------------------------------------------------- |
| `nextIndex` array               | the index `j` stored inside each heap entry           |
| Scan all rows to find `bestRow` | pop the smallest entry from the heap                  |
| `nextIndex[bestRow]++`          | push the next entry `(sum, i, j + 1)` of the same row |

So the heap solution is your solution with the scan replaced. The full code, with a dry run, is in the note `373-find-k-pairs-with-smallest-sums`, and the short version is in `373-memorise-k-pairs-smallest-sums` (Rows, Pop, Push).
[[1.2. Data Structure and Algorithm/Module 2 - Non linear DSA/8. Heap or Priority Queue/Find K pairs with smallest sums]]