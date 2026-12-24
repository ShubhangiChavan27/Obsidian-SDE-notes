## Problem

Given an array, return a new array where each position holds the sum of all elements up to and including that position.

Example: `[1, 2, 3, 4]` → `[1, 3, 6, 10]`

## Brute Force Approach (O(n²))

```cpp
class RunningSum {
public:
    vector<int> sum(vector<int> input) {
        int n = input.size();
        vector<int> output;

        for (int i = 0; i < n; i++) {
            int sum = 0;
            for (int j = 0; j <= i; j++) {
                sum += input[j];
            }
            output.push_back(sum);
        }
        return output;
    }
};
```

For every position `i`, the inner loop recalculates the sum from scratch by walking through all elements from `0` to `i`. This is correct, but wasteful — a lot of the same additions get repeated.

## Optimized Approach (O(n))

```cpp
class RunningSum {
public:
    vector<int> sum(vector<int> input) {
        int n = input.size();
        vector<int> output;
        int total = 0;

        for (int i = 0; i < n; i++) {
            total += input[i];
            output.push_back(total);
        }
        return output;
    }
};
```

### What changed

- Removed the inner loop entirely.
- Kept one variable, `total`, that ==carries the sum forward== from the previous step.
- At each step, added only the current element to `total`, instead of recomputing from the start.

Each element is now visited exactly once, so the time cost drops from O(n²) to O(n).

## Key Takeaway

Whenever a problem asks for a "==running==" or "==cumulative==" value (sum, product, max, etc.), check ==whether the previous result can be reused== instead of recalculated. Recalculating from scratch at every step is a common source of unnecessary O(n²) loops.

