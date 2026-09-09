## Loop Condition Excludes Boundary Value

**Problem:** LeetCode 367 - Valid Perfect Square

### The Bug

```cpp
class Solution {
public:
    bool isPerfectSquare(int num) {
        for(int i=1;(long long)i*i<num;i++){
            if(i*i==num) return true;
        }
        return false;
    }
};
```

The loop condition is `i*i < num` (strictly less than). Inside the loop, the code checks `if(i*i==num)`. This check can never succeed, because the loop only keeps running while `i*i` is strictly less than `num`. As soon as `i*i` reaches `num`, the loop condition becomes false and the loop stops - before the equality check ever gets a chance to see that value.

### Trace Through num = 4

- i=1: is 1_1 < 4? Yes, enter loop. Is 1_1 == 4? No.
- i=2: is 2*2 < 4? No (4 is not less than 4). Loop stops here.
- Function returns false, but 4 is a perfect square. Wrong answer.

### Trace Through num = 1

- i=1: is 1*1 < 1? No. Loop body never runs.
- Function returns false, but 1 is a perfect square. Wrong answer.

### The Pattern

[[Count check inside loop]]
This is the same family of bug as "Count Check Inside Loop" - a check placed inside a loop that the loop's own entry condition has already ruled out. Here it is the boundary value itself, `i*i == num`, that gets excluded before it can be tested. 

### The Fix

Change the loop condition from `<` to `<=` so the boundary value is actually reached and tested:

```cpp
class Solution {
public:
    bool isPerfectSquare(int num) {
        for (long long i = 1; i * i <= num; i++) {
            if (i * i == num) return true;
        }
        return false;
    }
};
```

Note: `i` itself is declared as `long long`, not just cast at the multiplication. This avoids overflow or incorrect comparisons for large `num` (up to 2^31 - 1).

### Faster Approach: Binary Search

The loop above is O(sqrt(num)). A binary search version runs in O(log num):

```cpp
class Solution {
public:
    bool isPerfectSquare(int num) {
        long long low = 1, high = num;
        while (low <= high) {
            long long mid = low + (high - low) / 2;
            long long square = mid * mid;
            if (square == num) return true;
            else if (square < num) low = mid + 1;
            else high = mid - 1;
        }
        return false;
    }
};
```

### Takeaway

When a check inside a loop mirrors the loop's own exit condition, ==check whether the exit condition already excludes the value being tested.== Using `<=` instead of `<` (or vice versa) at loop boundaries is a common place for this kind of bug to hide.