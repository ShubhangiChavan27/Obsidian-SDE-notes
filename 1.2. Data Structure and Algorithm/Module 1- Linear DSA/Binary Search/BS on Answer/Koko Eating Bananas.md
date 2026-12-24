## Problem

Given an array `arr[]` where `arr[i]` is the number of bananas in pile `i`, and a number `k` (the hours available), find the **minimum eating speed** so that all bananas are eaten within `k` hours.

- ==Speed== means bananas per hour.
- In one hour, Koko eats from **one pile only**.
- If a pile has fewer bananas than the speed, she finishes that pile and waits for the next hour. She does not start another pile in the same hour.

Example:

```
Input: arr = [3, 6, 7, 11], k = 8
Output: 4
```

---
## Logic

### Step 1: Find the range of the answer

- The lowest speed is `1`. She must eat at least 1 banana per hour.
- The highest useful speed is `max(arr)`. At this speed, every pile takes exactly 1 hour. A faster speed gives no benefit.
- So the answer is between `1` and `max(arr)`.

### Step 2: Find the pattern

- If a speed finishes in `k` hours or less, every faster speed also works.
- If a speed is too slow, every slower speed is also too slow.
- This is a sorted yes/no pattern, so we use **binary search on the answer**.

### Step 3: Helper function `hoursNeeded(speed)`

- Each pile takes `ceil(pile / speed)` hours.
- Add the hours of all piles.
- Integer ceiling division: `(pile + speed - 1) / speed`

Examples of the ceiling formula:

|pile|speed|formula|hours|
|---|---|---|---|
|7|3|(7 + 3 - 1) / 3 = 9 / 3|3|
|6|3|(6 + 3 - 1) / 3 = 8 / 3|2|

### Step 4: Binary search

- `mid` = middle speed.
- If `hoursNeeded(mid) <= k`, the speed works. Save it, and search for a slower one (`high = mid - 1`).
- Else, the speed is too slow. Search for a faster one (`low = mid + 1`).

---
## Code (C++)

```cpp
class Solution {
public:
    int kokoEat(vector<int>& arr, int k) {
        int low = 1;                                   // slowest possible speed
        int high = *max_element(arr.begin(), arr.end()); // fastest useful speed
        int answer = high; //High is slower speed and we want slower speed

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (hoursNeeded(arr, mid) <= k) {
                answer = mid;      // this speed works, save it
                high = mid - 1;    // search for a slower speed
            } else {
                low = mid + 1;     // too slow, search for a faster speed
            }
        }
        return answer;
    }

    // Returns the total hours needed to eat all piles at the given speed
    int hoursNeeded(vector<int>& arr, int speed) {
        int hours = 0;   // starts at 0 here (in Ship Packages, days started at 1)
        for (int pile : arr) {
            hours += (pile + speed - 1) / speed;   // ceiling of pile / speed
        }
        return hours;
    }
};
```

---
## Dry Run

Input: `arr = [3, 6, 7, 11]`, `k = 8`

Setup: `low = 1`, `high = 11`, `answer = 11`

**Round 1:** `mid = 1 + (11 - 1) / 2 = 6`

|pile|calculation|hours|
|---|---|---|
|3|(3 + 5) / 6 = 1|1|
|6|(6 + 5) / 6 = 1|1|
|7|(7 + 5) / 6 = 2|2|
|11|(11 + 5) / 6 = 2|2|

Total = 6, which is at most 8. Speed 6 works. Set `answer = 6` and `high = 5`.

**Round 2:** `low = 1`, `high = 5`, so `mid = 1 + (5 - 1) / 2 = 3`

|pile|calculation|hours|
|---|---|---|
|3|(3 + 2) / 3 = 1|1|
|6|(6 + 2) / 3 = 2|2|
|7|(7 + 2) / 3 = 3|3|
|11|(11 + 2) / 3 = 4|4|

Total = 10, which is more than 8. Speed 3 is too slow. Set `low = 4`.

**Round 3:** `low = 4`, `high = 5`, so `mid = 4 + (5 - 4) / 2 = 4`

|pile|calculation|hours|
|---|---|---|
|3|(3 + 3) / 4 = 1|1|
|6|(6 + 3) / 4 = 2|2|
|7|(7 + 3) / 4 = 2|2|
|11|(11 + 3) / 4 = 3|3|

Total = 8, which is at most 8. Speed 4 works. Set `answer = 4` and `high = 3`.

**End:** `low = 4` is greater than `high = 3`. The loop stops.

**Output: 4**

---
## Difference from Ship Packages Within D Days

Both problems use binary search on the answer, but the helper function is different.

||Ship Packages|Koko Eating Bananas|
|---|---|---|
|Search range|`max(arr)` to `sum(arr)`|`1` to `max(arr)`|
|Helper counts|Days|Hours|
|Starting count|`days = 1`|`hours = 0`|
|How items combine|Many weights share one day until the capacity is full|Each pile is separate; one pile per hour|
|Core calculation|Running load with a reset|Ceiling division per pile|

Do not reuse the "combine until full" logic here. Each pile is handled alone.

---
## Complexity

- **Time:** O(n * log(max)). Each speed check costs O(n), and binary search makes about log(max) checks.
- **Space:** O(1).

---

## Key Points

- The search is on the **speed**, not on the array.
- Range: `low = 1`, `high = max(arr)`.
- Ceiling division: `(pile + speed - 1) / speed`. [pile/speed + 1 -1 ]
- `hours` starts at `0`, because the total is built by adding hours of each pile.
- Save `answer = mid` when it works, then try a slower speed.
- For very large values, `pile + speed - 1` or the total `hours` may overflow `int`. Use `long long` if the limits are large.

## Related

- [[Capacity To Ship Packages Within D Days]]
- Nth Magical Number: also binary search on the answer.