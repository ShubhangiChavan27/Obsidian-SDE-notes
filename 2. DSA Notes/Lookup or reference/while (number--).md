## Short meaning

`while (number--)` runs the loop **`number` times** (if `number` starts as a positive value).

It does two things in each check:

1. It **checks** the current value of `number` (0 means false, any other value means true).
2. Then it **decreases** `number` by 1.

This is called **post-decrement**: use the value first, decrease after.

---
## Logic explanation

`number--` gives back the **old** value, and the decrease happens right after the check.

So the loop condition is the same as:

```cpp
// while (number--) is the same idea as:
while (number != 0) {
    number = number - 1;   // the decrease happens BEFORE the loop body runs
    // loop body
}
// on exit, number is also decreased one more time (it becomes -1)
```

Important: the **check** uses the old value, but the **loop body** sees the **new (smaller)** value.

---
## Example

```cpp
#include <iostream>
using namespace std;

int main() {
    int number = 3;

    while (number--) {
        // number is already decreased here
        cout << "Inside loop, number = " << number << endl;
    }

    cout << "After loop, number = " << number << endl;
    return 0;
}
```

Output:

```
Inside loop, number = 2
Inside loop, number = 1
Inside loop, number = 0
After loop, number = -1
```

---
## Dry run (number = 3)

|Check|Value used in condition|Condition result|number after decrease|Loop body runs?|Body sees number|
|---|---|---|---|---|---|
|1|3|true|2|Yes|2|
|2|2|true|1|Yes|1|
|3|1|true|0|Yes|0|
|4|0|**false**|-1|No (loop ends)|-|

- The body ran **3 times**, the same as the starting value.
- After the loop, `number` is `-1`, because the decrease still happens on the last check.

---
## Most common use: test cases

```cpp
#include <iostream>
using namespace std;

int main() {
    int testCases;
    cin >> testCases;

    while (testCases--) {
        // solve one test case here
        int value;
        cin >> value;
        cout << value * 2 << endl;
    }
    return 0;
}
```

If `testCases = 2`, the body runs exactly 2 times.

---
## Compare with similar forms

| Code                               | Value checked                | Runs how many times (start = n, n > 0) | Body sees       | Note                                  |
| ---------------------------------- | ---------------------------- | -------------------------------------- | --------------- | ------------------------------------- |
| `while (number--)`                 | old value                    | n times                                | n-1 down to 0   | Most common                           |
| `while (--number)`                 | new value                    | **n - 1** times                        | n-1 down to 1   | One time less. Easy to make a mistake |
| `while (number-- > 0)`             | old value, checked against 0 | n times                                | n-1 down to 0   | Safe if number can be negative        |
| `for (int i = 0; i < number; i++)` | i                            | n times                                | i from 0 to n-1 | Does not change `number`              |

---
## Things to be careful about

- **Negative start value:** `-1` is not 0, so it counts as **true**. The loop keeps going, and `number` becomes more negative until it overflows. Use `while (number-- > 0)` if `number` can be negative.
- **Unsigned type:** if `number` is `unsigned int` and starts at 0, the check fails, and then `number` wraps around to a very large value. This matters if you use `number` after the loop.
- **Using `number` after the loop:** it is `-1`, not `0`. Do not rely on it being 0.
- **Using `number` inside the loop:** it is already decreased. If you need the original count, save it first (`int total = number;`).

---
## Row for the C++ Syntax Reference note

| Code               | Explanation                                                                                                                                                    |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `while (number--)` | Post-decrement loop. Checks the old value (0 = stop), then decreases by 1. Runs `number` times. Body sees the decreased value. After the loop, `number` is -1. |
| `while (--number)` | Pre-decrement loop. Decreases first, then checks. Runs `number - 1` times.                                                                                     |