[[Number of Even and Odd bits]]
## 1. Important Rule

The **type of the vector determines what `push_back()` can add**.

If we declare:

```cpp
vector<int> output;
```

then `output` can store **only `int` values**.

```cpp
output.push_back(5);        // ✅
output.push_back(evenCount); // ✅
```

But this is invalid:

```cpp
output.push_back({evenCount, oddCount}); // ❌
```

because `{evenCount, oddCount}` contains **two values**, while `vector<int>` expects **one `int`**.

---

## 2. If We Want to Store Two Values Together

Use:

```cpp
vector<pair<int, int>> output;
```

Then:

```cpp
output.push_back({evenCount, oddCount}); // ✅
```

Example:

```cpp
vector<pair<int, int>> output;

int evenCount = 3;
int oddCount = 5;

output.push_back({evenCount, oddCount});
```

The vector now contains:

```text
(3, 5)
```

Access the values using:

```cpp
output[0].first   // 3
output[0].second  // 5
```

---

## 3. If We Want Both Values Separately

If the requirement is to keep a `vector<int>`:

```cpp
vector<int> output;
```

then add them separately:

```cpp
output.push_back(evenCount);
output.push_back(oddCount);
```

For:

```text
evenCount = 3
oddCount  = 5
```

the vector becomes:

```text
[3, 5]
```

---

## 4. Quick Comparison

|Declaration|What it stores|Correct `push_back()`|
|---|---|---|
|`vector<int>`|Individual integers|`output.push_back(x)`|
|`vector<pair<int,int>>`|Pairs of integers|`output.push_back({x, y})`|
|`vector<string>`|Strings|`output.push_back("hello")`|

---

## 5. Remember This

### `vector<int>`

```cpp
vector<int> output;

output.push_back(x);       // ✅
output.push_back({x, y});  // ❌
```

### `vector<pair<int,int>>`

```cpp
vector<pair<int,int>> output;

output.push_back({x, y});  // ✅
```

### Simple Rule

> **`push_back()` must receive one element of the same type that the vector stores.**

So:

```cpp
vector<int>
```

→ one `int`

```cpp
vector<pair<int,int>>
```

→ one `pair<int,int>`

---

## 6. Common Mistake

❌ Wrong:

```cpp
vector<int> output;

output.push_back({evenCount, oddCount});
```

Because:

```text
vector<int>
     ↓
expects ONE int

{evenCount, oddCount}
     ↓
contains TWO ints
```

✅ Correct if storing separately:

```cpp
output.push_back(evenCount);
output.push_back(oddCount);
```

✅ Correct if storing together:

```cpp
vector<pair<int,int>> output;
output.push_back({evenCount, oddCount});
```

---

## Key Takeaway

When using `push_back()`, always ask:

**"What is the type of my vector?"**

```cpp
vector<int> output;
```

means:

> "I can put one integer at a time."

```cpp
vector<pair<int,int>> output;
```

means:

> "I can put one pair of integers at a time."