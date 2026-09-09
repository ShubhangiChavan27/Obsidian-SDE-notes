
Vector Initialization: `answer[n]` vs `answer(n)`
## The Bug

```cpp
vector<string> answer[n];
```

This looks like "a vector of n strings," but it is not. It creates an **array of n vectors**. Each `answer[i]` is itself a `vector<string>`, not a string.

So this line fails:

```cpp
answer[i] = "FizzBuzz";
```

C++ complains because you are trying to put a `string` into a slot that is a `vector<string>`.

## The Fix

```cpp
vector<string> answer(n);
```

Parentheses `()` call the vector **constructor**. This creates one vector that already has `n` string slots inside it, all set to empty strings at the start.

## Rule to remember

|Syntax|Meaning|
|---|---|
|`vector<string> answer(n);`|One vector of n strings|
|`vector<string> answer[n];`|An array of n vectors|

Square brackets `[n]` after a type name make a plain C-style array. Parentheses `(n)` after a vector type call its constructor.

**Look at the type of `answer[i]`, not just the name `answer`.**

- `vector<string> answer(n)` → `answer[i]` is **string** → `"Fizz"`
- `vector<string> answer[n]` → `answer[i]` is **vector<string>** → `{"Fizz"}`

## See also

[[`push_back()` vs Pre-sized Indexing]] — a different but related vector initialization trap: mixing `push_back()` with a pre-sized vector.

[[Vector of Vectors-Spiral Matrix]] — a related trap when initializing a vector of vectors with a size argument.