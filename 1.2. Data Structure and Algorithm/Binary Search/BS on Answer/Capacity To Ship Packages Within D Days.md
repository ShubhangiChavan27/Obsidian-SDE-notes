### Problem

Given a list of package weights that must be shipped ==in order== (you cannot reorder them), and a number of days `D`, find the ==smallest== ship capacity that allows all packages to be shipped within `D` days. Each day, you load packages onto the ship one after another, in order, until the next package would exceed the ship's capacity - then the next day starts.

### Core Idea

This is not a search over the array. It is a search over the **answer space** - the ==possible ship capacities.==

Two facts make binary search possible here:

1. There is a natural lower and upper bound on the answer:
    - Lower bound: the largest single weight in the list (the ship must at least be able to carry the heaviest package).
    - Upper bound: the sum of all weights (a ship this large ships everything in a single day).
2. The condition "can this capacity finish within D days?" is ==**monotonic**==. If a capacity `X` works, then any capacity larger than `X` also works, because a bigger ship can only carry the same load or more per day. This monotonic property is what makes binary search valid — you are searching for the smallest `X` where the condition flips from false to true.

Note: Monotonic mean ==moving in only one direction==—either consistently increasing or consistently decreasing without reversing that trend.
### The Helper Function (Feasibility Check)

```cpp
bool Helper(int sizeofShip, vector<int>& weight, int N, int D){
    int load = 0;
    int day = 1;

    for (int i = 0; i < N; i++) {
        if ((load + weight[i]) <= sizeofShip) {
            load += weight[i];
        } else {
            load = weight[i];
            day++;
        }
    }
    if (day <= D) return true;
    else return false;
}
```

This simulates one full pass through the weights for a given ship capacity:
- Keep adding weight to the current day's load as long as it fits.
- The moment a package does not fit, start a new day, and put that package as the first item of the new day.
- At the end, compare the number of days actually used against the allowed number of days `D`.

Since the search range always starts at least as large as the maximum single weight, every individual package is guaranteed to fit on some day. So this loop never gets stuck.

### The Binary Search

```cpp
int shipWithinDays(vector<int>& weights, int days) {
    int n = weights.size();
    int low = 0;
    int high = 0;
    for (int i = 0; i < weights.size(); i++) {
        if (weights[i] > low) {
            low = weights[i];
        }
        high = high + weights[i];
    }

    int ans = 0;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (Helper(mid, weights, n, days) == true) {
            ans = mid;
            high = mid - 1;     //reduce the load to increase days
        } else {
            low = mid + 1;      //increase the load to reduce days
        }
    }
    return ans;
}
```

This follows the standard template for "find the smallest value for which a condition becomes true":

- If `Helper(mid)` is true, `mid` is a valid capacity, but there might be a smaller one that also works. Record it as a candidate answer, then search the lower half (`high = mid - 1`).
- If `Helper(mid)` is false, `mid` is too small. Search the upper half (`low = mid + 1`).

The loop ends when `low > high`, and `ans` holds the smallest capacity that satisfies the condition.

### Why the Midpoint Formula Matters

`mid = low + (high - low) / 2` is used instead of `(low + high) / 2` to avoid integer overflow when `low` and `high` are both large. This is the same overflow concern flagged before in the Time Limit Exceeded error note — worth double-checking any time a midpoint is calculated in binary search code.

### Small Note on Style

`int n = weights.size();` mixes a signed `int` with the unsigned return type of `.size()`. It does not cause a bug in this specific problem since sizes stay small and positive, but it is a habit worth watching, since signed/unsigned comparisons in loop conditions can behave unexpectedly with larger or edge-case inputs. Safer alternative: `int n = static_cast<int>(weights.size());`

### Takeaway

Whenever a problem asks for the "minimum/maximum value such that some condition holds," and that condition is ==monotonic across a range of possible values==, binary search on the answer is a strong pattern to reach for — even though nothing in the array itself is being searched.

### Related

- Errors > Logic > Time Limit Exceeded (midpoint overflow bug) [[Time Limit Exceeded]]