O(n log n)

## Problem

Given an integer array `nums`, find the length of the **Longest Increasing Subsequence (LIS)**.

### Example

```
Input:
[10, 9, 2, 5, 3, 7, 101, 18]

Output:
4
```

One possible LIS is:

```
[2, 3, 7, 101]
```

---

## Core Idea

We maintain a vector called `ans`.

**Important:** `ans` is **not necessarily the actual LIS**.

Instead, for every possible subsequence length, `ans` stores the  
**smallest possible ending value**.

For example:

```
ans = [2, 3, 7, 18]
```

means:

```
Length 1 → smallest possible tail = 2
Length 2 → smallest possible tail = 3
Length 3 → smallest possible tail = 7
Length 4 → smallest possible tail = 18
```

Therefore:

```
ans.size() = 4
```

So the LIS length is `4`.

---

# Lower Bound

For LIS, we use:

```
lower_bound()
```

### Definition

> **Lower Bound = first element >= target**

Example:

```
ans = [2, 3, 7, 101]
target = 18
```

We find the first element greater than or equal to `18`:

```
2   3   7   [101]
             ↑
          101 >= 18
```

So:

```
index = 3
```

### Lower Bound vs Upper Bound

Function Finds

---

`lower_bound(x)` First element `>= x`  
`upper_bound(x)` First element `> x`

Memory trick:

```
LOWER → >=
UPPER → >
```

For **strictly increasing LIS**, use `lower_bound`.

---

# C++ Code

```
class Solution {
public:
    int lengthOfLIS(vector<int>& nums) {

        vector<int> ans;

        for(auto it : nums) {

            int index = lower_bound(ans.begin(), ans.end(), it)
                        - ans.begin();

            if(index == ans.size()) {
                ans.push_back(it);
            }
            else {
                ans[index] = it;
            }
        }

        return ans.size();
    }
};
```

---

# Understanding the Code

## 1. Create `ans`

```
vector<int> ans;
```

Initially:

```
ans = []
```

This vector will store the smallest possible tail values.

---

## 2. Traverse the array

```
for(auto it : nums)
```

`it` represents each element of `nums`.

For:

```
[10, 9, 2, 5, 3, 7, 101, 18]
```

the values of `it` are:

```
10 → 9 → 2 → 5 → 3 → 7 → 101 → 18
```

---

## 3. Find the Lower Bound

```
int index = lower_bound(ans.begin(), ans.end(), it)
            - ans.begin();
```

`lower_bound()` returns an **iterator**.

Subtracting:

```
ans.begin()
```

converts that iterator into an index.

So:

```
lower_bound(ans.begin(), ans.end(), it) - ans.begin()
```

means:

> Find the index of the first element in `ans` that is `>= it`.

---

## 4. If `index == ans.size()`

```
if(index == ans.size()) {
    ans.push_back(it);
}
```

This means there is **no element >=** `**it**`.

Therefore, `it` is greater than all elements in `ans`.

So we can extend the length:

```
ans.push_back(it);
```

Example:

```
ans = [2, 3, 7]
it = 101
```

There is no element `>= 101`.

Therefore:

```
ans = [2, 3, 7, 101]
```

The length increases from `3` to `4`.

---

## 5. Otherwise Replace

```
else {
    ans[index] = it;
}
```

If an element `>= it` exists, replace it with `it`.

Why?

Because a **smaller tail is better**.

Example:

```
ans = [2, 3, 7, 101]
it = 18
```

Lower bound finds:

```
2   3   7   [101]
             ↑
```

So:

```
index = 3
```

Replace:

```
ans[3] = 18
```

Now:

```
ans = [2, 3, 7, 18]
```

We still have a subsequence length of `4`, but the ending value is  
smaller.

A smaller ending value gives us a better chance of extending the  
subsequence later.