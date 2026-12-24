## GCD of Smallest and Largest Element in an Array

**Problem:** Given an integer array `nums`, return the GCD of the smallest and largest numbers in it.

Example: `nums = [2,5,6,9,10]` → smallest = 2, largest = 10 → GCD = 2 Example: `nums = [7,5,6,8,3]` → smallest = 3, largest = 8 → GCD = 1

## Approach 1: Euclidean Algorithm

Core idea: `GCD(a, b) = GCD(b, a % b)`, repeated until the second number becomes 0. At that point, the first number is the answer.

```cpp
class Gcd {
public:
    int gcd(vector<int> input) {
        int smallest = *min_element(input.begin(), input.end());
        int largest = *max_element(input.begin(), input.end());
        return findGcd(smallest, largest);
    }

    int findGcd(int smallest, int largest) {
        if (largest == 0) return smallest;
        return findGcd(largest, smallest % largest);
    }
};
```

**Key rule:** in `findGcd(a, b)`, the next call is always `findGcd(b, a % b)` — the ==second number moves to the front, and the remainder becomes the new second number.==

**Trace with (2, 10):**

1. `findGcd(2, 10)` → `findGcd(10, 2 % 10)` → `findGcd(10, 2)`
2. `findGcd(10, 2)` → `findGcd(2, 10 % 2)` → `findGcd(2, 0)`
3. `findGcd(2, 0)` → `largest == 0` → return `2` ✔️

**Common bugs to avoid:**

- Base case must return `smallest`, not `0`, when `largest == 0`.
- The two arguments must swap on each call — keeping the same variable in the first position every time causes ==infinite recursion.==

## Approach 2: Brute Force

Core idea: the GCD can never be larger than the smaller of the two numbers. So check every candidate from `mn` down to `1`; the first one that divides both evenly is the GCD.

```cpp
class Gcd {
public:
    int gcd(vector<int> nums) {
        int mn = nums[0], mx = nums[0];
        for(auto n: nums) {
            if(n > mx) mx = n;
            if(n < mn) mn = n;
        }
        for(int i = mn; i >= 1; i--) {
            if((mn % i == 0) && (mx % i == 0)) return i;
        }
        return 1;
    }
};
```

`return 1` at the end is a safety fallback — 1 always divides every integer, so the loop is guaranteed to find a match by the time `i` reaches 1.

**Trace with `[2,5,6,9,10]`:** mn=2, mx=10 → i=2: 2%2==0 and 10%2==0 → return 2 ✔️ 
**Trace with `[7,5,6,8,3]`:** mn=3, mx=8 → i=3: 8%3≠0 → i=2: 3%2≠0 → i=1: match → return 1 ✔️

## Comparison

||Euclidean|Brute Force|
|---|---|---|
|Time complexity|O(log(min(a,b)))|O(min(a,b))|
|Speed|Fast even for huge numbers|Fine only when values are small (e.g. ≤ 1000)|
|Readability|Requires understanding the swap/modulo trick|Very intuitive — "try every number, biggest first"|

Euclidean is the standard, faster approach (used in cryptography, competitive programming with large numbers). Brute force works fine here since `nums[i] <= 1000`.

**Connection to the Euclidean GCD algorithm** this is the same reasoning behind why `findGcd` runs in `O(log(min(a,b)))` time — each step reduces the number by a proportional/multiplicative factor rather than a fixed amount, so the total number of steps grows logarithmically rather than linearly.  [[Repeated division O(log n)]]