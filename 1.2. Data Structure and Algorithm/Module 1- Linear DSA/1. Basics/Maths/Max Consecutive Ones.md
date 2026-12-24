---

tags: [cpp, dsa, errors, logic] folder: Errors/Logic/Running Count Tracking

## Problem
Find the length of the longest run of consecutive 1s in an array. [[Counting streak or run]]

## Correct Code

```cpp
class MaxConsecutiveOnes {
public:
    int count(vector<int> input) {
        int n = input.size();
        int MaxOnes = 0;
        int current = 0;
        for (int i = 0; i < n; i++) {
            if (input[i] == 1) MaxOnes = max(MaxOnes, ++current);
            else current = 0;
        }
        return MaxOnes;
    }
};
```

## Why This Works

- `current` tracks the length of the run of 1s that is happening right now.
- `++current` ==increases== `current` by ==1 first, then that new value is compared== against `MaxOnes` in the same line, using the pre-increment operator.
- `max(MaxOnes, ++current)` keeps `MaxOnes` equal to the largest run seen so far.
- As soon as a 0 appears, `current` resets to 0, so the count starts over for the next run.
- The loop only reads `input[i]`, never `input[i+1]`, so there is no out-of-range access.

## Related Bug Pattern (seen in earlier version)

An earlier version of this code had two separate problems:

1. It compared `input[i]` with `input[i+1]`, which goes out of bounds on the last index.
2. It wrote `MaxOnes = max(MaxOnes, MaxOnes+1)`, which always adds 1 whenever the condition is true, and never resets. This does not track a real running streak.

## General Lesson

When counting a "streak" or "run" inside a loop:

- Use one variable for the ==_current_ streak==, and one variable for the ==_best_ streak== so far.
- Reset the current streak to 0 the moment the streak-breaking condition happens.
- Update the best streak using the current streak's value, not by blindly adding 1.

## See Also

- Count Check Inside Loop (checking a count while still inside the counting loop) [[Four Divisors]]
- Vector Initialization errors