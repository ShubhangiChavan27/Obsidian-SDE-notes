## Problem

Given a 2D array `envelopes` where:

```cpp
envelopes[i] = [width, height]
```

One envelope can fit into another **only if both width and height are strictly greater**.

We need to return the maximum number of envelopes that can be nested.

### Example

```text
Input:
[[5,4], [6,4], [6,7], [2,3]]

Output:
3
```

The nesting is:

```text
[2,3] → [5,4] → [6,7]
```

Because:

```text
2 < 5 < 6
3 < 4 < 7
```

---

# Key Idea

This is a **2D problem**, but we can convert it into a **1D LIS (Longest Increasing Subsequence)** problem.

### Steps

```text
2D envelopes
      ↓
Sort envelopes
      ↓
Width ascending
Height descending for equal widths
      ↓
Take only heights
      ↓
Find LIS of heights
      ↓
Answer
```

---

# Step 1: Sort the Envelopes

We sort using this rule:

1. Width → **ascending**
    
2. If width is equal → Height → **descending**
    

Example:

```text
Before:

[5,4]
[6,4]
[6,7]
[2,3]
```

After sorting:

```text
[2,3]
[5,4]
[6,7]
[6,4]
```

Notice:

```text
[6,7]
[6,4]
```

For the same width `6`, height is descending:

```text
7 → 4
```

---

# Why Height Must Be Descending for Equal Width?

This is the most important trick.

Consider:

```text
[6,4]
[6,7]
```

They **cannot** be nested.

Why?

For `[6,4]` to fit inside `[6,7]`:

```text
6 < 6   ❌
4 < 7   ✅
```

Width is equal, so nesting is impossible.

If we sorted equal widths by height **ascending**:

```text
[6,4]
[6,7]
```

Then heights would be:

```text
4, 7
```

LIS would incorrectly find:

```text
4 → 7
```

and think both envelopes can be nested.

But they cannot.

Therefore, for equal widths we sort height **descending**:

```text
[6,7]
[6,4]
```

Heights become:

```text
7, 4
```

Now LIS cannot select both:

```text
7 → 4   ❌
```

So the equal-width envelopes are correctly prevented from appearing together in the LIS.

> **Important:** Sorting `[6,7]` before `[6,4]` does NOT mean `[6,4]` is being put inside `[6,7]`. Sorting only determines the processing order.

---

# Step 2: Understand the Custom Sort

```cpp
sort(envelopes.begin(), envelopes.end(),
     [](vector<int>& a, vector<int>& b) {

         if (a[0] == b[0])
             return a[1] > b[1];

         return a[0] < b[0];
     });
```

## What is `sort()`?

For a normal vector:

```cpp
vector<int> nums = {5, 2, 8, 1};

sort(nums.begin(), nums.end());
```

Result:

```text
1 2 5 8
```

But here `envelopes` is a:

```cpp
vector<vector<int>>
```

Each element is:

```text
[width, height]
```

So we provide our own sorting rule.

---

# What is this?

```cpp
[](vector<int>& a, vector<int>& b)
```

This is a **lambda function**.

You can think of it as:

> "Tell `sort()` which of these two envelopes should come first."

Here:

```text
a = one envelope
b = another envelope
```

For example:

```text
a = [5,4]
b = [6,7]
```

The lambda compares them.

---

# Custom Sorting Logic

```cpp
if (a[0] == b[0])
    return a[1] > b[1];

return a[0] < b[0];
```

Remember:

```text
[width, height]
   ↑       ↑
  a[0]    a[1]
```

### Case 1: Different widths

```cpp
return a[0] < b[0];
```

Means:

> Smaller width comes first.

Example:

```text
[5,4]
[6,7]
```

Because:

```text
5 < 6
```

---

### Case 2: Same width

```cpp
if (a[0] == b[0])
    return a[1] > b[1];
```

Means:

> For equal widths, larger height comes first.

Example:

```text
[6,4]
[6,7]
```

becomes:

```text
[6,7]
[6,4]
```

because:

```text
7 > 4
```

---

# Step 3: Extract Heights

After sorting:

```text
[2,3]
[5,4]
[6,7]
[6,4]
```

Take only the heights:

```text
3, 4, 7, 4
```

Now the problem becomes:

> Find the Longest Increasing Subsequence of:

```text
3, 4, 7, 4
```

The LIS is:

```text
3 → 4 → 7
```

Length:

```text
3
```

Therefore the answer is:

```text
3
```

---

# Step 4: LIS Using lower_bound()

We use:

```cpp
vector<int> ans;
```

For every height:

```cpp
int index = lower_bound(
    ans.begin(),
    ans.end(),
    height
) - ans.begin();
```

### What does `lower_bound()` find?

It finds the **first position where `height` can be inserted without breaking sorted order**.

In other words:

```text
first element >= height
```

Then:

```cpp
if (index == ans.size())
    ans.push_back(height);
else
    ans[index] = height;
```

This is the same LIS technique used in the **Longest Increasing Subsequence** problem.

---

# Complete Code

```cpp
class Solution {
public:
    int maxEnvelopes(vector<vector<int>>& envelopes) {

        // Step 1: Sort
        // Width  -> ascending
        // Height -> descending if width is same
        sort(envelopes.begin(), envelopes.end(),
             [](vector<int>& a, vector<int>& b) {

                 if (a[0] == b[0])
                     return a[1] > b[1];

                 return a[0] < b[0];
             });

        // Step 2: Find LIS on heights
        vector<int> ans;

        for (auto envelope : envelopes) {

            int height = envelope[1];

            int index = lower_bound(
                ans.begin(),
                ans.end(),
                height
            ) - ans.begin();

            if (index == ans.size()) {
                ans.push_back(height);
            }
            else {
                ans[index] = height;
            }
        }

        return ans.size();
    }
};
```

---

# Dry Run

Input:

```text
[[5,4], [6,4], [6,7], [2,3]]
```

### After sorting

```text
[2,3]
[5,4]
[6,7]
[6,4]
```

### Heights

```text
3 4 7 4
```

### Process 3

```text
ans = []
```

`3` is added:

```text
ans = [3]
```

### Process 4

```text
ans = [3]
```

`4` is greater than `3`, so add:

```text
ans = [3,4]
```

### Process 7

```text
ans = [3,4]
```

`7` is greater than `4`:

```text
ans = [3,4,7]
```

### Process 4

```text
ans = [3,4,7]
```

`lower_bound(4)` gives index `1`.

Replace:

```text
ans = [3,4,7]
```

Length remains:

```text
3
```

---

# Why `lower_bound()`?

For **strictly increasing LIS**, we use:

```cpp
lower_bound()
```

because it finds:

```text
first element >= target
```

This prevents duplicate/equal heights from increasing the LIS length.

---

# Complexity

### Sorting

```text
O(n log n)
```

### LIS

Each element uses binary search:

```text
O(log n)
```

For `n` envelopes:

```text
O(n log n)
```

### Overall

```text
Time:  O(n log n)
Space: O(n)
```

---

# Interview Explanation

If asked to explain the approach:

> First, sort the envelopes by width in ascending order. For envelopes having the same width, sort their heights in descending order. This is important because envelopes with the same width cannot be nested, and ==descending height prevents them from appearing together in an increasing subsequence.== After sorting, we only need to find the Longest Increasing Subsequence of the heights. We use binary search with `lower_bound()` to calculate the LIS in `O(n log n)` time.

---

# ⭐ Key Takeaways

```text
Russian Doll Envelopes
        ↓
Sort
        ↓
Width ↑
Height ↓ for equal width
        ↓
LIS on height
        ↓
lower_bound()
        ↓
O(n log n)
```

### Remember this pattern

For a 2D problem where **both dimensions must increase strictly**:

```text
First dimension → ascending
Second dimension → descending when first dimension is equal
Then → LIS on second dimension
```

This pattern is extremely important for interview problems involving **2D nesting / pairs / envelopes**