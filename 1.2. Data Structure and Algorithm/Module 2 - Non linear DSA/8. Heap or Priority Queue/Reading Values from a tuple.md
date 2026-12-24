# std::get in C++

## The Line We Want to Understand

```cpp
int i = get<1>(current);
```

## Short Answer

`get` is a function from the `<tuple>` header. It reads **one value** from a `tuple`. The number inside `< >` is the **position** of the value. Positions start from **0**.

## Logic

A `tuple` keeps several values together in one object. In the Find K Pairs problem, we used:

```cpp
typedef tuple<long long, int, int> HeapItem;
```

Each item has three values:

| Position | Type | Meaning |
|----------|------|---------|
| 0 | `long long` | sum of the pair |
| 1 | `int` | index `i` in `nums1` |
| 2 | `int` | index `j` in `nums2` |

So:

- `get<0>(current)` gives the sum
- `get<1>(current)` gives `i`
- `get<2>(current)` gives `j`

The line `int i = get<1>(current);` means: take the second value of `current` (the index in `nums1`) and store it in `i`.

## Important Rule

The number inside `< >` must be a **fixed number written in the code**. It is decided when the program is compiled. We cannot use a variable.

```cpp
int position = 1;
int value = get<position>(current);   // Error: position is not a compile-time constant
```

## Code Example

```cpp
#include <iostream>
#include <tuple>
using namespace std;

int main() {
    // A tuple with three values: sum, index in nums1, index in nums2
    tuple<long long, int, int> current = make_tuple(5, 0, 1);

    long long pairSum = get<0>(current);   // 5
    int firstIndex    = get<1>(current);   // 0
    int secondIndex   = get<2>(current);   // 1

    cout << pairSum << " " << firstIndex << " " << secondIndex << endl;

    // get can also change a value, because it returns a reference
    get<2>(current) = 9;
    cout << get<2>(current) << endl;   // 9

    return 0;
}
```

Output:

```
5 0 1
9
```

## Dry Run

Take the heap item for the pair taken in step 2 of the Find K Pairs example: `current = (5, 0, 1)`.

| Line | Value read | Result |
|------|------------|--------|
| `get<0>(current)` | position 0 | 5 |
| `int i = get<1>(current);` | position 1 | `i = 0` |
| `int j = get<2>(current);` | position 2 | `j = 1` |

Then the code uses `nums1[i]` and `nums2[j]` to find the actual pair values.

## Other Ways to Read a tuple

**1. Structured binding (C++17): short and easy to read**

```cpp
auto [pairSum, i, j] = current;
```

This creates three variables with names in one line. We can use this version in the Find K Pairs code instead of three `get` lines.

**2. `tie` (works before C++17)**

```cpp
long long pairSum;
int i, j;
tie(pairSum, i, j) = current;
```

**3. `pair` instead of `tuple`**

When there are only two values, `pair` is simpler. It uses `.first` and `.second`, and no `get` is needed.

```cpp
pair<int, int> item = make_pair(3, 7);
cout << item.first << " " << item.second << endl;   // 3 7
```

## Common Mistakes

- Starting the position from 1. The first value is at position **0**.
- Using a position that is too large, for example `get<3>` on a tuple of 3 values. This gives a compile error.
- Using a variable inside `< >`. It must be a constant number.
- Forgetting `#include <tuple>`.

## Key Points to Remember

- `get<N>(t)` reads the value at position N of the tuple `t`. Positions start from 0.
- It returns a reference, so we can also change the value with `get<N>(t) = newValue;`.
- A `tuple` compares its values in order (first value, then second, then third). That is why a heap of tuples is sorted by the first value, the sum.
- For readable code in C++17, use `auto [a, b, c] = t;`.