## 1. Array as Hash Table

If the **value itself is used as an index**, the array must have enough positions to include that value.

Example:

```
arr = {1, 2, 3, 1, 3, 2, 12};

int hash[13] = {0};
```

Why size **13** for value `12`?

Array indices start from `0`:

```
0  1  2  3  4  5  6  7  8  9  10  11  12
                              ↑
                         index 12
```

So: > **Maximum value = 12 → array size = 12 + 1 = 13**

Frequency:

```
hash[arr[i]]++;
```

For `12`:

```
hash[12]++;
```

---
## 2. Map for Frequency Counting

With a map, the number is stored as a **key**, not as an array index.

```
map<int, int> mp;
mp[arr[i]]++;
```

The map stores only the keys that actually occur:

```
1  → 2
2  → 2
3  → 2
12 → 1
```

Here: - **key** → number from the array - **value** → frequency

There is no need to create positions `0` through `12`.

---
## 3. Main Difference

| Array                                   | Map                          |
| --------------------------------------- | ---------------------------- |
| Value is used as an **index**           | Value is stored as a **key** |
| Needs size based on maximum index/value | No fixed size needed         |
| `hash[12]` requires index 12 to exist   | `mp[12]` creates key 12      |
| Can waste space for large/sparse values | Stores only required keys    |

### Example: Large Values

```
arr = {1000000, 5000000, 1000000};
```

Array approach:

```
int hash[5000001];
```

Potentially huge because index `5000000` must exist.

Map approach:

```
map<int, int> mp;
```

Stores:

```
1000000 → 2
5000000 → 1
```

## ⭐ Remember

> **Array:** value → **index** → need enough positions.
> 
> **Map:** value → **key** → no need for positions in between.

### One-line intuition

**Array needs space for the range; map needs space for the values actually present.**