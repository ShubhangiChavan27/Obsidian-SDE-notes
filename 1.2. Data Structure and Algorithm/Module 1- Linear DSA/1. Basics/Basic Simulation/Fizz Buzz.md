---
Given an integer `n`, return _a string array_ `answer` _(**1-indexed**) where_:

- `answer[i] == "FizzBuzz"` if `i` is divisible by `3` and `5`.
- `answer[i] == "Fizz"` if `i` is divisible by `3`.
- `answer[i] == "Buzz"` if `i` is divisible by `5`.
- `answer[i] == i` (as a string) if none of the above conditions are true.

**Example 1:**

**Input:** n = 3
**Output:** ["1","2","Fizz"]

**Example 2:**

**Input:** n = 5
**Output:** ["1","2","Fizz","4","Buzz"]

## Bugs in My Original Solution

**1. Syntax errors** — general syntax mistakes.  [[General Syntax mistakes]]

**2. <mark style="background: #BBFABBA6;">Loop range</mark>** — FizzBuzz numbers run 1 to n, not 0 to n-1.

```cpp
// Wrong
for (int i = 0; i < n; i++)

// Right
for (int i = 1; i <= n; i++)
```

Since `i` now represents the actual number (1 to n) but the vector index still starts at 0, store results at `i - 1`.

**3. Storing an int where a string is expected**

```cpp
answer[i] = i;              // wrong — answer is vector<string>, i is int
answer[i - 1] = to_string(i); // right
```

## Correct Solution

```cpp
class Solution {
public:
    vector<string> fizzBuzz(int n) {
        vector<string> answer(n);

        for (int i = 1; i <= n; i++)
        {
            if (i % 3 == 0 && i % 5 == 0)
                answer[i - 1] = "FizzBuzz";
            else if (i % 3 == 0)
                answer[i - 1] = "Fizz";
            else if (i % 5 == 0)
                answer[i - 1] = "Buzz";
            else
                answer[i - 1] = to_string(i);
        }

        return answer;
    }
};
```

**Example trace (n = 5):**

```
index:    0      1       2       3      4
answer = ["1", "2", "Fizz", "4", "Buzz"]
```

## Key C++ Concepts

**Index vs. problem number** — the core idea behind the `i - 1` (or `i + 1`, depending on loop style):

```
Problem numbers:  1  2  3  4  5
Vector indices:   0  1  2  3  4
```

If looping `i` from 0 to n-1 instead, the actual number is `i + 1`. Either way, keep "the number" and "the index" mentally separate — this prevents the ==classic off-by-one== bug.

**`vector<string> answer(n)` vs `vector<string> answer[n]`**

- `answer(n)` → constructor call → **one** vector holding n string elements (all `""` initially). This is what you want for FizzBuzz.
- `answer[n]` → **array of n separate vectors**. Different thing entirely.

**Assigning to `answer[i]`** — since each slot is a `string`, assign directly: `answer[i]` is one string → assign one string directly "Fizz" instead of {"Fizz"}

**Look at the type of `answer[i]`, not just the name `answer`.**

- `vector<string> answer(n)` → `answer[i]` is **string** → `"Fizz"`
- `vector<string> answer[n]` → `answer[i]` is **vector<string>** → `{"Fizz"}`

## Related

- [[`push_back()` vs Pre-sized Indexing]]