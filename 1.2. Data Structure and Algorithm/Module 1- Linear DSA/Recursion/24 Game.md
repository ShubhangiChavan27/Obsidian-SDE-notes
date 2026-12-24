## Problem

You have 4 cards, each with a number from 1 to 9. Use `+`, `-`, `*`, `/` and parentheses to make the value 24. Division is real division (not integer division). Every operation is between two numbers, and numbers cannot be joined (no "12 + 12"). Return `true` if 24 can be made, otherwise `false`.

## Logic

Any expression is a series of steps. Each step takes **two numbers** and replaces them with **one result**. Parentheses only decide which two numbers are combined first, so we do not need to handle them directly.

So we use ==backtracking (try all choices)==:

1. If only one number is left, check whether it is 24.
2. Otherwise, pick any two numbers `a` and `b` from the list.
3. Try every possible result of combining them: `a + b`, `a - b`, `b - a`, `a * b`, `a / b`, `b / a`.
4. For each result, make a new list (the other numbers plus the result), and solve the smaller problem.
5. If any choice leads to 24, return `true`. If all choices fail, return `false`.

The ==list shrinks by one number at each level:== 4 numbers, then 3, then 2, then 1.

### Why we try both a - b and b - a

Addition and multiplication give the same answer in both orders, so we compute them once. Subtraction and division do not, so we try both orders.

### Why we use an epsilon (small tolerance)

Division makes decimal values, and decimals are not stored exactly. Example: `8 / (3 - 8 / 3)` is exactly 24 in mathematics, but the computer may get `23.9999999`. So we check `abs(value - 24) < 1e-6` and not `value == 24`.

### Why we check for division by zero

We only divide when the divisor is not (almost) zero. Dividing by zero would give infinity or an invalid value.

[[Vector Assignment Between Different Types]]            [[Comparing Doubles with fabs and EPSILON]]
## Code

```cpp
#include <vector>
#include <cmath>
using namespace std;

// Small tolerance for comparing decimal numbers
const double EPSILON = 1e-6;

class Solution {
public:
    bool judgePoint24(vector<int>& cards) {
        // Use double, because division can create decimal values
        vector<double> numbers(cards.begin(), cards.end());
        return canReach24(numbers);
    }

private:
    bool canReach24(vector<double>& numbers) {
        // Base case: one number left, check if it is 24
        if (numbers.size() == 1) {   //`remaining` (becomes next `numbers`)
            return fabs(numbers[0] - 24) < EPSILON;  // how far value is from 24
        }

        int count = numbers.size();

        // Pick every pair of positions (firstIndex, secondIndex)
        for (int firstIndex = 0; firstIndex < count; firstIndex++) {
            for (int secondIndex = firstIndex + 1; secondIndex < count; secondIndex++) {

                // Collect the numbers that are not used in this pair
                vector<double> remaining;
                for (int k = 0; k < count; k++) {
                    if (k != firstIndex && k != secondIndex) {
                        remaining.push_back(numbers[k]);
                    }
                }

                double a = numbers[firstIndex];
                double b = numbers[secondIndex];

                // All possible results of combining a and b
                vector<double> candidates = {a + b, a - b, b - a, a * b};
                if (fabs(b) > EPSILON) candidates.push_back(a / b);  // avoid divide by zero
                if (fabs(a) > EPSILON) candidates.push_back(b / a);  // avoid divide by zero

                // Try each result and solve the smaller problem
                for (double value : candidates) {
                    remaining.push_back(value);

                    if (canReach24(remaining)) return true;

                    remaining.pop_back();  // undo the choice (backtrack)
                }
            }
        }

        // No combination reached 24
        return false;
    }
};
```

## Why the Base Case Checks `numbers.size() == 1`

### Short Answer

The function does not change `numbers`. In each call, it builds a ==**new, smaller list** called== ==`remaining` and passes it to the next call.== In that next call, `remaining` is the `numbers` parameter. So when the base case checks `numbers.size()`, it is checking the list that was built by the previous call.

### Logic Explanation

1. Each call takes `numbers` and chooses two different numbers, `numbers[i]` and `numbers[j]`.
2. It builds `remaining`. This list holds all the numbers except those two.
3. It combines the two chosen numbers with `+`, `-`, `*`, or `/` and adds the result to `remaining`.
4. The size of `remaining` is **one less** than the size of `numbers`, because two numbers became one.
5. We call the function again with `remaining`. Inside that call, it is named `numbers`.
6. The size goes 4, then 3, then 2, then 1. When `numbers.size() == 1`, only one value is left, which is the final answer of the whole expression. We check whether it is close to 24.
### Dry Run

Input: `cards = [4, 1, 8, 7]`. The answer is `(8 - 4) * (7 - 1) = 24`.

|Call|`numbers` (size)|Chosen pair|Operation|`remaining` (becomes next `numbers`)|
|---|---|---|---|---|
|1|`[4,1,8,7]` (4)|8 and 4|8 - 4 = 4|`[1,7,4]`|
|2|`[1,7,4]` (3)|7 and 1|7 - 1 = 6|`[4,6]`|
|3|`[4,6]` (2)|4 and 6|4 * 6 = 24|`[24]`|
|4|`[24]` (1)|none|base case|check 24 is close to 24, return **true**|

The size goes 4, 3, 2, 1. The `numbers` vector in each call is never made smaller. Each call receives a new, smaller vector.

### Why Not Check `remaining.size()`?

You could check it, but it would be less clear. The base case belongs at the **start** of the function and checks the input of that call. The idea is: "If the input has only one value, there is nothing left to combine."
## Complexity

- Time: O(1). The input size is always 4. At the first level there are 6 pairs with up to 6 results each (36 choices), then 3 pairs (18 choices), then 1 pair (6 choices). In total, about 36 * 18 * 6 = 3888 paths.
- Space: O(1). The recursion is at most 4 levels deep, and the lists have at most 4 numbers.

## Common mistakes

- Using integer division. `int` division loses decimals, so `8 / 3` would become 2. Always use `double`.
- Writing `value == 24` for decimals. Use `fabs(value - 24) < EPSILON`.
- Trying only `a - b` and `a / b`. The order `b - a` and `b / a` gives different results and may be needed.
- Forgetting to undo the choice with `pop_back()`. The list then keeps extra numbers for the next try.
- Dividing without checking for zero.

## Key lesson

When a problem has parentheses and many orders of operations, do not parse expressions. Think of each step as =="combine two numbers into one", and use backtracking on the shrinking list.== Use `double` and an epsilon whenever division is involved.

---
# 24 Game: Memorization Guide (Variables and Loops)

## Logic in one sentence

Pick two numbers, combine them in every possible way into one number, and repeat on the smaller list until one number is left. Check if it is 24.

## Memory phrase: B-P-R-T-U

Remember the five steps in order. Each step is one part of the code.

|Letter|Step|Code part|
|---|---|---|
|B|Base case|`if (numbers.size() == 1) return fabs(numbers[0] - 24) < EPSILON;`|
|P|Pick two numbers|two `for` loops: `firstIndex`, `secondIndex`|
|R|Rest of the numbers|one `for` loop with `k`, fills `remaining`|
|T|Try all results|build `candidates`, then one `for` loop over `value`|
|U|Undo the choice|`remaining.pop_back();`|

## Variables needed

| Variable      | Type             | Purpose                                                                   |
| ------------- | ---------------- | ------------------------------------------------------------------------- |
| `EPSILON`     | `const double`   | Small tolerance (`1e-6`) for comparing decimals                           |
| `numbers`     | `vector<double>` | The current list of numbers (copy of `cards` as double)                   |
| `count`       | `int`            | Size of `numbers` (can be replaced by `numbers.size()`)                   |
| `firstIndex`  | `int`            | Position of the first chosen number                                       |
| `secondIndex` | `int`            | Position of the second chosen number                                      |
| `remaining`   | `vector<double>` | Numbers that were not chosen, plus the new result                         |
| `k`           | `int`            | Loop counter to copy the not-chosen numbers                               |
| `a`, `b`      | `double`         | The two chosen numbers (`numbers[firstIndex]` and `numbers[secondIndex]`) |
| `candidates`  | `vector<double>` | All results of combining `a` and `b`                                      |
| `value`       | `double`         | One result from `candidates`, being tried now                             |

Minimum: you can remove `count`, `a`, and `b` and still write working code. The essential ones are `numbers`, `firstIndex`, `secondIndex`, `remaining`, `candidates`, and `value`.

## Loops needed: 4 for loops

|Loop|Code|Purpose|
|---|---|---|
|1|`for (firstIndex = 0; firstIndex < count; firstIndex++)`|Choose the first number|
|2|`for (secondIndex = firstIndex + 1; secondIndex < count; secondIndex++)`|Choose the second number. Starting at `firstIndex + 1` makes each pair appear only once|
|3|`for (k = 0; k < count; k++)`|Copy all numbers except the two chosen ones into `remaining`|
|4|`for (double value : candidates)`|Try each result of combining `a` and `b`|

Loops 1 and 2 are nested (pick a pair). Loop 3 and loop 4 are inside them, one after the other.

Besides the loops, the **recursion** `canReach24(remaining)` repeats the work on the smaller list.

## Things people forget (check each when you write)

1. `firstIndex + 1` in the second loop (not `0`)
2. Both `a - b` and `b - a`, and both `a / b` and `b / a`
3. Division by zero check (`fabs(b) > EPSILON`)
4. `fabs(...) < EPSILON` and not `== 24`
5. `pop_back()` after the recursive call
6. `return false` at the very end

# Why We push_back a Result into remaining (and pop_back After)

## Question

In 24 Game, why do we write `remaining.push_back(value);` inside the loop over `candidates`?

## Logic

Each step of the game takes **two numbers** and replaces them with **one result**.

- `remaining` starts as the numbers that were **not chosen** (the pair `a` and `b` is left out).
- `value` is the **result** of combining `a` and `b` (for example `a + b`).
- The new list for the next level must be: **the unchosen numbers + the new result**.

So `remaining.push_back(value)` adds the result to the unchosen numbers. This creates the new, smaller list, and we pass it to `canReach24(remaining)`.

The list size goes down by one each time: 4 numbers, 3 numbers, 2 numbers, 1 number.

If we did not push the result, the next level would receive a list without the result. The work of combining `a` and `b` would be lost.

## Why pop_back after the call

There are up to 6 candidates for each pair, and we try them one at a time. After one try fails, we must **remove that result** from `remaining`, so that the next candidate starts from the same unchosen numbers. This is called **backtracking** (undo the choice).

Without `pop_back()`, the old result stays in the list, and the next push adds a second result. The list would have extra numbers, and the answer would be wrong.

## Code

```cpp
for (double value : candidates) {
    remaining.push_back(value);        // new list = unchosen numbers + this result

    if (canReach24(remaining)) return true;   // solve the smaller problem

    remaining.pop_back();              // undo, so the next candidate starts clean
}
```

