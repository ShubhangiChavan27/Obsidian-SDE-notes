tags: [dsa, dsu, disjoint-set, gfg] aliases: [Disjoint Set Union, DSU, Union Find] difficulty: Medium

Related: [[Greedy Algorithm]], [[Disjoint Set Union (DSU)]]

## 1. Problem

There are `n` elements, numbered 0 to n-1. At the start, each element is in its own group, and it is its own representative.

Each query has one of two forms:

- `[1, x, y]` : Merge the group of `x` into the group of `y`. After the merge, the representative of the new group must be the **representative of the group of y**.
- `[2, x]` : Find the representative of the group of `x`.

Return the answers of all type 2 queries, in the order they appear.

The representative of a group is its **root**: the element whose parent is itself.

### Examples

```
Input:  n = 5, queries = [[2, 4], [2, 1], [1, 3, 1], [2, 3]]
Output: [4, 1, 1]
```

```
Input:  n = 6, queries = [[1, 2, 3], [1, 4, 5], [2, 2], [2, 3], [1, 3, 5], [2, 2]]
Output: [3, 3, 5]
```

---

## 2. Logic Explanation

### Idea

Store the groups as trees, using one array `parent[]`.

- `parent[i]` is the parent of element `i`.
- If `parent[i] == i`, then `i` is the root, so `i` is the representative.
- At the start, `parent[i] = i` for every element.

### Find operation

To find the representative of `x`, go up through the parents until you reach a root.

**Path compression:** while coming back from the recursion, set `parent[x]` directly to the root. The next find on the same elements will be much faster.

### Union operation (merge x into y)

1. Find `rootX = find(x)` and `rootY = find(y)`.
2. If both roots are the same, the elements are already in one group. Do nothing.
3. Otherwise set `parent[rootX] = rootY`.

> [!important] The problem says the representative must be the representative of y's group. So we must always attach `rootX` under `rootY`. We cannot use union by rank or union by size here, because those may attach `rootY` under `rootX` and change the representative. We use only **path compression**.

---

## 3. Code (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

// Finds the representative (root) of the group of element x.
// Uses path compression.
int findRepresentative(vector<int>& parent, int x) {
    // Base case: x is its own parent, so x is the root
    if (parent[x] == x) {
        return x;
    }

    // Find the root, and attach x directly to it (path compression)
    parent[x] = findRepresentative(parent, parent[x]);
    return parent[x];
}

// Merges the group of x into the group of y.
// The root of y's group stays as the root of the merged group.
void mergeGroups(vector<int>& parent, int x, int y) {
    int rootOfX = findRepresentative(parent, x);
    int rootOfY = findRepresentative(parent, y);

    // Already in the same group, nothing to do
    if (rootOfX == rootOfY) {
        return;
    }

    // Attach x's root under y's root
    parent[rootOfX] = rootOfY;
}

vector<int> processQueries(int n, vector<vector<int>>& queries) {
    // Initially every element is its own parent
    vector<int> parent(n);
    for (int i = 0; i < n; i++) {
        parent[i] = i;
    }

    vector<int> answers;

    for (auto& query : queries) {
        if (query[0] == 1) {
            // Type 1: merge x into y
            mergeGroups(parent, query[1], query[2]);
        } else {
            // Type 2: find the representative of x
            answers.push_back(findRepresentative(parent, query[1]));
        }
    }

    return answers;
}

int main() {
    int n = 6;
    vector<vector<int>> queries = {
        {1, 2, 3}, {1, 4, 5}, {2, 2}, {2, 3}, {1, 3, 5}, {2, 2}
    };

    vector<int> result = processQueries(n, queries);
    for (int value : result) {
        cout << value << " ";  // Output: 3 3 5
    }
    cout << endl;
    return 0;
}
```

---

## 4. Dry Run

### Example 1

`n = 5`, `queries = [[2, 4], [2, 1], [1, 3, 1], [2, 3]]`

Start: `parent = [0, 1, 2, 3, 4]`

|Query|What happens|parent array|Output|
|---|---|---|---|
|[2, 4]|parent[4] = 4, so root is 4|[0, 1, 2, 3, 4]|4|
|[2, 1]|parent[1] = 1, so root is 1|[0, 1, 2, 3, 4]|1|
|[1, 3, 1]|rootOfX = 3, rootOfY = 1, set parent[3] = 1|[0, 1, 2, 1, 4]|none|
|[2, 3]|parent[3] = 1, parent[1] = 1, so root is 1|[0, 1, 2, 1, 4]|1|

**Answer: [4, 1, 1]**

### Example 2

`n = 6`, `queries = [[1, 2, 3], [1, 4, 5], [2, 2], [2, 3], [1, 3, 5], [2, 2]]`

Start: `parent = [0, 1, 2, 3, 4, 5]`

|Query|What happens|parent array|Output|
|---|---|---|---|
|[1, 2, 3]|rootOfX = 2, rootOfY = 3, set parent[2] = 3|[0, 1, 3, 3, 4, 5]|none|
|[1, 4, 5]|rootOfX = 4, rootOfY = 5, set parent[4] = 5|[0, 1, 3, 3, 5, 5]|none|
|[2, 2]|2 goes to 3, and parent[3] = 3, so root is 3|[0, 1, 3, 3, 5, 5]|3|
|[2, 3]|parent[3] = 3, so root is 3|[0, 1, 3, 3, 5, 5]|3|
|[1, 3, 5]|rootOfX = 3, rootOfY = 5, set parent[3] = 5|[0, 1, 3, 5, 5, 5]|none|
|[2, 2]|2 goes to 3, then 3 goes to 5, and parent[5] = 5, so root is 5. Path compression sets parent[3] = 5 and parent[2] = 5|[0, 1, 5, 5, 5, 5]|5|

**Answer: [3, 3, 5]**

---

## 5. Complexity

- **Time:** With path compression only, each operation takes O(log n) amortized. In practice it is very fast.
- **Space:** O(n) for the `parent` array (plus the recursion stack, which is shallow because of path compression).

---

## 6. Key Points to Remember

- A root is an element with `parent[x] == x`.
- Always find the roots first. Never attach `x` or `y` directly.
- Direction matters: `parent[rootOfX] = rootOfY`. This keeps y's representative.
- Union by rank is not allowed here, because the representative is fixed by the problem.
- Path compression: `parent[x] = find(parent[x])`.