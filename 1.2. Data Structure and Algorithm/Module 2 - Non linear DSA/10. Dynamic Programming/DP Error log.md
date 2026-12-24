> **If I need to calculate DP[n] and my loop starts somewhere before n, the loop must reach n — hence** `<= n`**.**

[[1. Climbing Stairs]]    [[4. Decode Ways]]  [[1. Friends Pairing Problem]] [[2. Number Of Ways To Pair People]]

|Condition|Last iteration|Is `DP[n]` calculated?|
|---|---|---|
|`step <= n`|`n`|**Yes**|
|`step < n`|`n-1`|**No**|

**Before writing any DP loop, ask yourself:**

What is the last DP index I need to calculate?

Make sure the loop reaches that index.