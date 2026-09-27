## Problem

Given `n` and `k`, find the `k`-th permutation (in lexicographic order) of the numbers `1` to `n`, without generating all permutations.  [[2. DSA Notes/Concepts/Mathematics for DSA/Permutation]]

## Core Idea

Permutations of `n` numbers, sorted lexicographically, split into equal-sized blocks based on the first digit.

- If the first digit is fixed, the remaining `n-1` digits can be arranged in `(n-1)!` ways.
- So the first `(n-1)!` permutations all start with the smallest number, the next `(n-1)!` start with the second smallest, and so on.

This means we can figure out the first digit directly, without listing permutations, by dividing `k` by `(n-1)!`.

We repeat this idea for the second digit, third digit, and so on, shrinking the block size each time.

## Step-by-Step Logic

1. **List the digits**: Start with a list `[1, 2, ..., n]`. These are the digits still available to place.
    
2. **Convert k to 0-based**: Permutation ranks are usually given starting from 1 (the 1st permutation, 2nd permutation, etc.). Internally it is easier to work with 0-based indexing, so subtract 1 from `k`.
    
3. **Compute `(n-1)!`**: This is the block size — how many permutations share the same first digit.
    
4. **Repeat until all digits are placed**:
    
    - `index = k / factorial` tells us which block `k` falls into. The number at this `index` in our list is the next digit of the answer.
    - Append that number to the answer.
    - Remove that number from the list (it has been used).
    - `k = k % factorial` moves `k` to its position _within_ the block we just entered.
    - Shrink the factorial for the next round: divide by the new size of the list (which is one smaller now).
5. **Stop when the list is empty** — every digit has been placed, and the answer string is complete.
## Example Walkthrough (n = 4, k = 9)

- Digits available: `[1, 2, 3, 4]`
- k (0-based) = 8
- `(n-1)! = 3! = 6`

| Step | factorial | index = k / factorial | digit picked | remaining digits | k = k % factorial |
| ---- | --------- | --------------------- | ------------ | ---------------- | ----------------- |
| 1    | 6         | 8 / 6 = 1             | 2            | [1, 3, 4]        | 8 % 6 = 2         |
| 2    | 2         | 2 / 2 = 1             | 3            | [1, 4]           | 2 % 2 = 0         |
| 3    | 1         | 0 / 1 = 0             | 1            | [4]              | 0 % 1 = 0         |
| 4    | -         | -                     | 4            | []               | -                 |

Answer: `"2314"`

## Code

```cpp
class GetPermutation {
public:
    string solve(int n, int k) {
        // store numbers 1 to n
        vector<int> numbers;
        for (int i = 1; i <= n; i++) {
            numbers.push_back(i);
        }

        // convert k to 0-based
        k--;

        // calculate (n-1)!
        int factorial = 1;
        for (int i = 1; i <= n - 1; i++) {
            factorial *= i;
        }

        string ans = "";

        while (!numbers.empty()) {
            // find which block k belongs to
            int index = k / factorial;

            // pick that number
            ans += to_string(numbers[index]);

            // remove it, since it is used
            numbers.erase(numbers.begin() + index);

            // move k inside the selected block
            k = k % factorial;

            // update factorial for the next position
            if (!numbers.empty()) {
                factorial /= numbers.size();
            }
        }

        return ans;
    }
};
```

## Complexity

- **Time**: O(n²) — `numbers.erase()` shifts elements, and this happens once per digit placed (n digits total).
- **Space**: O(n) — for the `numbers` list and the answer string.

## Notes / Things to Watch For

- `k` and `factorial` are `int` here, which is safe because `9! = 362880` fits comfortably in an int. If `n` could be larger, use `long long` instead.
- The 0-based conversion (`k--`) at the start is easy to forget and is a common source of ==off-by-one== bugs in this problem.
- `index` is used to access a `vector<int>` by position, so it should logically be `size_t`, though using `int` will not break anything for small `n`.