## Problem

Given a binary matrix where each row has soldiers ==(1s) placed before civilians (0s)==, find the indices of the `k` weakest rows. A row is weaker if it has fewer soldiers; if two rows have the same number of soldiers, the row with the smaller index is weaker.

---
## Attempt 1 — Lost the row index

### Code

```cpp
for(int i=0;i<row;i++){
    count=0;
    for(int j=0;j<column;j++){
        if(mat[i][j]==1){
            count += mat[i][j];
        }
    }
    output.push_back(count);
}
sort(output.begin(),output.end());
return output;
```

### Issues

- Only the soldier **count** was stored, not the row index — after sorting, there was no way to know which row a count belonged to.
- Every row's count was returned, not just the `k` weakest.
- No ==tie-breaking logic== (smaller index should win ties).
- The final output was a sorted list of counts, not row indices — which is not what the problem asks for.

---
## Attempt 2 — Hardcoded threshold instead of ranking

### Code

```cpp
for(int i=0;i<row;i++){
    count=0;
    for(int j=0;j<column;j++){
        if(mat[i][j]==1){
            count += mat[i][j];
        }
    }
    if(count<3){
        output.push_back(i);
    }
}
sort(output.begin(),output.end());
return output;
```

### Issues

- Used a fixed number (`3`) instead of the `k` parameter.
- Even replacing `3` with `k` would be wrong — =="weakest" is a **relative** comparison across all rows, not a fixed cutoff==. A row with 4 soldiers could still be among the weakest if every other row has more.
- Sorting `output` here sorts row indices numerically (0, 1, 2 …), not by soldier strength — so it does not produce the weakest-first order.
- Filtering rows one at a time can never substitute for comparing all rows against each other.

---
## Working solution — pair of (count, index)

### Code

```cpp
class KWeakestRows {
public:
    vector<int> solve(vector<vector<int>>& mat, int k) {
        int row = mat.size();
        int column = mat[0].size();
        vector<pair<int,int>> counts; // (soldier count, row index)

        for (int i = 0; i < row; i++) {
            int count = 0;                       //reset count for each row
            for (int j = 0; j < column; j++) {
                count += mat[i][j];
            }
            counts.push_back({count, i});        //Need to store row index
        }

        sort(counts.begin(), counts.end());

        vector<int> output;
        for (int i = 0; i < k; i++) {
            output.push_back(counts[i].second);
        }

        return output;
    }
};
```

### Why this works

- Each entry in `counts` is a `pair<int,int>`: ==`.first` is the soldier count, `.second` is the original row index==.
- Sorting a `vector<pair<int,int>>` compares `.first` values first, and only compares `.second` when `.first` values are equal — this automatically gives the ==required tie-breaking rule== (smaller index wins ties), with no extra code needed.
- Taking the first `k` entries after sorting gives exactly the `k` weakest rows, in the correct order.
- `.second` is just standard C++ pair syntax for reading the second stored value — here, the row index — after the count is no longer needed.

### Small trace example

Before sort: `{(2,0), (4,1), (1,2), (2,3)}` 
After sort: `{(1,2), (2,0), (2,3), (4,1)}` 
For `k = 2`: take indices `2` and `0` → weakest rows are `[2, 0]`.

---
## Takeaway

When a problem needs the "k smallest/largest by some property, with ties broken by another property," ==pair== each item with the property (or properties) needed for ==comparison==, then let `sort` on the pair handle both the ranking and the tie-break automatically. A fixed threshold or a plain value list cannot capture a ==relative==, whole-collection comparison like "weakest."