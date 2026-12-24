---
title: Most Profit Assigning Work
tags: [dsa, greedy, sorting, two-pointers, leetcode, microsoft]
difficulty: Medium
---
## Problem

We have `n` jobs and `m` workers. `difficulty[i]` and `profit[i]` are the difficulty and profit of job `i`. `worker[j]` is the ability of worker `j`. A worker can do a job only if its difficulty is at most the worker's ability. Each worker can take at most one job, but the same job can be done by many workers. Return the maximum total profit.

**Example 1**

- Input: `difficulty = [2,4,6,8,10]`, `profit = [10,20,30,40,50]`, `worker = [4,5,6,7]`
- Output: `100`

**Example 2**

- Input: `difficulty = [85,47,57]`, `profit = [24,66,99]`, `worker = [40,25,25]`
- Output: `0`

## Logic Explanation

Each worker should take the job with the highest profit among all jobs they are able to do. Because many workers can take the same job, workers do not affect each other. So we can decide for each worker separately.

To do this quickly, we use sorting and two pointers:
1. Join each job's difficulty and profit as a pair, and sort the jobs by difficulty (lowest first).
2. Sort the workers by ability (lowest first).
3. Keep a pointer `jobIndex` on the jobs, and a variable `bestProfit` for the highest profit seen so far.
4. For each worker, move `jobIndex` forward while the job difficulty is at most the worker's ability. While moving, update `bestProfit` with the larger value.
5. Add `bestProfit` to the total.

**Why does the pointer not need to go back?** The next worker has equal or higher ability. So every job the earlier worker could do, this worker can also do. We keep `bestProfit` from before and only add new jobs.

**Why can a job with higher difficulty have lower profit?** That is why we use `bestProfit` as a maximum. A worker can always choose an easier job with a better profit.

## Code (C++)

```cpp
class Solution {
public:
    int maxProfitAssignment(vector<int>& difficulty, vector<int>& profit, vector<int>& worker) {
        int jobCount = difficulty.size();

        // Pair each job as (difficulty, profit)
        vector<pair<int, int>> jobs;
        for (int i = 0; i < jobCount; i++) {
            jobs.push_back({difficulty[i], profit[i]});
        }

        // Sort jobs by difficulty, and workers by ability
        sort(jobs.begin(), jobs.end());
        sort(worker.begin(), worker.end());

        int jobIndex = 0;      // Pointer on the sorted jobs
        int bestProfit = 0;  // Highest profit among jobs the current worker can do
        int totalProfit = 0;

        for (int ability : worker) {
            // Include all jobs that this worker is able to do
            while (jobIndex < jobCount && jobs[jobIndex].first <= ability) {
                bestProfit = max(bestProfit, jobs[jobIndex].second);
                jobIndex++;
            }

            // This worker takes the best job available to them
            totalProfit += bestProfit;
        }

        return totalProfit;
    }
};
```

## Dry Run

Input: `difficulty = [2,4,6,8,10]`, `profit = [10,20,30,40,50]`, `worker = [4,5,6,7]`

**Step 1: Sort**

- Jobs as (difficulty, profit): `(2,10), (4,20), (6,30), (8,40), (10,50)` (already sorted)
- Workers: `[4,5,6,7]` (already sorted)

**Step 2: Go through each worker**

| Worker ability | Jobs added in this round | jobIndex after | bestProfit | totalProfit |
|----------------|--------------------------|----------------|------------|-------------|
| Start | | 0 | 0 | 0 |
| 4 | (2,10), (4,20); next job has difficulty 6 > 4, stop | 2 | max(0,10,20) = 20 | 0 + 20 = 20 |
| 5 | none; job (6,30) has difficulty 6 > 5 | 2 | 20 | 20 + 20 = 40 |
| 6 | (6,30); next job has difficulty 8 > 6, stop | 3 | max(20,30) = 30 | 40 + 30 = 70 |
| 7 | none; job (8,40) has difficulty 8 > 7 | 3 | 30 | 70 + 30 = 100 |

Result: `totalProfit = 100`. This matches the expected output.

## Complexity

- **Time:** O(n log n + m log m). We sort the jobs and the workers. The two-pointer pass takes O(n + m).
- **Space:** O(n) for the list of job pairs.

## Key Points to Remember

- Workers do not compete, because one job can be done many times. So each worker picks the best job they can do.
- Sort jobs by difficulty and workers by ability.
- Keep a running `bestProfit`, because a harder job may pay less than an easier job.
- The job pointer only moves forward, so we do not repeat work.
