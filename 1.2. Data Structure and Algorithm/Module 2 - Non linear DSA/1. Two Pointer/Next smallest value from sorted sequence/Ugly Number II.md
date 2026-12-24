#### Problem

An ugly number is a positive integer whose only prime factors are 2, 3 and 5. Given `n`, return the nth ugly number. The number 1 counts as the first ugly number.

Example: `n = 10` gives `12`, because the sequence is `1, 2, 3, 4, 5, 6, 8, 9, 10, 12`.

#### Insights

1. Every ugly number (except 1) is a smaller ugly number multiplied by 2, 3, or 5.
	This means 12 can be written as 6 * 2, where 6 is a smaller ugly number. The same is true for every ugly number except 1.
	Some more examples:
	- 10 = 5 * 2 (5 is a smaller ugly number)
	- 9 = 3 * 3 (3 is a smaller ugly number)
	- 15 = 3 * 5 (3 is a smaller ugly number)
	Only 1 is different. It has no prime factors, so there is nothing to divide by. This is why we start the array with `ugly[0] = 1` as the base
2. So we can build the sequence in sorted order, one number at a time, from the numbers we already have.
3. Checking every integer one by one and testing if it is ugly is slow. Most numbers are not ugly, so we waste time.

To generate the sequence of ugly numbers efficiently, you can use a **priority queue** or an approach with **three pointers,** keeping track of the current multiples of 2, 3, and 5. Each time you extract the smallest number from the queue (or by incrementing the pointers), you multiply it by 2, 3, and 5 and add these products back into the queue.
#### Steps

1. **Initialization**: Start with a list or priority queue initialized with the first ugly number, which is `1`.
2. **Pointers or Queue**: You can use three pointers (one for each of 2, 3, and 5) to keep track of the next multiples of the ugly numbers generated so far.
3. **Loop**: To find the nth ugly number:

- Extract the minimum number from your list (or priority queue).
- Multiply this number by 2, 3, and 5, and insert these products back into your structure if they are not already present.
- Continue this process until you reach the nth minimum.

#### Failure Case

The naive approach of generating all integers and checking if each is an ugly number can fail on time complexity and correctness, especially due to duplicates. For example:

- Input: `n = 10`
- Directly generating numbers will include duplicates like 6, and 12.

#### Complexity

Aim for a time complexity of **O(n log n)** if using a priority queue or **O(n)** if using the pointer approach, since you only generate the necessary ugly numbers.

#### Edge Cases

1. **n = 1** should return `1`.
2. Duplicate products when using the pointers.
3. Consider large values like `n = 169` where direct iteration would be inefficient.

Test Cases

- `n = 1` → `1`
- `n = 5` → `5`
- `n = 10` → `12`
- `n = 15` should return `24` (sequence includes duplicates).

By following this approach, you'll systematically generate ugly numbers up to the nth value without missing or duplicating entries.

## Approach

Keep an array `ugly` that stores the ugly numbers in sorted order. Use three pointers:

- `idx2`: points to the smallest ugly number that has not yet been multiplied by 2
- `idx3`: same, for 3
- `idx5`: same, for 5

At each step:

1. Compute three candidates: `ugly[idx2] * 2`, `ugly[idx3] * 3`, `ugly[idx5] * 5`.
2. The next ugly number is the smallest of the three.
3. Move forward every pointer whose candidate equals that smallest value.

| Position | Ugly number | Reason           |
| -------- | ----------- | ---------------- |
| 1        | 1           | no prime factors |
| 2        | 2           | prime factor 2   |
| 3        | 3           | prime factor 3   |
| 4        | 4           | 2 * 2            |
| 5        | 5           | prime factor 5   |
| 6        | 6           | 2 * 3            |
| 7        | 8           | 2 * 2 * 2        |
Notice that 7 is not ugly, because 7 is a prime number that is not 2, 3, or 5. That is why the sequence jumps from 6 to 8.

You can also see 4 in the dry run table from the note. In row i = 3, the algorithm picks `nextUgly = 4` (from `ugly[1] * 2 = 2 * 2`). So the array after that step is `1, 2, 3, 4`, and 5 is added in the next step.
## Why it works

- Each pointer walks through the sorted list. So the candidates from one pointer always grow in order.
- The smallest of the three candidates is the smallest ugly number not yet added. Nothing smaller can exist, because every ugly number must come from one of these three sources.
- **Duplicates:** the number 6 can come from `3 * 2` and from `2 * 3`. If we move only one pointer, we would add 6 twice. So we use separate `if` checks (not `else if`) and move all matching pointers.

## C++ Code

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    int nthUglyNumber(int n) {
        // ugly[i] stores the (i+1)th ugly number
        vector<int> ugly(n);
        ugly[0] = 1;  // first ugly number is 1

        // pointers for multiples of 2, 3 and 5
        int idx2 = 0, idx3 = 0, idx5 = 0;
        
        // Start from i = 1 because ugly[0] is already filled!
        for (int i = 1; i < n; i++) {
            // next possible values from each prime
            int next2 = ugly[idx2] * 2;
            int next3 = ugly[idx3] * 3;
            int next5 = ugly[idx5] * 5;

            // the smallest candidate is the next ugly number
            int nextUgly = min({next2, next3, next5});
            ugly[i] = nextUgly;

            // move every pointer that produced this value
            // (separate ifs, so duplicates like 6 are skipped)
            if (nextUgly == next2) idx2++;
            if (nextUgly == next3) idx3++;
            if (nextUgly == next5) idx5++;
        }

        return ugly[n - 1];
    }
};

int main() {
    Solution sol;
    cout << sol.nthUglyNumber(10) << endl;  // 12
    cout << sol.nthUglyNumber(1) << endl;   // 1
    return 0;
}
```

## Dry Run (n = 10)

Start: `ugly = [1]`, `idx2 = idx3 = idx5 = 0`.

|i|next2|next3|next5|nextUgly|Pointers moved|ugly array so far|
|---|---|---|---|---|---|---|
|1|1*2 = 2|1*3 = 3|1*5 = 5|2|idx2|1, 2|
|2|2*2 = 4|1*3 = 3|5|3|idx3|1, 2, 3|
|3|4|2*3 = 6|5|4|idx2|1, 2, 3, 4|
|4|3*2 = 6|6|5|5|idx5|1, 2, 3, 4, 5|
|5|6|6|2*5 = 10|6|idx2 and idx3|1, 2, 3, 4, 5, 6|
|6|4*2 = 8|3*3 = 9|10|8|idx2|..., 8|
|7|5*2 = 10|9|10|9|idx3|..., 9|
|8|10|4*3 = 12|10|10|idx2 and idx5|..., 10|
|9|6*2 = 12|12|3*5 = 15|12|idx2 and idx3|..., 12|

Final array: `[1, 2, 3, 4, 5, 6, 8, 9, 10, 12]`. The answer is `ugly[9] = 12`.

Note step i = 5: both `next2` and `next3` were 6. We moved both pointers, so 6 was added only once.

## Complexity

- **Time:** O(n). The loop runs n times, and each step does constant work.
- **Space:** O(n) for the `ugly` array.

## Edge Cases

- `n = 1` returns 1. The loop does not run.
- Values stay inside `int` range for the usual constraint (`n <= 1690`). If `n` can be larger, use `long long`.

## Key Takeaways

- Pattern: build a sorted sequence from earlier elements using several pointers, then take the minimum.
- Always use separate `if` statements to skip duplicates.
- The same idea solves _Super Ugly Number_ (use k pointers for k primes) and _Merge k Sorted Lists_ style problems.