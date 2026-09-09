---

tags: [cpp, dsa, performance, loop-invariant, Leetcode beats]

### Vector Recreated Inside Loop (Loop-Invariant Code Motion)

The Problem

```cpp
while (!visited.empty()) {
    vector<pair<int,int>> directions = {
        {-1,0},{1,0},{0,-1},{0,1}
    };
    ...
}
```

The `directions` vector does not change between iterations, but it was being constructed again on every pass through the `while` loop. Each construction allocates memory and copies four pairs, so the cost is paid repeatedly instead of once.

## The Fix

Move the vector outside the loop so it is created only one time:

```cpp
vector<pair<int,int>> directions = {
    {-1,0},{1,0},{0,-1},{0,1}
};

while (!visited.empty()) {
    auto current = visited.front();
    visited.pop();
    int cr = current.first;
    int cc = current.second;

    for (auto [dr, dc] : directions) {
        int newr = cr + dr;
        int newc = cc + dc;
        ...
    }
}
```

## Why This Matters

Any value that does not depend on the loop variable is a **loop invariant**. Building it inside the loop wastes work on every iteration; building it once before the loop removes that repeated cost. This general idea is called **loop-invariant code motion**.

## Result

|Beats|Interpretation|
|---|---|
|8.98%|Faster than only 8.98% of accepted C++ submissions|
|72.27%|Faster than 72.27% of accepted C++ submissions|

## Rule of Thumb

Before writing a loop, ask: does this value change on each iteration? If not, declare it once, outside the loop.