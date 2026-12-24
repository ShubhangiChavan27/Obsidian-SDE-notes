## 1. What is counted in Auxiliary Space?

Auxiliary space is the **extra memory used by the algorithm to solve the problem**, ==🟡excluding the input and generally excluding the output storage.==

|Space|Count in Auxiliary SC?|
|---|---|
|Input|No|
|Output storage|Generally No|
|Extra data structures used internally|Yes|

## 2. Example: Decode Ways

```
int countWays(string &digits) {
    int n = digits.size();
    vector<int> ways(n+1, 0);
    ways[0] = 1;

    for(int i = 1; i <= n; i++) {
        if(digits[i-1] != '0') {
            ways[i] += ways[i-1];
        }

        if(i >= 2) {
            int twoDigits = ((digits[i-2]-'0')*10)
                          + (digits[i-1]-'0');

            if(twoDigits >= 10 && twoDigits <= 26) {
                ways[i] += ways[i-2];
            }
        }
    }
    return ways[n];
}
```
[[4. Decode Ways]]

| Space type      | Count in SC?                     | In this problem              |
| --------------- | -------------------------------- | ---------------------------- |
| Input space     | No                               | `digits` string              |
| Output space    | Usually excluded in Auxiliary SC | No separate output structure |
| Auxiliary space | Yes                              | `ways` array                 |
## 3. Complexity Analysis

- **Time Complexity: O(n)** — Iterating through the string once; each iteration performs constant-time operations.
    
- **Auxiliary Space: O(n)** — `ways` array of size `n+1` is ==🟡extra memory used for DP.==
    
- Input string `digits` is excluded from auxiliary space.
    
- The `ways` array is **not output space**; it is an internal DP array used to compute the answer. Only `ways[n]` (an integer) is returned.
    

## 4. Interview Rule

- Input space → Excluded from auxiliary space.
    
- Output space → Generally excluded when reporting auxiliary space.
    
- Temporary variables and internal data structures → Count towards auxiliary space.
    
- DP array used internally → Counts towards auxiliary space.
    
- If the DP array can be replaced with a few variables, auxiliary space may reduce to O(1).
    

**Remember:** ==🟡Internal DP storage is auxiliary space, even if the final answer is retrieved from that array.==