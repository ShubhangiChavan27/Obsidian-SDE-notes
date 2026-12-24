### Problem

Given a list of package weights that must be shipped ==in order== (you cannot reorder them), and a number of days `D`, find the ==smallest== ship capacity that allows all packages to be shipped within `D` days. Each day, you load packages onto the ship one after another, in order, until the next package would exceed the ship's capacity - then the next day starts.

Given an array `weights[]` and a number `d`, find the **minimum boat capacity** needed to ship all weights within `d` days.

- Weights are loaded in the **same order** as they appear.
- On any day, the total weight must **not exceed** the capacity.

Example:

```
Input: weights = [1, 2, 1], d = 2
Output: 3
Day 1 -> 1, 2
Day 2 -> 1
```

### Core Idea

This is not a search over the array. It is a search over the **answer space** - the ==possible ship capacities.==

Two facts make binary search possible here:

1. There is a natural lower and upper bound on the answer:
    - Lower bound: the largest single weight in the list (the ship must at least be able to carry the heaviest package).
    - Upper bound: the sum of all weights (a ship this large ships everything in a single day).
2. The condition "can this capacity finish within D days?" is ==**monotonic**==. If a capacity `X` works, then any capacity larger than `X` also works, because a bigger ship can only carry the same load or more per day. This monotonic property is what makes binary search valid — you are searching for the smallest `X` where the condition flips from false to true.

Note: Monotonic mean ==moving in only one direction==—either consistently increasing or consistently decreasing without reversing that trend.

## Logic

### Step 1: Find the range of the answer

- The capacity cannot be less than `max(weights)`. Otherwise, the heaviest weight can never be loaded.
- The capacity never needs to be more than `sum(weights)`. With that capacity, everything ships in 1 day.
- So the answer is always between `max(weights)` and `sum(weights)`.

### Step 2: Find the pattern

- If a capacity works, every larger capacity also works.
- If a capacity does not work, every smaller capacity also does not work.
- This is a sorted yes/no pattern, so we can use **binary search on the answer**.
### Step 3: Helper function `daysNeeded(capacity)`

- Go through the weights in order. Keep a running load for the current day.
- If `currentLoad + weight > capacity`, the weight does not fit. Start a new day, and the new load is **only this weight**.
- Otherwise, the weight fits. Add it to the current load.
- Return the number of days used.

### Step 4: Binary search

- `mid` = middle capacity.
- If `daysNeeded(mid) <= d`, then `mid` works. Save it as the answer, and search for a smaller one (`high = mid - 1`).
- Else, `mid` is too small. Search for a larger one (`low = mid + 1`).

---

## Correct Code (C++)

```cpp
class Solution {
public:
    // Returns how many days are needed to ship all weights with the given capacity
    int daysNeeded(vector<int>& weights, int capacity) {
        int days = 1;          // at least one day is always needed
        int currentLoad = 0;   // total weight on the current day

        for (int weight : weights) {
            if (currentLoad + weight > capacity) {
                // Does not fit today: start a new day with this weight
                days++;
                currentLoad = weight;
            } else {
                // Fits today: add it to the current load
                currentLoad += weight;
            }
        }
        return days;
    }

    int shipWithinDays(vector<int>& weights, int days) {
        // Binary search on the answer
        int low = *max_element(weights.begin(), weights.end());   // smallest possible capacity
        int high = accumulate(weights.begin(), weights.end(), 0); // largest possible capacity
        int capacity = high;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (daysNeeded(weights, mid) <= days) {
                capacity = mid;   // this capacity works, save it
                high = mid - 1;   // search for a smaller one
            } else {
                low = mid + 1;    // too small, search for a larger one
            }
        }
        return capacity;
    }
};
```

---
## My Mistake

The two branches inside `daysNeeded` were swapped.

```cpp
// Wrong
if (weight + currentLoad > capacity) {
    currentLoad += weight;   // wrong: should start a new load
    days++;
} else currentLoad = weight; // wrong: should add to the load
```

```cpp
// Correct
if (currentLoad + weight > capacity) {
    days++;
    currentLoad = weight;    // new day starts with this weight
} else {
    currentLoad += weight;   // weight fits, add it
}
```

**Why the example still passed:** For `[1, 2, 1]`, `d = 2`, the wrong code gave 3 only by chance. The mistake shows up on other inputs.

**Rule to remember:**

- Does not fit: `days++` and `currentLoad = weight`
- Fits: `currentLoad += weight`

**Quick test to catch this error:** Use `d = 1`. The answer must be the sum of all weights.

---

## Dry Run 1: Correct code

Input: `weights = [1, 2, 1]`, `d = 2`

Setup: `low = 2` (max), `high = 4` (sum), `capacity = 4`

**Round 1:** `mid = 2 + (4 - 2) / 2 = 3`

|weight|currentLoad before|check|currentLoad after|days|
|---|---|---|---|---|
|1|0|0 + 1 = 1, not more than 3, add|1|1|
|2|1|1 + 2 = 3, not more than 3, add|3|1|
|1|3|3 + 1 = 4, more than 3, new day|1|2|

Days needed = 2, which is at most `d`. Capacity 3 works. Set `capacity = 3` and `high = 2`.

**Round 2:** `low = 2`, `high = 2`, so `mid = 2`

|weight|currentLoad before|check|currentLoad after|days|
|---|---|---|---|---|
|1|0|0 + 1 = 1, add|1|1|
|2|1|1 + 2 = 3, more than 2, new day|2|2|
|1|2|2 + 1 = 3, more than 2, new day|1|3|

Days needed = 3, which is more than `d`. Capacity 2 does not work. Set `low = 3`.

**End:** `low = 3` is greater than `high = 2`. The loop stops.

**Output: 3**

---

## Dry Run 2: Wrong code fails

Input: `weights = [1, 2, 3, 4, 5]`, `d = 1`

Correct answer: **15** (all weights in one day).

Setup: `low = 5`, `high = 15`, `capacity = 15`

**Wrong code, Round 1:** `mid = 10`

|weight|currentLoad before|check|currentLoad after|days|
|---|---|---|---|---|
|1|0|1 > 10? No, so `currentLoad = 1`|1|1|
|2|1|3 > 10? No, so `currentLoad = 2`|2|1|
|3|2|5 > 10? No, so `currentLoad = 3`|3|1|
|4|3|7 > 10? No, so `currentLoad = 4`|4|1|
|5|4|9 > 10? No, so `currentLoad = 5`|5|1|

Days = 1, so capacity 10 is accepted. But the real total is 15, so 10 should fail. The load is reset to the last weight instead of being added up.

The search continues: `mid = 7` fails, `mid = 8` fails, `mid = 9` is accepted. The wrong code returns **9**.

**Correct code, Round 1:** `mid = 10`

|weight|currentLoad before|check|currentLoad after|days|
|---|---|---|---|---|
|1|0|1 > 10? No, add|1|1|
|2|1|3 > 10? No, add|3|1|
|3|3|6 > 10? No, add|6|1|
|4|6|10 > 10? No, add|10|1|
|5|10|15 > 10? Yes, new day|5|2|

Days = 2, which is more than `d = 1`. Capacity 10 fails, so `low = 11`. The search keeps moving up until `mid = 15`, where days = 1. Then `capacity = 15`.

**Output: 15**

---

## Complexity

- **Time:** O(n * log(sum - max + 1)). Each capacity check costs O(n), and binary search makes about log(sum) checks.
- **Space:** O(1).

---

## Key Points

- The search is on the **answer** (the capacity), not on the array.
- The lower limit is `max(weights)`. The upper limit is `sum(weights)`.
- Save `capacity = mid` when it works, then try a smaller value.
- Weights must stay in order, so we cannot rearrange them.

## Related

- Koko Eating Bananas: a different counting rule (ceiling division per pile), so do not reuse this "combine until full" logic there.
- Nth Magical Number: also binary search on the answer.