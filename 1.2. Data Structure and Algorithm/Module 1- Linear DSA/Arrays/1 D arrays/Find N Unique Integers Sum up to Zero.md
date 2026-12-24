
**Problem**
Given an integer `n`, return any array of `n` unique integers that add up to `0`.
Example: 
For `n = 5`, one valid answer is `[-7, -1, 1, 3, 4]`. Other arrays are also accepted, because the problem says "any array".
## Logic Explanation

A number and its opposite always add up to zero: `x + (-x) = 0`.
So we can build the array from pairs of opposite numbers:

- `(1, -1)`, `(2, -2)`, `(3, -3)`, and so on.
- All the numbers are different, because each pair uses a new value of `x`.
- Each pair adds up to 0, so the whole array adds up to 0.

If `n` is even, we use exactly `n / 2` pairs.
If `n` is odd, we use `n / 2` pairs (integer division) and add one extra `0`. Adding `0` does not change the sum, and it is different from all the other numbers.

Steps:
1. Make an empty array `answer`.
2. For `value` from `1` to `n / 2`: add `value` and `-value` to `answer`.
3. If `n` is odd, add `0` to `answer`.
4. Return `answer`.

## Code (C++)

```cpp
class Solution {
public:
    vector<int> sumZero(int n) {
        vector<int> answer;

        // Number of opposite pairs we can make (integer division)
        int pairCount = n / 2;

        for (int value = 1; value <= pairCount; value++) {
            answer.push_back(value);    // positive number of the pair
            answer.push_back(-value);   // its opposite, so the pair sums to 0
        }

        // If n is odd, one place is still empty; 0 does not change the sum
        if (n % 2 == 1) {
            answer.push_back(0);
        }

        return answer;
    }
};
```

## Dry Run

### Sample input: `n = 5` (odd)

`pairCount = 5 / 2 = 2`, and `answer = []`

| Step        | value | Action                 | answer            |
| ----------- | ----- | ---------------------- | ----------------- |
| 1           | 1     | add 1 and -1           | [1, -1]           |
| 2           | 2     | add 2 and -2           | [1, -1, 2, -2]    |
| End of loop | -     | `n % 2 == 1`, so add 0 | [1, -1, 2, -2, 0] |

Check the sum: `1 - 1 + 2 - 2 + 0 = 0`. All 5 numbers are unique. Correct.

### Sample input: `n = 4` (even)

`pairCount = 4 / 2 = 2`, and `answer = []`

|Step|value|Action|answer|
|---|---|---|---|
|1|1|add 1 and -1|[1, -1]|
|2|2|add 2 and -2|[1, -1, 2, -2]|
|End of loop|-|`n % 2 == 0`, so nothing more|[1, -1, 2, -2]|

Check the sum: `1 - 1 + 2 - 2 = 0`. Correct.

## Complexity

- Time: O(n). We add `n` numbers to the array.
- Space: O(1) extra space, not counting the `answer` array that we must return.

## Edge Cases

- `n = 1`: `pairCount = 0`, no pairs, then add `0`. Result is `[0]`.
- `n = 2`: one pair. Result is `[1, -1]`.

## Another Way (for reference)

Add the numbers `1, 2, ..., n - 1`, then add the last number as `-(sum of them)`. The last number is `-(n * (n - 1) / 2)`, which is different from the others when `n >= 2`. This also works, but the pair method is easier to check.

---
# 1304 Variation - No Opposite Pairs

## Question

What if the interviewer says: do not use the same number in two forms, like `x` and `-x`? So every number must have a different absolute value.

## Logic Explanation

Instead of pairs, use this idea:

1. Add the numbers `1, 2, 3, ..., n - 1`.
2. Find their sum. It is `1 + 2 + ... + (n - 1) = n * (n - 1) / 2`.
3. Add one last number: the negative of that sum.

Then the total is `sum + (-sum) = 0`.

Why are the numbers different?

- The first `n - 1` numbers are `1` to `n - 1`, so they are all different.
- The last number is `-sum`. For `n >= 3`, `sum` is bigger than `n - 1`, so the last number has a different absolute value from all the others.

Special cases:

- `n = 1`: no numbers in the loop, `sum = 0`, so the answer is `[0]`.
- `n = 2`: the answer must be `[1, -1]`. Two different integers that add up to 0 must be `x` and `-x`, so this case cannot avoid it.

## Code (C++)

```cpp
class Solution {
public:
    vector<int> sumZero(int n) {
        vector<int> answer;
        int runningSum = 0;  // Sum of the positive numbers added so far

        // Add 1, 2, ..., n - 1
        for (int value = 1; value < n; value++) {
            answer.push_back(value);
            runningSum += value;
        }

        // The last number cancels the sum, so the total becomes 0
        answer.push_back(-runningSum);

        return answer;
    }
};
```

## Dry Run

### Sample input: `n = 5`

`answer = []`, `runningSum = 0`

|Step|value|Action|runningSum|answer|
|---|---|---|---|---|
|1|1|add 1|1|[1]|
|2|2|add 2|3|[1, 2]|
|3|3|add 3|6|[1, 2, 3]|
|4|4|add 4|10|[1, 2, 3, 4]|
|End of loop|-|add -10|10|[1, 2, 3, 4, -10]|

Check the sum: `1 + 2 + 3 + 4 - 10 = 0`. All absolute values are different. Correct.

### Sample input: `n = 1`

The loop does not run, `runningSum = 0`, so we add `-0`, which is `0`. Result: `[0]`. Correct.

## Complexity

- Time: O(n).
- Space: O(1) extra space, not counting the `answer` array.

## Note

For a very large `n`, the last number `n * (n - 1) / 2` can become large. With the LeetCode limit (`n <= 1000`) it is at most 499500, which fits in `int`.