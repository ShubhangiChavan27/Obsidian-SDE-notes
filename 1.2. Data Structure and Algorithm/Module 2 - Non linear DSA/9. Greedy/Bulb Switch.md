tags: [dsa, math, perfect-square, leetcode] aliases: [Bulb Switcher, Bulb Switch] difficulty: Medium

## 1. Problem

There are `n` bulbs. At the start, all are **off**.

- Round 1: turn on all bulbs.
- Round 2: toggle every 2nd bulb (on becomes off, off becomes on).
- Round 3: toggle every 3rd bulb.
- Round `i`: toggle every `i`-th bulb.
- Round `n`: toggle only the last bulb.

Return the number of bulbs that are **on** after `n` rounds.

### Examples

```
Input:  n = 3
Output: 1
```

```
Input:  n = 0
Output: 0
```

In example 1, the bulbs change like this: `[off, off, off]` then `[on, on, on]` then `[on, off, on]` then `[on, off, off]`. Only 1 bulb is on.

> [!note] This is a **math** problem, not a greedy one. The trick is to see the pattern, and then no simulation is needed.

---

## 2. Logic Explanation

### Step 1: When is bulb number `k` toggled?

Bulb `k` is toggled in round `i` when `i` divides `k`. So bulb `k` is toggled **once for each divisor of `k`**.

Example: bulb 6 is toggled in rounds 1, 2, 3 and 6 (the divisors of 6). That is 4 toggles.

### Step 2: When does a bulb end up ON?

- A bulb starts **off**.
- After an **odd** number of toggles, it is **on**.
- After an **even** number of toggles, it is **off**.

So bulb `k` is on if and only if `k` has an **odd number of divisors**.

### Step 3: Which numbers have an odd number of divisors?

Divisors usually come in pairs. For 6: (1, 6) and (2, 3). A pair gives 2 divisors, so the count is even.

A number has an odd count only when one divisor pairs with **itself**. That happens when `k = d * d`, so `k` is a **perfect square**.

Example: 9 has divisors 1, 3, 9. The pairs are (1, 9) and (3, 3). The divisor 3 is paired with itself, so the count is 3, which is odd.

### Step 4: Count the perfect squares

The bulbs that stay on are the perfect squares up to `n`: 1, 4, 9, 16, ... The number of perfect squares from 1 to `n` is:

```
answer = floor(sqrt(n))
```

For example, if `n = 10`, the perfect squares are 1, 4 and 9. That is 3, and `floor(sqrt(10)) = 3`.

---

## 3. Code (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

// Returns the number of bulbs that are on after n rounds.
int bulbSwitch(int n) {
    // Start with the value given by the sqrt function
    long long root = (long long) sqrt((double) n);

    // Fix small floating point errors:
    // make sure root * root <= n and (root + 1) * (root + 1) > n
    while (root * root > n) {
        root--;
    }
    while ((root + 1) * (root + 1) <= n) {
        root++;
    }

    return (int) root;
}

int main() {
    int n = 3;

    cout << bulbSwitch(n) << endl;  // Output: 1
    return 0;
}
```

---

## 4. Dry Run

### Example 1: `n = 3`

**Divisors of each bulb:**

|Bulb|Divisors|Number of toggles|Final state|
|---|---|---|---|
|1|1|1 (odd)|on|
|2|1, 2|2 (even)|off|
|3|1, 3|2 (even)|off|

Only bulb 1 is on.

**Using the formula:**

|Step|Calculation|Value|
|---|---|---|
|1|sqrt(3)|about 1.73|
|2|root = 1|1|
|3|check: 1 * 1 = 1 <= 3, and 2 * 2 = 4 > 3|root stays 1|

**Answer: 1**

### Example 2: `n = 0`

|Step|Calculation|Value|
|---|---|---|
|1|sqrt(0)|0|
|2|root = 0|0|
|3|check: 0 * 0 = 0 <= 0, and 1 * 1 = 1 > 0|root stays 0|

**Answer: 0**

### Extra example: `n = 10`

|Bulb|Divisors|Number of toggles|Final state|
|---|---|---|---|
|1|1|1|on|
|2|1, 2|2|off|
|3|1, 3|2|off|
|4|1, 2, 4|3|on|
|5|1, 5|2|off|
|6|1, 2, 3, 6|4|off|
|7|1, 7|2|off|
|8|1, 2, 4, 8|4|off|
|9|1, 3, 9|3|on|
|10|1, 2, 5, 10|4|off|

The bulbs that are on: 1, 4 and 9. That is **3**, and `floor(sqrt(10)) = 3`.

---

## 5. Complexity

- **Time:** O(1) (the correction loops run at most a few times).
- **Space:** O(1).

### Brute force (for comparison)

Simulate all `n` rounds and toggle the bulbs. This takes about O(n log n) time, because round `i` touches `n / i` bulbs. It is too slow for a very large `n`, and it is not needed because of the pattern above.

---

## 6. Key Points to Remember

- Bulb `k` is toggled once for each divisor of `k`.
- A bulb is on only if it was toggled an **odd** number of times.
- Only **perfect squares** have an odd number of divisors.
- Answer = number of perfect squares from 1 to `n` = `floor(sqrt(n))`.
- Fix floating point errors by checking `root * root <= n` with integers (use `long long` to avoid overflow).