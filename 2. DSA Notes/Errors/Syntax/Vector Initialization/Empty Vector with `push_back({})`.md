## 1. Basic idea

If `ans` is a 2D vector:

```
vector<vector<int>> ans;
```

then:

```
ans.push_back({});
```

adds **one empty** `**vector<int>**` to `ans`.

---

## 2. What happens to `size()`?

Before:

```
vector<vector<int>> ans;
```

```
ans.size() = 0
```

After:

```
ans.push_back({});
```

```
ans.size() = 1
ans[0].size() = 0
```

Think of it as:

```
ans
│
└── [ ]   ← empty vector
```

So:

- `ans.size()` → number of vectors inside `ans`
    
- `ans[0].size()` → number of integers inside the first vector
    
---

## 3. Why does `{}` mean an empty vector?

Suppose:

```
vector<vector<int>> ans;
```

The type expected by `push_back()` is:

```
vector<int>
```

Therefore:

```
ans.push_back({});
```

is interpreted as:

```
ans.push_back(vector<int>{});
```

It inserts an empty `vector<int>`.

---

## 4. Compare with a non-empty vector

```
ans.push_back({1, 2, 3});
```

Result:

```
ans
│
└── [1, 2, 3]
```

Therefore:

```
ans.size()       = 1
ans[0].size()    = 3
```

Whereas:

```
ans.push_back({});
```

Result:

```
ans
│
└── [ ]
```

Therefore:

```
ans.size()       = 1
ans[0].size()    = 0
```

---

## 5. Very important distinction

### `ans.size()`

Counts the **inner vectors**.

```
vector<vector<int>> ans;

ans.push_back({});
ans.push_back({1, 2});
ans.push_back({3, 4, 5});
```

Now:

```
ans.size() = 3
```

Because there are 3 inner vectors.

### Individual inner vector size

```
ans[0].size() = 0
ans[1].size() = 2
ans[2].size() = 3
```

Visual:

```
ans
│
├── [ ]          ← size 0
├── [1, 2]       ← size 2
└── [3, 4, 5]    ← size 3
```

---

## 6. Why is this useful in Backtracking?

This is especially important in problems where we need to generate **all combinations**.

For example, for generating well-formed parentheses:

```
vector<string> ans;

ans.push_back("");
```

The idea is similar: start with an **empty valid combination**, then build larger combinations from it.

For a 2D integer result:

```
vector<vector<int>> ans;

ans.push_back({});
```

you are saying:

> "Initially, one valid combination is the empty combination."

This becomes useful when the input has an empty case, such as `n = 0`.

---

## 7. Quick memory trick

Remember:

```
ans.push_back({});
```

means:

> **Push one empty element into** `**ans**`**.**

If:

```
ans = vector<vector<int>>
```

then the empty element is:

```
vector<int>{}
```

So:

```
ans.size()       // 1
ans[0].size()    // 0
```

---

## 8. One-line revision note

> `ans.push_back({})` adds one empty inner vector. Therefore `ans.size()` becomes `1`, while `ans[0].size()` remains `0`.