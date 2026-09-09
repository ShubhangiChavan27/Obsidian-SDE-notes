---
tags: [cpp, stl, algorithm, vector]

**Finding Minimum and Maximum Element of a Vector (C++)**

Header required: `#include <algorithm>`

## 1. `min_element` and `max_element`

Return **iterators** pointing to the smallest and largest elements.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> v = {5, 3, 9, 1, 7};

    auto minIt = std::min_element(v.begin(), v.end());
    auto maxIt = std::max_element(v.begin(), v.end());

    std::cout << "Minimum: " << *minIt << std::endl;
    std::cout << "Maximum: " << *maxIt << std::endl;

    return 0;
}
```

> Since these ==return **iterators, not values**, dereference== with `*minIt` / `*maxIt` to get the actual number.

## 2. `minmax_element` (both at once)

More efficient — one pass through the vector instead of two.

```cpp
auto [minIt, maxIt] = std::minmax_element(v.begin(), v.end());
std::cout << "Minimum: " << *minIt << std::endl;
std::cout << "Maximum: " << *maxIt << std::endl;
```

## Is min/max a function, or STL?

**STL (Standard Template Library)** is not a function — it's a whole library built into C++, made up of four parts:

- **Containers** — `vector`, `list`, `map`, `set` (store data)
- **Algorithms** — `min_element`, `max_element`, `sort`, `find` (operate on data)
- **Iterators** — `begin()` / `end()` (let algorithms move through containers)
- **Function objects** — small helper objects used for things like custom comparisons

`min_element`, `max_element`, and `minmax_element` are **==algorithms== that belong to the STL** — they are functions that live inside the STL's algorithm component, not the library itself.

Analogy: the ==toolbox = STL==. A specific tool inside it, like a screwdriver = `min_element` (a function).

## Related functions: min/max vs min_element/max_element

- `std::min(a, b)` / `std::max(a, b)` — compare **two individual values**, not a range.
- `std::minmax(a, b)` — compares two individual values, returns both as a pair.
- `std::min_element` / `std::max_element` — work on a **whole vector/range**, return an **iterator**.
- `std::minmax_element` — works on a whole vector/range, returns both iterators at once.

## Notes

- Works on any range: arrays, lists, other containers — not just vectors.
- Time complexity: O(n) for `min_element`/`max_element` individually; also O(n) for `minmax_element`, but with a smaller constant factor since it avoids two full passes.
- **Empty vector = undefined behavior.** Check `v.empty()` before calling these if the vector might be empty.
- Default comparison uses `<`. For custom objects, pass a custom comparator as a third argument.


## Related

- Errors/Syntax/Vector Initialization