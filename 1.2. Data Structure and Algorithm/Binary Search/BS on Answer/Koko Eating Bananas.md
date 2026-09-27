
---
## Bug 1: Wrong Algorithm Logic (Combining Piles Instead of Per-Pile Ceiling Division)

**Category (new):** Errors > Logic > Wrong Problem Pattern Applied

### The mistake

```cpp
bool Helper(int numberofbananas, vector<int>& piles, int n, int h){
    int hour = 1;
    int count = 0;
    for(int i = 0; i < n; i++){
        if((count + piles[i]) <= numberofbananas) count += numberofbananas;
        else{
            count = numberofbananas;
            hour++;
        }
    }
    if(hour <= h) return true;
    else return false;
}
```

This code tries to combine multiple piles into a single hour, moving to the next hour only once a running total would exceed the speed. That is the logic for the "Ship Packages Within D Days" problem, where items can be grouped together in one unit of capacity.

### Why it is wrong here

In this problem, each pile must be handled on its own. If a pile is bigger than the eating speed, Koko needs more than one hour just for that pile — and any bananas left over in that pile do **not** carry into the next pile or count toward the next hour. The correct time for one pile is:

```
hours_for_pile = ceil(pile_size / speed)
```

### The fix

```cpp
bool Helper(int speed, vector<int>& piles, int n, int h){
    long long hours = 0;
    for(int i = 0; i < n; i++){
        hours += (piles[i] + speed - 1) / speed;  // ceil(piles[i] / speed)
    }
    return hours <= h;
}
```

### Lesson

Before reusing a binary-search-on-answer template from a previous problem, ==check whether the "cost function" actually matches==. "Combine until overflow, else move to next unit" (Ship Packages) and "process each item independently, rounding up" (Koko) look similar in shape but are different patterns. [[Capacity To Ship Packages Within D Days]]

---

## Bug 2: Signed Int Overflow in Ceiling Division

**Category:** Errors > Logic > Type Cast Before Modulo (Integer Overflow) — same overflow family as the Nth Magical Number bug, but here it appears in an addition inside a ceiling-division expression rather than in a modulo.

### The mistake

```cpp
long long hours = 0;
hours += (piles[i] + speed - 1) / speed;
```

Even though `hours` is `long long`, the right-hand side `(piles[i] + speed - 1) / speed` is computed entirely in `int` arithmetic first. Only the final result is converted to `long long` when added to `hours`.

### Why it is wrong

`piles[i]` and `speed` can each be as large as 10^9 in this problem. Their sum can exceed the maximum value an `int` can hold (about 2.1 × 10^9), so the addition overflows **before** the division happens — the `long long` type of `hours` does not help, because the overflow already occurred in the smaller expression.

### The fix

Cast one operand to `long long` so the whole expression is promoted:

```cpp
hours += ((long long)piles[i] + speed - 1) / speed;
```

### Lesson

Declaring the _result_ variable as `long long` is not enough. Every sub-expression that could overflow must itself be forced into `long long` arithmetic — usually by casting the first operand involved in the risky operation (addition, multiplication, etc.) before that operation happens.

---

## Full Corrected Code

```cpp
class Solution {
public:
    bool Helper(int speed, vector<int>& piles, int n, int h){
        long long hours = 0;
        for(int i = 0; i < n; i++){
            hours += ((long long)piles[i] + speed - 1) / speed;
        }
        return hours <= h;
    }

    int minEatingSpeed(vector<int>& piles, int h) {
        int n = piles.size();
        int low = 1, high = 0;
        for(int i = 0; i < n; i++){
            if(piles[i] > high) high = piles[i];
        }
        int ans = high;
        while(low <= high){
            int mid = low + (high - low) / 2;
            if(Helper(mid, piles, n, h)){
                ans = mid;
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }
        return ans;
    }
};
```